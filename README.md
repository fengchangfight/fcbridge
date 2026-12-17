# OpenClaw 深度调研报告
## Main Session、Context Engine、主题组织、Background Execution 与 Event 回流机制

**研究目标：** 为 Single-Entry, Multi-Context, Event-Driven Personal Agent 提供可落地的架构参考。

这次调研我会特别关注一个问题：

> 用户始终在同一个 Conversation 里聊天，可能今天讨论 Rust，明天讨论 AI Agent，后天讨论健身。Agent 如何在不创建新 Session 的情况下，识别不同主题、组织上下文、保留长期信息，并在用户突然切回旧话题时准确恢复？

我先给出一个重要的研究判断：

**真正需要解决的不是如何把多个主题塞进一个 Session，而是如何把 Conversation、Topic、Memory、Task 和 Execution Context 解耦。**

这几个概念如果没有明确边界，最终一定会出现两个问题：

1. 上下文越来越庞大，模型每次推理都携带大量无关信息。
2. 不同主题的事实、任务和讨论互相污染，Agent 无法准确判断用户说的「继续之前那个事情」究竟指什么。

下面分为 OpenClaw 源码机制、主题组织方案、异步执行机制和面向你的架构建议四个部分。

**研究口径：** 以 OpenClaw 官方仓库及文档为主要依据。需要区分官方明确实现的机制和基于这些机制提出的架构推演，不把我的设计建议误认为 OpenClaw 已经实现的功能。

---

# 1. Main Session：OpenClaw 所谓的 Single Session 到底是什么？

官方文档：

