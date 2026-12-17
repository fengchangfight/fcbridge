你的直觉是对的。**如果真的把几个月甚至几年的全部聊天记录、任务执行记录、工具调用结果都塞进 Context Window，这个系统很快就不可用了。**

我查了一下 Google 在 2026 年 12 月发布的 Gemini Agent 官方说明，以及 Google Cloud 的 Agent Sessions 和 Memory Bank 技术文档。

有一个很有意思的发现：

**Google 在产品层面采用单一持续对话，但在技术架构层面仍然保留了 Session、Event、State、Memory 这些不同概念。**

这恰好说明：单入口和单一上下文是两回事。

## 1. Gemini Agent 到底公开了什么？

先看官方确认的产品行为：

- Agent 使用一条持续的 Conversation Thread。
- 普通问答、长期计划、后台任务都可以进入这条对话。
- 可以在后台执行多个任务，同时继续聊天。
- 可以针对某一条 Agent 回复进行 Reply，引用特定消息继续讨论。
- 可以跨设备继续同一个 Agent 对话。
- 删除整个 Agent 历史时，会同时删除相关定时任务和后台子任务。

官方文档：[Gemini Agent 使用与管理](https://support.google.com/gemini/answer/19051148?utm_source=chatgpt.com)

但需要区分：

**Google 并没有公开 Gemini 消费者版 Agent 的完整 Prompt Assembly 算法，也没有说明它每轮究竟选取多少历史消息、如何压缩历史。**

所以，下面我会把 Google 已经公开的架构能力和我对其可能实现方式的推测分开。

## 2. Google 的底层架构给了我们什么线索？

Google Cloud 的 Gemini Agent 平台公开了两个非常重要的概念。

### A. Sessions：保存交互历史

[Google Gemini Sessions 文档](https://docs.cloud.google.com/gemini/platform/scale/sessions?utm_source=chatgpt.com)

它把交互数据分成：

| 概念 | 职责 |
|---|---|
| Session | 一段交互的逻辑容器 |
| Event | 用户消息、Agent 回复、工具调用等事件 |
| State | 当前交互过程中的临时状态 |
| Memory | 跨 Session 持续存在的个人记忆 |

注意，Event 不只是聊天消息，还包括 Agent 执行过程中的行为。

例如：

```text
Session
  ├── Event: User asks to research RabbitMQ
  ├── Event: Agent starts research
  ├── Event: Tool calls search
  ├── Event: Tool returns 20 documents
  ├── Event: Agent summarizes findings
  └── Event: User asks a follow-up

State
  ├── current_task_id
  ├── execution_status
  └── intermediate_results
```

这里有一个重要区别：

**历史记录是完整的，但当前上下文不必是完整的。**

### B. Memory Bank：长期记忆

[Google Gemini Memory Bank 文档](https://docs.cloud.google.com/gemini/platform/scale/memory-bank?hl=en&utm_source=chatgpt.com)

Google 公开的 Memory Bank 支持：

1. 从历史对话中自动提取记忆。
2. 将记忆作为独立的信息单元保存。
3. 跨 Session 使用这些记忆。
4. 根据当前任务检索相关记忆，而不是每次加载全部记忆。
5. 持续更新和完善已经保存的记忆。

例如：

历史对话中，用户说过：

- 喜欢 Rust。
- 正在开发 Personal Agent。
- 不喜欢本地运行大型 Embedding Model。
- 希望系统保持轻量。

这些信息可以被提炼成独立 Memory。

当用户询问 Rust Agent 架构时，系统可以检索相关记忆，而不是重新读取过去几个月的全部聊天记录。

这就是 Google 已经公开的技术思路。

---

## 3. 我推测 Gemini Agent 的实际上下文组装可能是什么样的？

这里是我的架构推测，不是 Google 已确认的内部实现。

我认为合理的实现应该是五层：

```text
              User Input
                  |
                  v
        +-------------------+
        | Intent / Context  |
        | Classification    |
        +-------------------+
                  |
                  v
        +-------------------+
        | Context Assembly  |
        +-------------------+
                  |
       +----------+----------+
       |          |          |
       v          v          v
   Recent      Long-term   Active Task
   History     Memory      Context
       |          |          |
       +----------+----------+
                  |
                  v
           Relevant History
                  |
                  v
           System Prompt
                  |
                  v
                LLM
```

具体来说：

| 上下文层 | 内容 | 加载策略 |
|---|---|---|
| System Context | Agent 身份、行为规范 | 每次加载 |
| Recent History | 最近的对话消息 | 每次加载，限制长度 |
| Long-term Memory | 用户偏好、目标、重要事实 | 按需检索 |
| Active Task Context | 当前正在执行的任务 | 按任务加载 |
| Historical Context | 过去的相关对话、任务结果 | 按需检索 |

其中最关键的是：

**Recent History 和 Historical Context 必须分开。**

假设用户现在问：

> 上次我们讨论的 RabbitMQ DLQ 方案，能不能继续优化？

系统不应该把最近 100 条消息全部塞进去，而应该：

1. 识别这是一个历史话题延续请求。
2. 搜索历史交互记录。
3. 找到 RabbitMQ DLQ 相关的历史讨论。
4. 提取当时的设计结论和未解决问题。
5. 将其加入当前 Context。

而用户如果突然问：

> 7 英寸是多少厘米？

就没必要检索 RabbitMQ，也没必要加载长期记忆中的所有信息。

这其实也是你之前关注的 Context Independence 问题。

## 4. 对你的 Personal Agent，我建议再进一步

我认为可以借鉴 Google 的产品理念，但上下文管理最好设计得更明确。

尤其是你希望支持：
- 一个用户长期只有一个 Agent 入口。
- 多个并行任务。
- 定时任务持续激发。
- 语音和文字统一接入。
- Agent 可以主动通知。
- 历史对话可以随时恢复。

我会采用下面的结构：

```text
Personal Agent
│
├── Identity Context
│   ├── Agent Persona
│   ├── User Profile
│   └── Global Instructions
│
├── Conversation Timeline
│   ├── Message 1
│   ├── Message 2
│   ├── Task Started
│   ├── Agent Notification
│   ├── Message 3
│   └── Task Completed
│
├── Memory System
│   ├── Stable Memory
│   ├── Evolving Memory
│   └── Topic / Project Memory
│
├── Task Contexts
│   ├── Task A Context
│   ├── Task B Context
│   └── Task C Context
│
└── Context Assembler
    ├── Intent Classification
    ├── Context Retrieval
    ├── Context Compression
    ├── Relevance Ranking
    └── Token Budget Management
```

这里有三个设计原则，我认为尤其重要。

### 原则一：Timeline 不等于 Context

Timeline 是用户和 Agent 交互的完整历史记录。

Context 是当前这一轮 LLM 推理所需要的信息集合。

二者绝对不能混为一谈。

### 原则二：每个 Task 应该拥有独立上下文

例如：

用户同时让 Agent：

- 研究 RabbitMQ。
- 每天监控 AI 新闻。
- 帮忙设计个人知识库。

这三个任务应该有各自的 Context。

它们可以共享 User Memory，但不应该互相污染执行上下文。

### 原则三：Agent 应该具备 Context Selection 能力

这是我认为最有价值的一层。

不要每次都机械地执行：

```text
System Prompt
+ User Memory
+ Last 20 Messages
+ Active Tasks
```

而应该先判断：

```text
当前请求是什么性质？

├── Simple Query
│   └── 直接回答，不加载历史
│
├── Conversation Continuation
│   └── 加载最近对话
│
├── Historical Reference
│   └── 检索历史相关内容
│
├── Task Continuation
│   └── 加载对应 Task Context
│
├── New Complex Task
│   └── 创建独立 Execution Context
│
└── Personalization Required
    └── 检索相关 User Memory
```

这实际上就是一个 Context Router。

---

## 5. 一个我认为非常重要的结论

你现在做的 Personal Agent，最好把三个概念彻底分开：

| 概念 | 解决的问题 |
|---|---|
| Agent Identity | 我是谁？我服务哪个用户？ |
| Conversation Timeline | 我们过去发生过什么？ |
| Execution Context | 我现在为了完成任务需要知道什么？ |

而 Memory 是连接这三者的信息层。

**用户看到的是一个永远持续存在的 Agent，系统内部却应该是多个相互隔离、按需关联的上下文空间。**

我甚至认为，你的 Context Assembler 应该成为 Personal Agent 中一个独立的核心模块，而不是简单地放在 Orchestrator 里做几次历史消息拼接。

这会直接影响系统的成本、响应速度、长期记忆质量，以及多任务并行时的稳定性。
