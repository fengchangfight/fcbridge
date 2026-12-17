
这两个问题其实指向 Personal Agent 的两个核心基础设施：**Context Retrieval（上下文检索）和 Asynchronous Result Delivery（异步结果交付）**。

我先给出两个判断：

1. **Context Assembly 不能被设计成每轮都对完整聊天历史做一次全文搜索。** 随着历史增长，必须通过增量索引、分层摘要、候选集缩小和缓存，把每轮检索的成本控制在一个相对稳定的范围内。
2. **异步任务结果不应该只靠“发回原聊天窗口”来交付。** 你需要一个独立的结果交付模型：任务结果先统一进入 Agent 的 Inbox / Activity Center，再根据用户配置投递到邮箱、钉钉等外部渠道。

这两件事都不应该由 Main Agent 临时拼凑解决，而应该成为系统级能力。

## 一、OpenClaw 如何控制 Context Gathering 的性能？

先说一个很重要的结论：**OpenClaw 并没有把每轮对话都实现成“从完整历史中搜索相关消息，再重新组装全部上下文”。**

它实际上采用了两条不同的路径：

- 当前会话的连续上下文：主要依赖 Session Transcript、History Hydration 和 Compaction。
- 跨历史的知识回忆：通过 Memory Search 等索引检索机制完成。

这两个机制解决的是不同问题。

### 1. 当前 Session：不需要每轮搜索整个历史