[OpenClaw — The Main Session](https://docs.openclaw.ai/concepts/main-session?utm_source=chatgpt.com)

## 1.1 它并不是特殊的 Session 类型

OpenClaw 的 Main Session 实际上是一个普通 Session，只是使用固定的 Session Key：

```text
agent:<agentId>:main
```

例如：

```text
agent:main:main
```

真正让它成为 Main Session 的是路由策略：

```text
Telegram DM  ─┐
WhatsApp DM  ─┤
Web Chat     ─┼──> agent:main:main
iMessage     ─┤
Slack DM     ─┘
```

用户在不同设备、不同渠道发送消息，默认都进入同一个逻辑 Conversation。

注意，这不代表所有类型的消息都会进入 Main Session：

- Group Chat 默认独立。
- 不同用户可以配置独立 Session。
- Subagent 有自己的执行 Session。
- Cron Job 可以有独立执行上下文。

因此，OpenClaw 的统一入口并不是通过取消所有 Session 实现的，而是通过一个根 Session 统一承接个人交互。

## 1.2 Main Session 有三个非常重要的特征

### A. 持续存在

默认不会每天自动重置，也不会因为聊天太长就自动创建新的逻辑 Conversation。

### B. 历史持久化

历史记录保存在 Session Store 中。

即使发生 Compaction，原始 Transcript 仍然保留。

即使用户执行 `/new` 或 `/reset`，新的活动 Session ID 也不会抹掉此前的历史记录。历史仍然可以检索。

### C. 它是事件汇聚点

这是我认为最值得借鉴的地方。

Main Session 不只是用户发消息的地方，也是其他系统向 Agent 汇报事情的地方：

- Subagent 完成任务，结果回到发起它的 Session。
- 其他 Session 创建时，可以向 Main Session 发送通知。
- Group Activity 可以通过压缩后的通知进入 Main Session。
- Heartbeat 定期唤醒 Main Session，处理积压事件。

所以 Main Session 更接近：

**Personal Agent 的逻辑控制台 + 交互入口 + 事件汇聚点。**

---

# 2. Context Engine：OpenClaw 如何管理上下文？

官方文档：

[OpenClaw — Context Engine](https://github.com/openclaw/openclaw/blob/main/docs/concepts/context-engine.md?utm_source=chatgpt.com)

这是整个调研中最值得深入的部分。

我先说一个重要发现：

**OpenClaw 已经把 Context Management 抽象成了一个可插拔的独立模块。**

它不是简单地在每次请求之前执行：

```text
messages[-20:]
```

而是允许 Context Engine 决定：

- 哪些历史消息进入 LLM。
- 哪些历史需要压缩。
- 如何组织 Subagent 的上下文。
- 是否需要跨 Session 检索。
- 是否需要动态注入额外的上下文指导。

## 2.1 Context Engine 的生命周期

官方定义的主要接口可以抽象为：

```text
                 New Message
                      |
                      v
                   ingest()
                      |
                      v
                  Persist
                      |
                      |
               User requests
                      |
                      v
                  assemble()
                      |
                      v
                Context Builder
                      |
                      v
                     LLM
                      |
                      v
                 Agent Run
                      |
                      v
                afterTurn()
                      |
                      v
                 maintain()
```

其中四个核心生命周期：

| 接口 | 作用 | 发生时间 |
|---|---|---|
| ingest() | 接收并存储新消息 | 消息进入时 |
| assemble() | 构造本次 LLM 所需上下文 | 每次模型调用前 |
| compact() | 压缩历史上下文 | 上下文压力出现时 |
| afterTurn() | Turn 完成后的处理 | 一轮执行结束后 |

另外还有 bootstrap、maintain、ingestBatch 等可选接口。

这里有一个很重要的设计：

**历史记录的存储和模型实际看到的上下文是两件事。**

假设用户有 10 万条历史消息：

```text
Conversation Transcript
       |
       v
 Context Engine
       |
       +---- Recent Messages
       |
       +---- Relevant Historical Messages
       |
       +---- Long-term Memory
       |
       +---- Task Context
       |
       v
  LLM Context (有限 Token)
```

模型只看到 Context Engine 选择出来的内容。

这意味着你完全可以让用户在一个 Conversation 中聊几年，而不需要每次请求都携带几年的聊天记录。

## 2.2 Legacy Context Engine 的实现

OpenClaw 默认使用 Legacy Engine。

它的实现相对简单：

| 接口 | 默认行为 |
|---|---|
| ingest | 不额外处理，由 Session Manager 持久化 |
| assemble | 基本透传，由 Runtime 执行清理、校验和长度限制 |
| compact | 调用内置 Summarization |
| afterTurn | 不做特殊处理 |

因此，不要误以为 OpenClaw 默认已经实现了非常先进的主题识别和上下文智能路由。

它提供了一个可以扩展的架构接口，但默认实现并不等于完整的智能 Context Management。

## 2.3 Context Engine 最重要的接口：assemble()

我认为你自己的系统应该重点借鉴这个接口。

它的职责不是简单地截取消息，而是回答：

> 对于用户当前这一句话，什么信息才是值得交给模型的？

例如：

用户说：

> 那个问题我们继续讨论一下。

Context Engine 可以构造：

```text
System Instructions
       +
User Profile
       +
Current Conversation Context
       +
Relevant Topic Summary
       +
Relevant Historical Messages
       +
Current User Message
```

另一个例子：

用户说：

> Java HashMap 的扩容机制是什么？

如果这是一个独立知识问题，就可以构造：

```text
System Instructions
       +
User Profile (minimal)
       +
Current User Message
```

不需要把之前的广告投放系统、Personal Agent 架构和 Rust 项目全部放进来。

这实际上是一个 Context Routing 问题。

## 2.4 Context Engine 与 Memory 是两个独立模块

这是 OpenClaw 架构里一个特别值得学习的边界。

```text
           Context Engine
                 |
                 v
          Context Assembly
                 |
        +--------+--------+
        |        |        |
        v        v        v
     History   Memory   Task State
        |        |        |
        +--------+--------+
                 |
                 v
                 LLM
```

Memory 负责提供信息。

Context Engine 决定哪些信息进入模型，以及以什么形式进入。

两者不应该混为一谈。

比如 Memory 可以返回 100 条相关信息，但 Context Engine 最终只选择 5 条。

---

# 3. 最重要的问题：单一 Conversation 如何区分主题？

这一部分我想单独展开。

因为我认为这里恰恰是 OpenClaw 方案中需要你进一步增强的地方。

## 3.1 先明确：OpenClaw 并没有把 Main Session 拆成多个 Topic Session

这是一个容易产生误解的地方。

OpenClaw 的 Main Session 本质上仍然是一条持续增长的 Transcript。

例如：

```text
Message 1: 我想做一个 Personal Agent
Message 2: 我应该怎么设计 Scheduler
Message 3: Redis IO 多路复用是什么
Message 4: 我们继续研究 Personal Agent
Message 5: Temporal 的原理是什么
Message 6: 回到之前的 Scheduler 设计
```

它不会天然把这六条消息组织成：

```text
Topic A: Personal Agent
    Message 1
    Message 4

Topic B: Scheduler
    Message 2
    Message 6

Topic C: Redis
    Message 3

Topic D: Temporal
    Message 5
```

至少不能仅凭 Main Session 的存在就认为它实现了这样的主题管理。

它提供了历史、Memory、Compaction、跨 Session Recall 等基础能力。

但**Topic Detection、Topic Lifecycle、Topic Switching 和 Topic-specific Context Assembly，是你需要额外设计的能力。**

## 3.2 我建议引入 Topic 作为独立的一等数据对象

这里是我最想推荐给你的架构设计。

注意：Topic 不是 Session，也不是 Conversation。

它是一个逻辑上的主题容器。

例如：

```text
User
 |
 +---- Main Conversation
          |
          +---- Message 001
          +---- Message 002
          +---- Message 003
          +---- Message 004
          +---- Message 005
          +---- Message 006
          |
          +---- Topics
                  |
                  +---- Personal Agent
                  |
                  +---- Ad Platform
                  |
                  +---- Rust Coding Agent
                  |
                  +---- Fitness
                  |
                  +---- General Knowledge
```

消息始终属于同一个 Main Conversation。

Topic 则负责建立消息之间的语义关联。

我建议的数据模型：

**Conversation**

```json
{
  "conversation_id": "conv_user_001",
  "user_id": "user_001",
  "type": "main"
}
```

**Message**

```json
{
  "message_id": "msg_001",
  "conversation_id": "conv_user_001",
  "sequence": 1,
  "role": "user",
  "content": "我想做一个 Personal Agent"
}
```

**Topic**

```json
{
  "topic_id": "topic_001",
  "name": "Personal Agent Architecture",
  "summary": "研究单入口 Personal Agent 的架构",
  "status": "active",
  "last_activity_at": "..."
}
```

**Topic Message Association**

```json
{
  "topic_id": "topic_001",
  "message_id": "msg_001",
  "relevance": 1.0,
  "relation": "primary"
}
```

注意我特意把 Topic 和 Message Association 分开。

因为一条消息可能同时涉及多个主题。

例如：

> 我们之前设计的 Personal Agent，现在想使用 Temporal 来实现后台任务。

这句话同时涉及：

- Personal Agent Architecture
- Temporal
- Background Execution

不要强制每条消息只能属于一个 Topic。

更合理的是：

- 一个 Primary Topic。
- 零到多个 Related Topics。

这能避免主题之间形成硬隔离。

## 3.3 Topic Detection：如何判断用户切换了主题？

我不建议每条消息都调用一个 LLM 来判断 Topic。

因为这会带来额外延迟和成本，而且很多时候根本没有必要。

我建议采用三级判断机制。

### 第一层：轻量级规则判断

先判断是不是明显的延续：

- 「继续」
- 「刚才那个」
- 「这个方案」
- 「你前面提到的」
- 「第二种方案」
- 「那如果换成 PostgreSQL 呢？」

如果是，优先关联当前 Active Topic。

但要注意，不能只依靠关键词。比如：

> 另一个问题，PostgreSQL 的 MVCC 是怎么实现的？

即使前面正在讨论 PostgreSQL，也可能是一个独立问题。

### 第二层：Topic Classification

如果规则无法确定，再调用一个便宜的模型判断：

输入：

```text
Current Message:
我们之前讨论的任务调度系统，
如果使用 Temporal 会怎么样？

Active Topic:
Personal Agent Architecture

Recent Topics:
1. Personal Agent Architecture
2. Distributed Scheduler
3. Rust Coding Agent

Topic Summaries:
...
```

输出：

```json
{
  "primary_topic": "Distributed Scheduler",
  "related_topics": [
    "Personal Agent Architecture",
    "Temporal"
  ],
  "intent": "continue",
  "confidence": 0.91
}
```

注意这里的 Intent 也很重要：

```text
NEW_TOPIC
CONTINUE_TOPIC
SWITCH_TOPIC
CROSS_TOPIC
GENERAL_QUESTION
UNCERTAIN
```

这比单纯做文本分类更有价值。

### 第三层：Agent 自主判断

遇到复杂情况，把候选 Topic 和相关历史摘要交给主模型判断。

例如：

> 那我们之前讨论的方案，是不是可以结合刚才提到的东西？

这可能需要同时检索几个 Topic，不能简单地归类到一个主题。

我建议分类结果只是 Context Engine 的建议，而不是强制绑定。

Agent 应该能够纠正分类、关联多个主题，必要时创建新主题。

## 3.4 Topic Lifecycle：主题本身也需要生命周期

我建议 Topic 至少具备以下状态：

| 状态 | 含义 |
|---|---|
| ACTIVE | 当前正在讨论 |
| PAUSED | 暂时搁置 |
| DORMANT | 长时间没有活动 |
| COMPLETED | 已完成 |
| ARCHIVED | 归档 |

例如：

```text
Personal Agent Architecture
    ACTIVE

Ad Platform
    PAUSED

Rust Coding Agent
    DORMANT

Tesla Interview Preparation
    COMPLETED
```

注意：

**ACTIVE Topic 不应该只有一个。**

一个用户可以同时有多个活跃项目，只是某一时刻存在一个主要的 Active Topic。

举个例子：

你上午讨论 Personal Agent，下午讨论广告投放系统，晚上又回到 Personal Agent。

系统不应该因为你下午切换了话题，就把上午的主题关闭。

它只需要改变当前 Topic Pointer。

## 3.5 Topic Summary：比完整历史更重要

每个 Topic 应该维护自己的结构化摘要。

例如：

```markdown
# Personal Agent Architecture

## Objective
构建一个 Single-Entry Personal Agent。

## Architecture Decisions
- 一个 Main Conversation。
- 内部允许多个独立 Execution Context。
- Context Engine 独立管理上下文。
- Task Service 与 Scheduler 解耦。

## Current Design
- Main Agent 负责统一交互。
- Context Engine 负责 Context Assembly。
- Execution Engine 负责异步任务。

## Open Questions
- Topic Detection 如何实现？
- Context Routing 如何避免主题污染？
- Event 如何回流？

## Important References
- OpenClaw Main Session
- OpenClaw Context Engine
- Temporal Durable Execution

## Last Updated
2026-12-17
```

这比简单生成一个「之前讨论了 Personal Agent」的摘要有用得多。

因为它不仅记录讨论过什么，还记录：

- 目标是什么。
- 已经做了什么决定。
- 当前进展是什么。
- 哪些问题还没解决。
- 哪些信息已经过时。

**我的建议：Topic Summary 应该是一个持续演化的工作状态，而不是一次性生成的历史摘要。**

## 3.6 Context Assembly：真正决定模型看到什么

这是最终的关键。

假设用户说：

> 我们继续之前的 Personal Agent 设计，特别是上下文管理。

系统先识别：

```text
Intent: CONTINUE_TOPIC

Primary Topic:
Personal Agent Architecture

Related Topics:
Context Engineering
OpenClaw Research
```

然后构建：

```text
                    User Message
                         |
                         v
                  Topic Resolver
                         |
                         v
                 Context Assembler
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      User Memory   Topic Summary   Recent Messages
          |              |              |
          +--------------+--------------+
                         |
                         v
                  Historical Recall
                         |
                         v
                    Task Context
                         |
                         v
                   Token Budget
                         |
                         v
                        LLM
```

我建议初期给不同信息设置独立预算，而不是让所有内容竞争一个无限增长的 Prompt。

例如：

| Context 类型 | 初始预算建议 |
|---|---:|
| System Instructions | 10% |
| User Profile | 5% |
| Active Topic Summary | 15% |
| Recent Conversation | 35% |
| Retrieved History | 20% |
| Related Topic Context | 10% |
| Buffer | 5% |

这些比例只是设计初始值，不是 OpenClaw 的配置，也不是固定最佳比例。

实际应根据模型窗口、消息复杂度和任务类型动态调整。

---

# 4. Compaction：如何在一个长期 Conversation 中持续工作？

官方文档：

[OpenClaw — Compaction](https://docs.openclaw.ai/concepts/compaction)

这里有一个非常重要的设计思想：

**Compaction 不等于删除历史，也不等于创建新 Conversation。**

它只改变后续请求中模型看到的历史表示。

## 4.1 OpenClaw 的 Compaction 机制

假设原始历史是：

```text
M1
M2
M3
...
M1000
```

达到上下文压力阈值后：

```text
M1-M700  ──> Summary Checkpoint

M701-M1000 ──> 保留原始消息
```

之后模型看到：

```text
Summary Checkpoint
+
M701-M1000
```

而原始 Transcript 仍然存在。

默认配置中：

- `keepRecentTokens` 为 20000。
- 自动 Compaction 默认开启。
- Compaction 前可以执行 Memory Flush。
- 工具调用与对应的 Tool Result 尽可能保持完整配对。
- Compaction 支持在同一轮工具执行过程中处理上下文压力。

值得注意的是，OpenClaw 的 Checkpoint 不只是普通摘要。

它有固定的结构：

| 字段 | 内容 |
|---|---|
| Goal | 当前目标 |
| Pending asks | 尚未完成的请求 |
| In progress | 正在进行的事情 |
| Next | 下一步 |
| Done | 已完成的事情 |
| Decisions | 已做出的决定 |
| Constraints | 约束条件 |
| Exact identifiers | 路径、ID、命令等精确信息 |
| Unverified | 尚未验证的信息 |

这个结构很值得借鉴。

因为普通摘要容易丢失任务状态和决策依据。

## 4.2 但它存在一个与你需求相关的局限

默认 Compaction 是针对整个 Session 的历史进行压缩。

它并不是天然按照 Topic 独立压缩的。

例如：

```text
一个 Main Conversation

├── Personal Agent
├── Redis
├── 广告投放系统
├── Rust Coding Agent
└── 健身
```

如果所有内容都进入同一个全局 Checkpoint，可能出现：

- 不同主题的信息被混合。
- 旧主题的详细决策被过度压缩。
- 后续切换主题时，无法准确恢复完整上下文。
- 某些长期项目的重要信息被普通聊天内容稀释。

所以我建议：

**不要只做 Conversation-level Compaction，还应该做 Topic-level Compaction。**

两种机制并存：

```text
Main Conversation
       |
       v
Conversation Compaction
       |
       +---- Overall State
       |
       v
Topic Index
       |
       +---- Topic A Summary
       |
       +---- Topic B Summary
       |
       +---- Topic C Summary
       |
       v
Historical Messages
```

Conversation Compaction 负责整体连续性。

Topic Compaction 负责主题内部的知识和工作状态。

这两者解决的是不同问题。

## 4.3 Memory：OpenClaw 的另一层长期记忆

OpenClaw 的 Memory 设计也值得研究。

官方文档：

[OpenClaw — Memory](https://docs.openclaw.ai/concepts/memory)

它主要有几层：

| 层次 | 存储 | 用途 |
|---|---|---|
| User Profile | USER.md | 稳定用户偏好 |
| Long-term Memory | MEMORY.md | 长期事实和决定 |
| Episodic Memory | Daily Notes | 具体事件和历史 |
| Review | DREAMS.md | 后台记忆整理记录 |

另外，它还有 Dreaming 机制。

可以理解为 Agent 在后台定期整理记忆：

```text
Daily Notes
     |
     v
Candidate Extraction
     |
     v
Importance / Frequency / Diversity
     |
     v
Consolidation
     |
     v
MEMORY.md
```

不是所有聊天内容都进入长期记忆。

而是经过筛选、合并、去重后，才进入稳定记忆。

这一点非常重要。

如果你允许 Agent 自动整理长期记忆，却没有控制写入质量，最终 Memory 也会变成另一个垃圾堆。

另外，OpenClaw 的 Memory Search 支持关键词和向量混合搜索，并结合时间衰减、重要性和多样性排序。它也支持仅关键词搜索的配置。[OpenClaw](https://docs.openclaw.ai/concepts/memory?utm_source=chatgpt.com)

这意味着它的 Memory 设计并不只是把 Markdown 文件塞进 Prompt。

---

# 5. Background Execution：后台任务如何独立于 Main Session？

这是 OpenClaw 第二个值得深入研究的部分。

相关官方文档：

- [Sub-agents](https://docs.openclaw.ai/subagents)
- [Automation](https://docs.openclaw.ai/automation)
- [Cron Jobs](https://docs.openclaw.ai/cli/cron)

这里有一个重要的架构思想：

**后台任务可以拥有独立的执行上下文，但不需要拥有独立的用户交互入口。**

## 5.1 Subagent：任务执行与主对话分离

例如：

用户在 Main Session 说：

> 帮我研究一下目前主流开源 Personal Agent 的架构，整理一份报告。

Main Agent 可以创建一个 Subagent：

```text
                MAIN SESSION
                     |
                     v
                  Main Agent
                     |
                     v
                Spawn Subagent
                     |
             +-------+-------+
             |               |
             v               v
         Task Context    Task Objective
             |               |
             +-------+-------+
                     |
                     v
                Subagent Run
                     |
                     v
                 Research
                     |
                     v
                Final Result
                     |
                     v
               Announce Result
                     |
                     v
                Main Session
```

Subagent 不需要读取 Main Session 的全部历史。

它只需要：

- 任务目标。
- 必要的 Topic Summary。
- 相关历史信息。
- 所需工具和权限。

执行完成后，结果通过 Announce 机制回到父任务。

这里需要区分：

- 普通 Subagent：适合并行工作，完成后向父任务汇报。
- Persistent Visible Session：可以长期存在，用户可以直接进入并控制它。

你追求的是一个统一交互入口，所以普通 Subagent 通常更符合你的需求。

## 5.2 Cron：定时任务并不一定需要 Main Session 执行

OpenClaw 的 Cron 有一个很值得研究的设计。

它支持四种 Session Target：

| Target | 作用 | 上下文 |
|---|---|---|
| main | 在 Main Session 执行 | 使用主会话上下文 |
| isolated | 独立执行 | 每次使用新上下文 |
| current | 创建任务时关联的会话 | 可以读取有限的原始会话历史 |
| session:id | 指定持久 Session | 可以跨执行保留上下文 |

这四种模式非常有价值。

例如：

**场景 A：每天早上提醒我锻炼。**

```text
Cron
  |
  v
Main Session
  |
  v
提醒用户
```

不需要创建一个独立 Agent。

**场景 B：每天早上研究 AI 新闻。**

```text
Cron
  |
  v
Isolated Execution
  |
  v
Research Agent
  |
  v
Generate Report
  |
  v
Announce to Main Session
```

研究任务独立执行，不需要携带整个主对话。

**场景 C：每周检查 Personal Agent 项目的进展。**

```text
Cron
  |
  v
Current Session Job
  |
  v
Read Bounded Conversation History
  |
  v
Analyze Progress
  |
  v
Report to Main
```

这里可以读取创建任务时关联的 Conversation 的有限历史。

这正是你想要的：**任务可以关联一个 Topic，但执行过程不必占用 Main Conversation 的上下文。**

## 5.3 Cron 的持久化与可靠性

OpenClaw 的 Scheduler 运行在 Gateway 中。

任务定义、运行状态和历史记录保存在共享 SQLite 数据库中。

因此：

- Gateway 重启后，定时任务定义不会丢失。
- 可以记录任务执行历史。
- 支持任务恢复与执行状态管理。
- 支持不同的执行模式。
- 支持任务完成后向目标 Conversation 投递结果。

需要注意，Scheduler 依赖 Gateway 运行，并不是一个完全独立于 Gateway 的分布式调度集群。

这与你之前提出的千万级定时任务目标有明显区别：OpenClaw 的 Cron 更适合作为个人 Agent 的任务调度参考，而不能直接作为你大规模调度系统的技术选型。

官方资料：[How Automations Work](https://docs.openclaw.ai/automation/cron-jobs/how-it-works)

## 5.4 Event 回流：如何让后台任务回到 Main Session？

我认为这是 OpenClaw 整个架构中非常漂亮的一个设计。

例如：

```text
Main Conversation
       |
       | 创建任务
       v
Task Service
       |
       v
Background Execution
       |
       | 执行完成
       v
Event / Result
       |
       v
Delivery Router
       |
       v
Main Conversation
       |
       v
用户看到结果
```

这里并不是简单地向用户发一条 Notification。

OpenClaw 的 `announce` 机制有一个重要特点：

**成功投递的结果可以写入目标 Conversation 的 Transcript。**

例如：

用户：

> 每天帮我研究 AI Agent 新闻。

第二天：

Agent 后台完成研究。

Main Conversation 收到：

```text
[System Event]

Background task completed.

Task: AI Agent News Research

Result:
Found 8 important developments.

Summary:
...
```

这条结果成为 Conversation 的历史内容。

下一次用户说：

> 昨天那个研究里提到的第二个项目，展开说说。

Agent 就可以在同一个 Main Conversation 中继续讨论。

而且官方 Delivery 机制还处理了几个容易忽视的问题：

- 确认渠道投递成功后才提交可见结果。
- 结果记录关联 Job 和 Run。
- 重试不会重复写入同一结果。
- 结果可以在主会话正在运行时提交，但保持 Transcript 顺序。
- 如果投递到其他 Conversation，则结果写入目标 Conversation，而不是同时写入创建任务的 Conversation。

参考：[Automation Delivery](https://docs.openclaw.ai/automation/cron-jobs/delivery)

## 5.5 Heartbeat：没有用户消息时，Main Agent 如何继续工作？

这也是 Single-Entry Agent 的重要组成部分。

传统 Chatbot：

```text
User Message
     |
     v
Agent
     |
     v
Response
     |
     v
等待下一条消息
```

OpenClaw：

```text
                  Main Agent
                      ^
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       User       Heartbeat    Background
       Input        Event        Event
```

Heartbeat 定期唤醒 Main Session。

它可以处理积压事件、检查待办事项、执行主动性任务。

但要特别注意：

**Heartbeat 本身不是 Scheduler，也不是任务执行引擎。**

它更像一个定期触发 Main Agent 的机制。

精确的定时任务应该由 Cron 负责。

需要立即处理的事件则可以通过事件投递机制唤醒相关 Agent。

这样才能避免把所有工作都塞进 Heartbeat。

---

# 6. 将整个 OpenClaw 机制串起来

现在我们把前面四个部分合在一起。

假设用户有以下行为：

**第一天：**

> 我想设计一个 Personal Agent，最好只有一个聊天入口。

**第二天：**

> 帮我研究一下 Temporal 的 Durable Execution。

**第三天：**

> 我们继续之前的 Personal Agent 设计，考虑怎么接入 Temporal。

**第四天：**

> 每天早上帮我收集 AI Agent Platform 的重要技术进展。

**第五天：**

> 昨天的研究有什么新发现？

一个合理的系统应该这样工作：

```text
                    MAIN CONVERSATION
                            |
                            v
                     Context Engine
                            |
                 +----------+----------+
                 |                     |
                 v                     v
            Topic Resolver       Intent Resolver
                 |                     |
                 v                     v
          Personal Agent          CONTINUE
                 |                     |
                 +----------+----------+
                            |
                            v
                    Context Assembly
                            |
                 +----------+----------+
                 |          |          |
                 v          v          v
             Profile    Topic A    History
                            |
                            v
                           LLM
                            |
                            v
                       Main Agent
                            |
               +------------+------------+
               |                         |
               v                         v
           Reply User               Create Job
                                         |
                                         v
                                   Task Service
                                         |
                                         v
                                     Scheduler
                                         |
                                         v
                                  Execution Engine
                                         |
                                         v
                                    Research
                                         |
                                         v
                                     Result
                                         |
                                         v
                                    Event Bus
                                         |
                                         v
                                   Main Agent
                                         |
                                         v
                                  Context Update
                                         |
                                         v
                                    Main Chat
```

你会发现：

用户始终在一个 Conversation 里。

但是系统内部已经存在多个相互独立的生命周期：

- Conversation Lifecycle
- Topic Lifecycle
- Memory Lifecycle
- Task Lifecycle
- Execution Lifecycle
- Event Lifecycle

这才是完整的架构。

---

# 7. 我建议你自己的系统如何借鉴 OpenClaw

这里我不建议完全照搬。

我认为 OpenClaw 有三个值得直接学习的地方，也有两个你应该进一步增强的地方。

## 7.1 值得直接借鉴的部分

| OpenClaw 设计 | 建议 |
|---|---|
| Main Session | 保留一个长期的用户主 Conversation |
| Context Engine | 独立成 Context Service / Engine |
| Compaction | 保留原始 Transcript，压缩只改变模型视图 |
| Memory 与 Context Engine 分离 | 保持职责独立 |
| Main Session Event Convergence | 让后台事件统一进入主交互层 |
| Cron Execution Modes | 参考 main / isolated / current / custom |
| Subagent Announce | 后台任务通过事件回流 |

## 7.2 我认为应该增强的部分

### 增强一：显式 Topic Management

OpenClaw 的 Main Session 和 Context Engine 并没有提供完整的 Topic 管理模型。

我建议你将 Topic 作为正式领域对象。

尤其是：

- Topic Detection
- Topic Association
- Topic Summary
- Topic Switching
- Cross-topic Retrieval
- Topic Lifecycle

这是你与普通聊天 Agent 拉开差距的地方。

### 增强二：Topic-aware Context Assembly

不要让全局 Conversation Summary 承担所有上下文恢复工作。

应该支持：

```text
Context Assembly
    |
    +---- Global User Context
    |
    +---- Active Topic Context
    |
    +---- Related Topic Context
    |
    +---- Recent Conversation
    |
    +---- Retrieved Historical Messages
    |
    +---- Active Task Context
```

不同场景使用不同的上下文组合。

---

# 8. 最终推荐架构：Single-Entry Multi-Context Agent

这是我综合 OpenClaw 的实现和你的目标后，建议采用的架构。

```text
                    USER
                      |
                      v
             UNIFIED CONVERSATION
                      |
                      v
                  MAIN AGENT
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Context     Intent       Task
       Engine      Router      Service
          |           |           |
          v           v           v
       Topic       Main /       Job
       Resolver    Async       Manager
          |           |           |
          v           |           v
       Memory        |       Scheduler
       Retrieval     |           |
          |           |           v
          +-----------+      Execution Engine
                      |           |
                      |      +----+----+
                      |      |    |    |
                      |      v    v    v
                      |    Agent Workflow Script
                      |      |    |    |
                      |      +----+----+
                      |           |
                      |           v
                      |       Task Result
                      |           |
                      |           v
                      +------ Event Bus
                                  |
                                  v
                             Main Agent
                                  |
                                  v
                                USER
```

建议的核心领域对象：

| 对象 | 职责 | 是否长期存在 |
|---|---|---|
| User | 用户身份和偏好 | 是 |
| Conversation | 用户唯一主要交互入口 | 是 |
| Message | 原始对话记录 | 是 |
| Topic | 主题及其工作状态 | 是 |
| TopicMessage | 消息与主题的关联 | 是 |
| Memory | 跨主题长期记忆 | 是 |
| Task | 用户委托的工作 | 是 |
| TaskRun | 某次具体执行 | 是 |
| Event | 系统内部事件 | 按策略保留 |
| ContextSnapshot | 某次推理实际使用的上下文 | 建议保留审计记录 |

其中有一个我特别建议你注意：

**Task 和 Topic 不能合并。**

例如：

Topic：

```text
AI Agent Technology Research
```

可以关联多个 Task：

```text
Task 1: 每天收集 AI 新闻
Task 2: 研究 OpenClaw 架构
Task 3: 比较 Hermes 和 LangGraph
Task 4: 每周整理研究报告
```

Topic 表示长期关注的事情。

Task 表示需要完成的工作。

它们的生命周期完全不同。

# 9. 最值得落地的工程设计：Topic-aware Context Engine

如果让我负责这个项目，我会把 Context Engine 拆成下面几个内部组件。

| 组件 | 核心职责 |
|---|---|
| Message Ingestion | 保存原始消息，建立索引 |
| Topic Resolver | 判断当前消息属于哪个主题 |
| Topic Manager | 创建、合并、切换、归档 Topic |
| Context Retriever | 搜索相关历史消息和 Memory |
| Context Assembler | 组合本次 LLM 所需上下文 |
| Context Compactor | 压缩 Conversation 和 Topic 历史 |
| Memory Consolidator | 提炼长期记忆 |
| Context Evaluator | 检查上下文是否相关、是否遗漏重要信息 |

### 一次完整的处理流程

```text
User Message
     |
     v
Message Ingestion
     |
     v
Lightweight Intent Detection
     |
     v
Topic Resolution
     |
     +---- Existing Topic
     |         |
     |         v
     |    Update Topic State
     |
     +---- New Topic
               |
               v
          Create Topic
               |
               v
       Context Retrieval
               |
               v
       Context Assembly
               |
               v
              LLM
               |
               v
         Agent Response
               |
               v
        Persist Transcript
               |
               v
       Async Topic Maintenance
               |
        +------+------+
        |             |
        v             v
   Update Summary  Memory Extraction
```

这里我建议一个重要的优化：

**Topic Maintenance 尽可能异步执行，不要阻塞用户正常对话。**

但有一个例外：当当前消息的 Topic 无法确定，并且这个判断会明显改变 Context Assembly 时，需要先完成必要的主题解析。

---

# 10. 实施顺序：不要一开始就做完整的智能上下文系统

我建议分四个 Milestone。

| 阶段 | 实现内容 | 验收标准 |
|---|---|---|
| M1 | Main Conversation + Transcript + Compaction | 一个 Conversation 可以长期使用 |
| M2 | Topic Resolver + Topic Summary | 可以在多个主题间自由切换并恢复 |
| M3 | Context Assembly + Historical Retrieval | 不相关的主题不会污染当前上下文 |
| M4 | Background Execution + Event Delivery | 后台任务独立运行，完成后回到主入口 |

其中 M2 是整个项目最有意思的阶段。

建议设计以下测试：

| 测试场景 | 预期行为 |
|---|---|
| 连续讨论同一个主题 | 保持 Topic |
| 突然提出独立知识问题 | 不携带无关历史 |
| 从 Topic A 切换到 Topic B | 更新 Active Topic |
| 从 B 切回 A | 恢复 A 的摘要和历史 |
| 一句话涉及两个主题 | 支持多 Topic 关联 |
| 用户说「继续昨天的讨论」 | 检索正确历史 |
| Topic 已经很久没有讨论 | 仍然可以恢复 |
| 长时间讨论多个主题 | 各 Topic Summary 独立维护 |

特别建议加入一个测试：

**用户在两个相似 Topic 之间切换。**

例如：

- Personal Agent Scheduler
- 广告投放系统 Scheduler

二者都涉及定时任务，但不能把各自的技术决策混在一起。

这是 Topic-aware Context Engine 是否真正有效的关键测试。

---

# 11. 研究结论：哪些是 OpenClaw 已经做到的，哪些需要你自己实现？

最后总结一下，避免混淆。

| 能力 | OpenClaw 当前设计 | 你的系统建议 |
|---|---|---|
| 单一 Main Conversation | 已支持 | 直接借鉴 |
| 跨设备共享入口 | 已支持 | 直接借鉴 |
| 长期 Transcript | 已支持 | 直接借鉴 |
| Context Assembly 插件 | 已支持 | 直接借鉴 |
| 自动 Compaction | 已支持 | 增加 Topic 级压缩 |
| Memory Retrieval | 已支持 | 增加 Topic-aware Retrieval |
| Memory Consolidation | 已支持 Dreaming | 借鉴并增强 |
| 显式 Topic 实体 | Main Session 不是 Topic 管理系统 | 自己实现 |
| 多 Topic 消息关联 | 没有完整的通用 Topic 管理机制 | 自己实现 |
| Topic Lifecycle | 没有完整的通用实现 | 自己实现 |
| Topic-aware Context Routing | 可通过 Context Engine 扩展 | 自己实现 |
| Subagent Background Execution | 已支持 | 直接借鉴 |
| Cron 多种执行模式 | 已支持 | 直接借鉴 |
| Event 回流 Main Session | 已支持 | 直接借鉴 |
| Heartbeat | 已支持 | 直接借鉴 |

## 官方资料索引

以下是本次调研最值得保留的资料，建议按照这个顺序阅读：

| 顺序 | 文档 | 重点 |
|---|---|---|
| 1 | [Main Session](https://docs.openclaw.ai/concepts/main-session) | 统一入口和事件汇聚 |
| 2 | [Context Engine](https://docs.openclaw.ai/concepts/context-engine) | 上下文生命周期和插件接口 |
| 3 | [Compaction](https://docs.openclaw.ai/concepts/compaction) | 长对话压缩 |
| 4 | [Memory Architecture](https://docs.openclaw.ai/concepts/memory-architecture) | 长期记忆整理 |
| 5 | [Memory Search](https://docs.openclaw.ai/concepts/memory-search) | 历史检索 |
| 6 | [Subagents](https://docs.openclaw.ai/subagents) | 后台 Agent |
| 7 | [Cron Jobs](https://docs.openclaw.ai/cli/cron) | 多种定时执行模式 |
| 8 | [Automation Delivery](https://docs.openclaw.ai/automation/cron-jobs/delivery) | 结果回流 |
| 9 | [Session Management](https://docs.openclaw.ai/concepts/session) | Session 生命周期 |

---

# 12. 我最想强调的三个结论

经过这次梳理，我认为有三个判断值得你在架构设计中坚持。

**第一，不要把 Topic 做成 Session。**

Topic 是知识和工作状态的组织方式，不应该成为用户必须管理的独立聊天空间。

一个 Conversation 可以容纳无限多个 Topic，Topic 之间可以建立关联。

**第二，不要把 Context 当成 Transcript。**

Transcript 是事实记录。

Topic Summary 是主题状态。

Memory 是长期知识。

Context 是某一次推理需要的信息集合。

这四者必须分开。

**第三，不要让 Main Agent 成为整个系统的执行瓶颈。**

Main Agent 是用户交互和决策中心，不是所有任务的执行中心。

后台任务应该有自己的执行生命周期、资源管理、状态持久化和失败恢复机制。

---

## 我的最终架构判断

我会把你的产品定义为：

**A Persistent Personal Agent with Dynamic Context Orchestration.**

它的核心不是一个永远不结束的聊天 Session，而是一个持续存在的个人 Agent。

用户永远只需要一个入口。

Agent 自己负责：

- 识别用户正在讨论什么。
- 判断哪些历史值得回忆。
- 决定什么时候切换主题。
- 管理长期项目的状态。
- 启动和协调后台任务。
- 接收外部事件。
- 在适当的时候主动联系用户。

而且我想补充一个很重要的设计原则：

**不要要求 Agent 每次都准确理解整个用户的世界，而应该让它在需要时能够准确找到相关的那一小部分世界。**

这才是解决无限上下文问题的正确方向。

对于你接下来的开发，我建议优先攻克 **Topic Model + Topic Resolution + Context Assembly**。这三个组件决定了你的 Single-Entry Agent 究竟只是一个长聊天窗口，还是一个真正能够长期理解用户、管理多个主题的 Personal Agent。