OpenClaw 的默认 Legacy Context Engine，`assemble` 基本上是 pass-through：它沿用原有运行时的上下文处理流程，而不是每轮启动一个复杂的语义搜索过程。[GitHub](https://github.com/openclaw/openclaw/blob/main/docs/concepts/context-engine.md?utm_source=chatgpt.com)

它的主要策略是：

```text
Session Transcript
       |
       v
Load History Since Last Compaction
       |
       v
Sanitize / Validate / Limit
       |
       v
Estimate Context Tokens
       |
       v
Is Context Near Limit?
       |
    Yes|       No
       |        |
       v        v
  Compaction   Keep History
       |        |
       +----+---+
            |
            v
       LLM Request
```

这里有一个值得注意的细节：

OpenClaw 的 Compaction 不是每轮执行，而是在上下文接近阈值时触发。它将较早的历史压缩成一个 Checkpoint，保留最近一段原始消息。完整 Transcript 仍然保存，后续模型请求使用的是压缩后的视图。[GitHub](https://github.com/openclaw/openclaw/blob/main/docs/concepts/compaction.md?utm_source=chatgpt.com)

所以它的思路是：

**不搜索整个历史，而是通过压缩控制当前活动上下文的规模。**

但这不意味着上下文成本恒定。两次 Compaction 之间，模型看到的历史仍然会增长。

### 2. 历史知识检索：通过索引，而不是扫描原始 Transcript

当 Agent 需要找回以前某次讨论的内容时，OpenClaw 有独立的 Memory Search 机制。

它支持：

- SQLite FTS5 全文索引。
- Embedding Vector Search。
- Hybrid Search：关键词和向量检索并行。
- Recency 和 Importance 排序。
- MMR 去重，减少相似内容重复进入结果集。 [OpenClaw](https://docs.openclaw.ai/concepts/memory-search?utm_source=chatgpt.com)


大致流程：

```text
           Historical Data
                  |
                  v
          Chunking / Indexing
                  |
          +-------+-------+
          |               |
          v               v
       FTS Index      Vector Index
          |               |
          +-------+-------+
                  |
                  v
             Query
                  |
          +-------+-------+
          |               |
          v               v
       Keyword         Semantic
       Search          Search
          |               |
          +-------+-------+
                  |
                  v
           Ranking / MMR
                  |
                  v
             Top Results
```

索引维护也不是每次搜索都重新构建。OpenClaw 支持增量同步，索引更新可以异步进行；重建时先生成替代索引，完成后再发布，避免正常查询等待整个重建过程。[GitHub](https://github.com/openclaw/openclaw/blob/main/docs/concepts/memory-builtin.md?utm_source=chatgpt.com)

另外，它对 PostgreSQL 也有支持，包括全文检索、向量检索和候选集过滤。[OpenClaw](https://docs.openclaw.ai/concepts/memory-search?utm_source=chatgpt.com)

### 3. 一个容易误解的地方：OpenClaw 并没有完全解决无限长单入口的问题

我认为这里需要特别区分：

| 问题 | OpenClaw 的主要机制 |
|---|---|
| 当前对话越来越长 | Compaction |
| 找回过去讨论过的知识 | Memory Search |
| 精确查找历史消息 | Session Transcript Search |
| 减少无关历史进入上下文 | Context Assembly / Memory Retrieval |
| 索引维护成本 | Incremental Indexing / Async Reindex |

尤其是：**历史消息索引检索不等于完整的 Topic 管理。**

假设你在一个 Main Conversation 里交替讨论：

- Rust Coding Agent
- AI Agent Platform
- 广告优化系统
- 个人知识库
- 健身计划

全文搜索可以帮你找到相关消息，但它并不天然知道：

- 哪些是已经确定的架构决策？
- 哪些是已经废弃的方案？
- 哪些问题还没有解决？
- 某个项目目前处于什么阶段？
- 某个 Topic 最近发生了什么变化？

这些需要更高层的结构化状态管理。

### 4. 我建议你采用的性能设计

我会把 Context Retrieval 分成三层，而不是每次都执行一个大而全的搜索：

| 层次 | 数据 | 检索方式 | 目标 |
|---|---|---|---|
| L1 | 最近消息、当前对话状态 | 直接读取 | 极低延迟 |
| L2 | Topic Summary、项目状态、重要决策 | 按 Topic ID 读取 | 快速恢复工作上下文 |
| L3 | 历史消息、文档、长期记忆 | FTS / 可选 Vector Search | 深度回忆 |

每次用户发消息时：

```text
User Message
     |
     v
Intent / Topic Resolution
     |
     v
+-----------------------+
| Context Retrieval     |
|                       |
| 1. Load Recent Turns  |
| 2. Load Topic State   |
| 3. Historical Search  |
+-----------------------+
     |
     v
Context Assembly
     |
     v
LLM
```

这里最重要的是：

**L3 不应该每轮必然执行。**

如果用户问：

> 1 + 1 等于多少？

完全没必要搜索历史。

如果用户问：

> 我们之前讨论的 Scheduler 最终选了什么方案？

直接通过 Topic 定位相关项目状态，必要时再检索历史证据。

如果用户问：

> 继续我们上次关于 OpenClaw 的讨论。

优先加载对应 Topic Summary 和最近相关消息。

再加上两个工程优化：

- **Incremental Topic Summary**：新消息进入后，只更新受影响的 Topic 状态，而不是每次重新总结整个历史。
- **Versioned Context Cache**：缓存 Topic Summary、User Memory 等稳定数据，只有对应版本变化时才失效。

这样，历史规模从 10 万条增加到 100 万条，不应该直接导致每轮 Context Assembly 的成本线性增加。

我甚至建议你给 Context Engine 设定一个明确的性能目标：普通对话路径不触发历史搜索，Topic 状态读取和近期消息读取走低延迟路径，深度历史检索作为条件触发的增强路径。

---

## 二、七八个异步任务完成后，前端应该如何接收结果？

我认为这里应该引入一个独立的产品概念：

# Agent Inbox / Activity Center

它类似于邮箱的收件箱，但接收的不是普通邮件，而是 Agent 完成的工作、任务进度、异常和需要用户处理的事项。

**关键设计：任务执行和结果交付必须解耦。**

假设你对 Agent 说：

> 帮我做八件事：  
> A 调研竞品，完成后发邮件给我。  
> B 调研开源项目，完成后发到飞书。  
> C 调研技术趋势，完成后发到钉钉。  
> 其他任务也是类似的安排。

我不建议每个 Task 完成后直接决定如何通知前端。应该先统一进入一个结果中心。

### 1. 整体架构

```text
                  Main Conversation
                         |
                         v
                 Task Orchestrator
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           Task A      Task B      Task C
             |           |           |
             v           v           v
          Worker      Worker      Worker
             |           |           |
             v           v           v
          Result      Result      Result
             |           |           |
             +-----------+-----------+
                         |
                         v
                  Result Service
                         |
                  Persist Result
                         |
                         v
                  Delivery Service
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Web Inbox    Email       Feishu
             |           |           |
             v           v           v
          Frontend    External    External
```

这里有两个独立的职责：

- Result Service：保存任务产出的结果。
- Delivery Service：负责把结果投递到不同渠道。

无论邮件发送失败、飞书不可用，任务结果都已经保存，不应该丢失。

### 2. 前端应该是什么样子？

我建议你的 Personal Agent UI 不应该只有 Chat Window。

至少应该有三个一级区域：

```text
+------------------------------------------------+
| Personal Agent                                 |
+------------------------------------------------+
|                                                |
|  Chat          Inbox          Tasks            |
|                                                |
+------------------------------------------------+
|                                                |
|  Inbox                                         |
|                                                |
|  Today                                         |
|                                                |
|  [Completed]  AI Agent 开源项目调研             |
|               已发送到飞书                     |
|               10:32                            |
|                                                |
|  [Completed]  竞品分析报告                      |
|               已发送到邮箱                     |
|               10:28                            |
|                                                |
|  [Running]    技术趋势调研                      |
|               正在执行                         |
|                                                |
|  [Failed]     市场数据收集                      |
|               执行失败，点击查看                |
|                                                |
+------------------------------------------------+
```

我会把它理解成：

| 区域 | 职责 |
|---|---|
| Chat | 用户与 Agent 的主要交互入口 |
| Inbox | 接收 Agent 主动推送的结果和通知 |
| Tasks | 管理长期任务、定时任务和后台执行 |

其中 Inbox 是最关键的。

用户不需要记得自己之前启动了多少个任务，也不需要记得每个任务被投递到了哪个渠道。

**Inbox 是所有 Agent 工作结果的统一入口。**

### 3. 一个很重要的设计：Task Status 和 Delivery Status 必须分开

例如：

任务 A 已经完成，但是邮件发送失败。

不能简单地把整个任务标记成 FAILED。

应该有两组独立状态：

**Execution Status**

| 状态 | 含义 |
|---|---|
| PENDING | 等待执行 |
| RUNNING | 正在执行 |
| COMPLETED | 执行完成 |
| FAILED | 执行失败 |
| CANCELLED | 已取消 |

**Delivery Status**

| 状态 | 含义 |
|---|---|
| PENDING | 等待投递 |
| DELIVERING | 正在投递 |
| DELIVERED | 投递成功 |
| FAILED | 投递失败 |
| RETRYING | 正在重试 |

这样：

```text
Task A
  Execution: COMPLETED
  Delivery:
    Email: DELIVERED
    Web Inbox: DELIVERED

Task B
  Execution: COMPLETED
  Delivery:
    Feishu: FAILED
    Web Inbox: DELIVERED
```

用户仍然能在 Inbox 看到 B 的完整结果，并知道飞书投递失败。

这也意味着 Delivery Service 应该具备独立的重试、幂等和投递记录机制。

### 4. 我还建议引入 Task Group / Batch

你提到一次发起七八个独立任务，这里有一个很有价值的概念：

**一个用户请求可以产生多个独立 Task，但它们可以归属于同一个 Task Group。**

例如：

```text
Task Group: AI Industry Research
Created: 09:00

  Task A: Competitor Research
  Task B: Open Source Research
  Task C: Market Research
  Task D: Technical Trend Research
  ...
```

前端可以这样展示：

```text
AI Industry Research
8 Tasks

Completed: 5
Running:   2
Failed:    1

[View Results]
```

点击进去，可以查看每个任务的独立结果。

这样既保留了任务之间的独立性，又不会让 Inbox 变得混乱。

---

## 三、我建议你最终采用的核心数据模型

这部分值得提前设计好。

| 对象 | 职责 |
|---|---|
| TaskGroup | 一次用户请求产生的一组任务 |
| Task | 一个独立的工作定义 |
| TaskRun | 一次实际执行 |
| TaskResult | 执行产出的结果 |
| Delivery | 一次向特定渠道投递的动作 |
| InboxItem | 前端统一展示的通知/结果条目 |

关系：

```text
TaskGroup
    |
    +---- Task A
    |       |
    |       +---- TaskRun 1
    |       |       |
    |       |       +---- TaskResult
    |       |                |
    |       |                +---- Delivery (Email)
    |       |                +---- Delivery (Web)
    |       |
    |       +---- TaskRun 2
    |
    +---- Task B
            |
            +---- TaskRun 1
                    |
                    +---- TaskResult
                             |
                             +---- Delivery (Feishu)
                             +---- Delivery (Web)
```

这里有两个值得注意的设计：

1. TaskResult 应该保存实际结果或结果引用（例如对象存储中的报告），而不是只保存一条通知文本。
2. InboxItem 是面向用户的展示对象，不应该直接等同于 Task。一个 Task 可以执行多次，也可以产生多个需要展示的结果。

前端通过 WebSocket 或 SSE 接收新 InboxItem 的实时事件；如果用户离线，重新打开页面时从数据库读取未读结果即可。

---

## 四、两个问题背后的统一架构思想

我觉得这两个问题其实可以用同一个原则解决：

**不要让 Agent 的实时交互生命周期绑定后台工作的生命周期。**

Context Engine 负责从庞大的历史数据中提取当前推理需要的信息。

Task Service 负责管理长期存在的工作。

Result Service 负责持久化工作产出。

Delivery Service 负责把工作产出送到用户面前。

最终可以形成：

```text
                  Personal Agent
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
     Context Engine   Task Service   Inbox Service
          |              |              |
          v              v              v
      Retrieval       Execution       Delivery
          |              |              |
          v              v              v
         LLM           Results       User Channels
                         |
                  +------+------+
                  |      |      |
                 Web   Email  Feishu
```

我特别建议你把 **Inbox Service** 作为 Personal Agent 的一级核心模块，而不是等到最后做 UI 时再补上。

因为你的产品不是简单的 Chatbot，而是一个可以持续自主工作的 Personal Agent。它必须具备两个能力：

- 随时理解用户现在想做什么。
- 在用户离开之后，继续工作，并在适当的时候把结果送回来。

这才是它与普通聊天机器人的一个本质区别。
