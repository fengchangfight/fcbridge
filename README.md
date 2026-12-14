# fcbridge# Personal Agent Platform
## Architecture Design — V0.1

**Status:** Initial Draft  
**Purpose:** Seed Architecture Document  
**Scope:** Product Architecture, Domain Model, Orchestration, Task Management, Execution Infrastructure, Scheduling, Multimodal Input

---

# 1. Vision & Background

## 1.1 Background

当前 Agent 产品主要采用传统的 Session-oriented 交互模式：

- 用户通过独立会话发起请求。
- Agent 基于 LangGraph 构建执行流程。
- Model 负责推理和工具选择。
- Tools 可以通过 Subgraph 机制封装专业能力，支持复杂调用、并发执行和动态装配。
- Hooks 负责执行过程中的扩展逻辑。

这种模式适合交互式任务，但在以下场景存在局限：

1. 用户需要管理多个独立 Session，缺乏统一的个人工作入口。
2. 任务通常与当前会话绑定，缺乏跨会话的长期上下文和主题管理。
3. 长时间运行的任务、后台任务、定时任务缺少统一的生命周期管理。
4. 缺乏任务级别的调度和资源管理能力。
5. 传统请求响应模式难以支持多个任务并行执行、任务间依赖和动态任务转移。
6. 当前主要支持文本输入，需要扩展语音等多模态交互能力。

## 1.2 Product Vision

构建一个 User-oriented Personal Agent。

每个用户拥有一个统一的 Personal Agent 入口，用户可以在这里提出任何问题、发起任何任务，或者安排未来执行的工作。

Personal Agent 自动负责：

- 理解用户意图。
- 识别和匹配已有 Topic。
- 必要时创建新的 Topic。
- 将复杂请求拆解为多个子任务。
- 将任务路由到适合的 Agent 能力。
- 支持多个 Topic 或 Agent 协同执行。
- 支持同步交互和异步后台执行。
- 支持定时、周期性任务。
- 持续跟踪任务进度和结果。
- 将执行结果反馈到统一入口。

核心设计原则：

**One User, One Unified Entry, Multiple Topics, Multiple Tasks, Asynchronous Execution.**

## 1.3 Architecture Goals

| Goal | Description |
|---|---|
| Unified Interaction | 用户只有一个统一入口，不需要主动选择 Session 或 Agent |
| Intelligent Orchestration | 自动理解意图、匹配 Topic、规划和路由任务 |
| Long-term Context | 跨 Session、Task 积累用户和 Topic 上下文 |
| Async Execution | 支持长时间运行的后台任务 |
| Durable Execution | 任务状态持久化，支持故障恢复 |
| Flexible Scheduling | 支持立即执行、延迟执行和周期执行 |
| Horizontal Scalability | Agent Worker 可以独立扩展 |
| Runtime Reusability | 最大化复用现有 LangGraph、Subgraph 和 Tool 体系 |
| Multimodal Input | 支持文本、语音及未来更多输入方式 |
| Extensibility | 支持未来引入其他 Agent Framework 和执行能力 |

---

# 2. Core Domain Model

首先明确核心领域对象。

| Concept | Description |
|---|---|
| User | 用户身份，是整个 Personal Agent 的归属主体 |
| Personal Agent | 用户的长期存在的个人 Agent 实例 |
| Topic | 用户长期关注的主题或工作领域 |
| Task | 用户提出的一项具体工作 |
| Execution | Task 的一次实际执行尝试 |
| Agent | 负责特定领域或任务类型的 Agent 执行逻辑 |
| Worker | 承载 Agent Execution 的计算资源 |
| Schedule | 定时或周期性触发任务的规则 |
| Event | 系统内发生的状态变化和执行事件 |
| Session | 用户与 Personal Agent 的交互记录，不再是任务和上下文的唯一边界 |

## 2.1 User & Personal Agent

User 是系统的顶层归属和数据隔离单位。

每个 User 拥有一个逻辑上的 Personal Agent。

Personal Agent 不等同于一个常驻运行的 LLM 实例，而是由以下能力共同组成：

- 用户长期上下文。
- Topic 管理。
- Task 管理。
- Orchestration。
- Agent Execution。
- Schedule 管理。
- 用户交互记录。

Personal Agent 的生命周期与用户绑定，而不是与某个 Session 绑定。

## 2.2 Topic

Topic 是长期上下文和任务组织的基本单位。

例如：

- 美股市场研究。
- AI 行业动态。
- NVIDIA 公司研究。
- 某个持续进行的投资研究项目。

Topic 不等同于 Session，也不等同于 Task。

一个 Topic 可以关联：

- 多个历史 Tasks。
- 多个正在执行的 Tasks。
- 多个 Agent Executions。
- 历史执行结果。
- 持续积累的上下文和知识。

Topic 的作用是让 Agent 能够跨越单次任务和交互，积累长期上下文。

Topic 需要有独立的 Metadata，例如：

- topic_id
- user_id
- name
- description
- status
- created_at
- updated_at
- context_reference
- metadata

Topic 的创建、合并、归档和重新归属由 Topic Service 管理。

Topic Resolution 由 Orchestrator 发起，但不应该将 Topic 的持久化管理职责放进 Orchestrator。

## 2.3 Task

Task 是整个系统调度和生命周期管理的核心实体。

Task 表示用户希望完成的一项工作，而不是一次对话或一次模型调用。

Task 可以：

- 由用户直接创建。
- 由 Orchestrator 自动创建。
- 由其他 Task 拆解产生。
- 由 Schedule 定时触发。
- 由其他 Task 的执行结果触发。

一个 Task 可以关联一个或多个 Topic。

一个复杂 Task 可以进一步拆分成多个 Child Tasks，并通过依赖关系组成 Task Graph。

例如：

用户提出：

"帮我研究一下最近 AI 行业的变化，并分析这些变化对 NVIDIA 的影响。"

Orchestrator 可以拆解为：

- Task A：收集近期 AI 行业动态。
- Task B：研究 NVIDIA 最新业务和市场信息。
- Task C：分析行业变化对 NVIDIA 的潜在影响。
- Task D：汇总分析结果。

Task A、B 可以并行执行，Task C 依赖 A、B，Task D 依赖 C。

## 2.4 Execution

Task 和 Execution 必须分离。

Task 表示用户希望完成的工作；Execution 表示实际的一次执行尝试。

例如：

- Task 创建后可能等待执行。
- Execution 可能失败。
- Task 可以触发新的 Execution。
- 同一个 Task 可以有多次 Execution。
- Execution 可以在不同 Worker 上执行。

Execution 应记录：

- execution_id
- task_id
- attempt_number
- agent_type
- worker_id
- execution_status
- started_at
- completed_at
- error
- checkpoint_reference
- resource_usage
- metadata

这种分离使系统可以独立管理业务任务和具体执行过程。

例如，某个 Execution 因 Worker 宕机而失败，Task 可以继续存在，并在恢复后启动新的 Execution。

## 2.5 Agent vs Worker

Agent 和 Worker 是两个不同层次的概念。

**Agent 表示执行逻辑，Worker 表示计算资源。**

Agent 定义：

- 使用什么模型。
- 使用哪些 Tools。
- 使用什么 Graph。
- 如何推理。
- 如何完成特定类型的任务。

Worker 负责：

- 获取 Execution。
- 分配执行资源。
- 加载 Agent Runtime。
- 执行 Graph。
- 上报执行状态。
- 保存执行结果。

同一个 Agent 可以运行在不同 Worker 上，同一个 Worker 也可以执行不同类型的 Agent。

这种解耦可以避免上层业务架构依赖具体的 Agent Framework。

## 2.6 Session

Session 仍然存在，但不再是系统的核心领域对象。

Session 主要用于记录交互历史：

- 用户输入。
- Agent 回复。
- 交互时间。
- 输入输出附件。
- 关联的 Task 和 Topic。

Session 不应该成为任务生命周期、调度和长期上下文的唯一边界。

一个用户可以有多个 Session，但所有 Session 都属于同一个 Personal Agent。

---

# 3. High-Level Architecture

## 3.1 Architecture Overview

系统划分为六个主要层次：

1. Interaction Layer
2. Orchestration Layer
3. Task & Scheduling Layer
4. Execution Infrastructure Layer
5. Agent Runtime Layer
6. Persistence & Context Layer

```text
                   User
                    |
          Unified Personal Agent UI
                    |
             Interaction Layer
                    |
            Multimodal Gateway
                    |
          Personal Agent Orchestrator
                    |
        +-----------+-----------+
        |           |           |
    Topic Mgmt   Task Mgmt   Context Mgmt
        |           |           |
        +-----------+-----------+
                    |
             Task Scheduler
                    |
              Task Dispatcher
                    |
               Message Broker
                    |
              Worker Pools
                    |
        +-----------+-----------+
        |           |           |
     Worker A   Worker B    Worker N
        |           |           |
    Execution   Execution   Execution
     Adapter     Adapter     Adapter
        |           |           |
    Agent Runtime / LangGraph
        |           |           |
     Subgraphs   Subgraphs   Subgraphs
        |           |           |
        +-----------+-----------+
                    |
             External Tools
                    |
             Result Storage
                    |
           Event / Notification
                    |
                    User
```

## 3.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| Unified Entry | 提供统一的用户交互入口 |
| Multimodal Gateway | 处理文本、语音等输入 |
| Personal Agent Orchestrator | 意图识别、Topic 路由、任务规划和协调 |
| Topic Service | 管理长期主题及其关联上下文 |
| Task Service | 管理任务创建、状态、依赖关系和生命周期 |
| Scheduling Service | 管理延迟任务、周期任务和时间触发 |
| Task Dispatcher | 将可执行任务分配到合适的 Worker Pool |
| Message Broker | 任务分发、事件传递和异步解耦 |
| Agent Worker | 承载实际 Agent Execution |
| Agent Runtime | 运行 LangGraph 和具体 Agent 逻辑 |
| Context Service | 提供用户、Topic 和历史任务上下文 |
| Result Service | 保存执行结果及相关产物 |
| Notification Service | 将任务进度和结果推送给用户 |

## 3.3 Core Architectural Boundaries

需要明确几个关键职责边界：

| Boundary | Responsibility |
|---|---|
| Orchestrator vs Task Service | Orchestrator 负责智能决策，Task Service 负责持久化和生命周期管理 |
| Orchestrator vs Scheduler | Orchestrator 决定做什么，Scheduler 决定什么时候触发 |
| Task vs Execution | Task 是业务工作，Execution 是一次实际运行 |
| Agent vs Worker | Agent 是执行逻辑，Worker 是计算资源 |
| Task State vs Graph State | Task 生命周期和 LangGraph 内部状态分别管理 |
| Topic vs Session | Topic 是长期主题，Session 是交互记录 |
| Agent Runtime vs Platform | Runtime 负责具体执行，Platform 负责调度、可靠性和资源管理 |

---

# 4. Personal Agent Orchestrator

Orchestrator 是 Personal Agent 相比传统 Session-oriented Agent 最重要的新增模块。

它不直接承担所有具体任务，而是负责：

**What to do, Where to do it, and How to coordinate it.**

## 4.1 Intent Understanding

统一入口接收到用户输入后，首先进行意图理解。

需要识别：

- 用户想做什么？
- 是简单问答，还是需要执行的任务？
- 是否需要调用已有 Agent？
- 是否需要后台执行？
- 是否有明确的时间要求？
- 是否涉及多个 Topic？
- 是否需要拆分成多个子任务？
- 是否需要向用户询问补充信息？

例如：

| User Input | Intent |
|---|---|
| 今天美股怎么样？ | 即时问答 |
| 帮我研究 NVIDIA 最近的业务变化 | 研究任务 |
| 每天早上给我总结 AI 新闻 | 周期性任务 |
| 对比 NVIDIA 和 AMD 的竞争力 | 多步骤分析任务 |
| 继续上次关于 NVIDIA 的研究 | 关联已有 Topic |

## 4.2 Topic Resolution

识别用户请求应该归属哪个 Topic。

基本流程：

1. 检索用户已有 Topics。
2. 判断当前请求是否与已有 Topic 相关。
3. 如果匹配，关联已有 Topic。
4. 如果不匹配，创建新 Topic。
5. 如果涉及多个 Topic，建立多 Topic 关联。

Topic 匹配可以结合：

- Topic Metadata。
- Topic Description。
- 历史 Task 信息。
- 最近交互记录。
- 用户明确指定的 Topic。
- 语义或关键词检索。

Topic Resolution 不应该简单地由一次 LLM 分类决定。

需要支持：

- 多 Topic 匹配。
- 用户手动指定 Topic。
- 用户纠正 Topic 归属。
- Topic 合并和重新归类。
- 不确定时向用户确认。

## 4.3 Task Planning & Routing

Orchestrator 根据用户意图生成执行计划。

主要支持以下模式：

### Mode A: Single Task

一个请求对应一个 Task，由一个 Agent 完成。

### Mode B: Task Decomposition

一个复杂任务拆分为多个子任务。

```text
Parent Task
    |
    +---- Task A
    |
    +---- Task B
    |
    +---- Task C
             |
         Aggregation
```

### Mode C: Multi-Topic

一个请求关联多个 Topic，多个任务可以并行执行。

### Mode D: Fallback / Redirect

某个 Agent 无法完成任务时，Orchestrator 可以：

- 选择其他 Agent。
- 切换执行策略。
- 将任务重新路由到另一个 Topic。
- 拆解原任务并创建新的子任务。
- 请求用户补充信息。

需要明确区分：

1. Execution Retry：相同执行策略下重新尝试。
2. Task Replanning：原执行方案不再适用，重新规划任务。
3. Agent Fallback：当前 Agent 不适合执行，切换其他 Agent。

这三种操作具有不同的状态和审计要求。

## 4.4 Orchestration Workflow

建议将 Orchestration 拆分为明确的阶段：

```text
User Input
    |
Intent Understanding
    |
Context Retrieval
    |
Topic Resolution
    |
Task Planning
    |
Execution Strategy
    |
Task Creation
    |
Task Dispatch
    |
Monitor Execution
    |
Result Aggregation
    |
User Notification
```

对于简单问题，可以采用轻量同步路径，不必创建复杂的 Task Graph。

对于复杂任务，则创建持久化的 Orchestration Workflow。

Orchestrator 自身也需要持久化状态，包括：

- 原始用户请求。
- Intent Classification。
- Topic Resolution。
- Task Plan。
- Task Dependencies。
- Routing Decisions。
- Replanning History。

不能仅依赖一次 LLM 调用产生的临时上下文来管理整个任务。

## 4.5 Orchestrator vs Scheduler

两者解决不同问题，必须保持职责分离。

| Dimension | Orchestrator | Scheduler |
|---|---|---|
| Core Question | What should be done? | When should it run? |
| Input | 用户意图、上下文、任务结果 | 时间规则、任务状态 |
| Logic | LLM 推理、规划、路由 | 时间触发、任务调度 |
| Output | Task Plan | 可执行 Task |
| Characteristics | 智能性 | 可靠性、准确性 |

例如：

用户说：

"每天早上 8 点帮我研究美股市场，如果有重大事件就额外做一份分析。"

Orchestrator 负责：

- 理解用户意图。
- 创建 Schedule。
- 定义 Task Template。
- 确定执行策略。

Scheduler 负责每天触发 Task。

Task Service 负责生命周期。

Worker 负责执行。

---

# 5. Topic & Context Management

## 5.1 Topic Lifecycle

Topic 应该具备独立生命周期：

- CREATED
- ACTIVE
- ARCHIVED
- MERGED

Topic 可以由 Orchestrator 自动创建，也可以由用户手动创建。

Topic 可以被合并，但合并时需要保留历史 Task 的关联关系和来源信息。

## 5.2 Topic Context

Topic Context 是跨任务长期积累的上下文。

例如，一个 NVIDIA 研究 Topic 可以持续积累：

- 公司基本信息。
- 历史分析。
- 业务变化。
- 财务数据。
- 用户之前提出的问题。
- 已完成任务的结论。

Topic Context 不应简单等同于所有历史对话的拼接。

应该采用结构化 Metadata、摘要、引用和历史产物相结合的方式。

## 5.3 Context Hierarchy

建议采用分层 Context Model：

| Context Level | Description |
|---|---|
| User Context | 用户长期偏好、基本信息和行为习惯 |
| Topic Context | 某个长期主题积累的信息 |
| Task Context | 当前任务的目标、输入和相关历史 |
| Execution Context | 当前执行过程中的临时状态 |
| Session Context | 最近的交互记录 |

Context Service 根据当前 Task 和 Agent 的需要组装上下文。

不建议将用户所有历史记录直接塞入每次 LLM Context。

应该结合：

- Metadata Filtering。
- Topic-based Retrieval。
- Task History Retrieval。
- Keyword / Semantic Search。
- Context Summarization。
- Token Budget Management。

## 5.4 Concurrent Context Updates

一个 Topic 可能同时有多个 Task 在执行。

因此需要考虑：

- 多个 Task 同时读取 Topic Context。
- 多个 Task 同时产生新的研究结果。
- Context 更新冲突。
- 旧结果覆盖新结果。
- 不同 Execution 产生相互矛盾的结论。

建议初期采用 Append-oriented Context Model：

1. Execution 产生独立结果。
2. 结果以不可变的版本或记录形式保存。
3. Topic Context 通过独立的更新流程进行整理和合并。
4. 使用版本号或乐观锁控制并发更新。

不要让多个 Worker 直接覆盖同一个 Topic Context 文档。

---

# 6. Task Management & Lifecycle

Task Service 是整个系统的基础设施核心之一。

它负责管理所有任务的生命周期，而不负责具体的 Agent 推理。

## 6.1 Task Lifecycle

建议初步定义以下状态：

```text
CREATED
   |
   v
PLANNING
   |
   v
READY
   |
   v
QUEUED
   |
   v
RUNNING
   |
   +------> COMPLETED
   |
   +------> FAILED
   |
   +------> WAITING
   |
   +------> CANCELLED
   |
   +------> RETRYING
```

状态定义：

| Status | Description |
|---|---|
| CREATED | Task 已创建 |
| PLANNING | 正在进行任务规划 |
| READY | 已完成规划，等待调度 |
| QUEUED | 已进入执行队列 |
| RUNNING | 正在执行 |
| WAITING | 等待外部条件、用户输入或子任务 |
| RETRYING | 等待重新执行 |
| COMPLETED | 成功完成 |
| FAILED | 最终失败 |
| CANCELLED | 已取消 |

最终状态与中间状态应该明确区分。

Task 状态与 Execution 状态独立管理。

例如，一个 Execution 失败不代表整个 Task 必须 FAILED。Task 可以进入 RETRYING 并启动新的 Execution。

## 6.2 Task Data Model

### Task

- task_id
- user_id
- title
- description
- status
- priority
- task_type
- created_at
- updated_at
- scheduled_at
- parent_task_id
- deadline
- metadata

### Task Topic Relation

- task_id
- topic_id
- relation_type

支持一个 Task 关联多个 Topic。

### Task Dependency

- task_id
- depends_on_task_id
- dependency_type

用于表达任务依赖关系。

### Task Execution

- execution_id
- task_id
- agent_type
- worker_id
- execution_status
- attempt_number
- started_at
- completed_at
- error
- checkpoint_reference

### Task Event

- event_id
- task_id
- event_type
- event_payload
- created_at

通过事件记录任务状态变化和执行过程。

## 6.3 Execution Lifecycle

Execution 有独立状态机。

建议包括：

- PENDING
- DISPATCHED
- RUNNING
- WAITING
- SUCCEEDED
- FAILED
- TIMED_OUT
- CANCELLED
- LOST

Execution LOST 用于表示 Worker 意外退出或租约过期后，无法确认执行是否仍然存在的情况。

Task Service 根据 Execution 状态和任务策略决定是否重新执行。

## 6.4 Task Reliability & Consistency

需要考虑：

1. Worker 执行过程中宕机。
2. Message Broker 重复投递消息。
3. Task 状态更新成功，但消息没有成功发布。
4. Worker 执行成功，但结果保存失败。
5. Scheduler 重复触发同一个定时任务。
6. 用户取消任务时，Worker 仍然在执行。
7. 多个 Worker 同时尝试获取同一个 Task。

建议采用：

| Mechanism | Purpose |
|---|---|
| Transactional Outbox | 保证数据库状态变更和事件发布的一致性 |
| Idempotency Key | 防止重复创建或执行任务 |
| Distributed Lease | 防止多个 Worker 同时执行同一个 Execution |
| Heartbeat | 监控 Worker 和 Execution 是否存活 |
| Visibility Timeout | 处理消息消费后 Worker 意外退出 |
| Retry with Backoff | 处理可恢复的执行失败 |
| Dead Letter Queue | 隔离持续失败的任务 |
| Checkpoint | 支持长任务恢复 |
| Execution Timeout | 避免任务无限占用资源 |

整体目标：

**At-least-once Delivery + Idempotent Execution + Durable State Management。**

不追求系统层面严格的 Exactly-once Execution。

对于无法天然幂等的外部金融 API 操作，需要通过业务级操作 ID、请求去重和结果核对控制副作用。

## 6.5 Durable Execution

Durable Execution 是系统从简单 Agent 应用演进为生产级平台的重要基础。

需要区分三种状态：

| State | Owner | Purpose |
|---|---|---|
| Task Lifecycle State | Task Service | 管理业务任务生命周期 |
| Orchestration State | Orchestrator | 管理规划、路由和任务协调过程 |
| Graph Execution State | Agent Runtime / Checkpoint Store | 管理 LangGraph 内部执行状态 |

三者有联系，但不能合并为同一个状态机。

例如：

- Task Service 知道某个 Task 正在运行。
- Orchestrator 知道 Task A 和 Task B 已经完成，Task C 可以启动。
- LangGraph Checkpoint Store 知道 Task C 内部执行到哪个节点。

Worker 宕机后：

1. Worker Lease 过期。
2. Task Service 检测 Execution 异常。
3. 判断是否可以恢复。
4. 选择新的 Worker。
5. Agent Runtime 加载对应 Checkpoint。
6. 从可恢复的位置继续执行，或启动新的 Execution。

Checkpoint 的恢复必须考虑外部工具调用的副作用。不能假设重新运行某个 Graph 节点一定安全。

## 6.6 Task Cancellation

取消任务需要作为一等能力设计。

不能简单地修改数据库状态。

建议流程：

1. Task Service 接收取消请求。
2. 更新 Task 的取消状态或取消标记。
3. 向正在执行的 Worker 发送取消信号。
4. Agent Runtime 检查 Cancellation Token。
5. Worker 停止后续工具调用，并尽可能完成资源清理。
6. 更新 Execution 和 Task 的最终状态。

对于无法中断的外部调用，需要允许其完成后再进行结果处理或补偿。

## 6.7 Retry vs Replanning

必须区分：

**Retry**

原执行方案仍然有效，只是发生了临时故障。

例如：

- 网络超时。
- API 临时不可用。
- Worker 宕机。
- Rate Limit。

**Replanning**

原执行方案不再适用，需要重新规划。

例如：

- 当前 Agent 不具备完成任务的能力。
- 数据源不可用，需要切换数据源。
- 用户修改任务目标。
- 子任务结果表明原始假设不成立。

Retry 通常创建新的 Execution Attempt。

Replanning 可能修改 Task Graph、创建 Child Task 或调整 Agent Routing。

---

# 7. Scheduling Service

Scheduling Service 负责将时间维度引入任务体系。

它与 Task Service 分离，但通过 Task API 创建和触发任务。

## 7.1 Scheduling Capabilities

支持：

- Immediate Execution
- Delayed Execution
- One-time Scheduled Execution
- Recurring Execution
- Cron-based Execution
- Event-triggered Execution

例如：

| User Request | Schedule Type |
|---|---|
| 现在分析一下美股 | Immediate |
| 明天早上 8 点总结市场 | Delayed |
| 每天早上 8 点总结市场 | Recurring |
| 每周一总结上周 AI 新闻 | Cron |
| 当某只股票达到指定条件时分析 | Event-triggered |

## 7.2 Schedule vs Task

Schedule 和 Task 是两个不同的实体。

一个 Schedule 表示长期执行规则。

每次 Schedule Trigger 应该创建一个独立 Task。

```text
Schedule: Daily AI News

     |
     +---- Task #001 (Monday)
     |
     +---- Task #002 (Tuesday)
     |
     +---- Task #003 (Wednesday)
```

这样每次执行都有独立的生命周期、结果和执行记录。

## 7.3 Schedule Data Model

- schedule_id
- user_id
- task_template_id
- cron_expression
- timezone
- next_run_at
- last_run_at
- status
- execution_policy
- created_at
- updated_at

## 7.4 Scheduling Reliability

重点关注：

- 多实例 Scheduler 的竞争。
- 定时任务重复触发。
- 时区和夏令时。
- Scheduler 重启后的任务恢复。
- 触发时间和实际执行时间的偏差。
- 错过触发时间后的补偿策略。

建议使用持久化 Schedule Store，并通过唯一 Trigger ID 和事务机制保证同一次 Schedule Trigger 不会重复创建 Task。

## 7.5 Schedule Execution Policy

需要支持不同的执行策略：

- 每次触发都创建新 Task。
- 上一次执行未完成时跳过本次。
- 上一次执行未完成时等待。
- 允许多个周期任务并行执行。
- 只保留最新一次待执行任务。

这些策略应该由 Schedule 自身定义，而不是由 Worker 临时决定。

---

# 8. Agent Execution Platform

现有 LangGraph Agent 架构可以作为这一层的基础。

不建议为了 Personal Agent 重新设计整套 Agent Runtime。

应该将现有 Agent 执行能力抽象成可被 Worker 调度的平台。

## 8.1 Worker Architecture

```text
             Task Service
                  |
             Task Dispatcher
                  |
              Message Broker
                  |
       +----------+----------+
       |          |          |
    Worker A   Worker B   Worker C
       |          |          |
    Runtime    Runtime    Runtime
       |          |          |
    LangGraph  LangGraph  LangGraph
       |          |          |
    Subgraph   Subgraph   Subgraph
```

## 8.2 Worker Responsibilities

每个 Worker 负责：

1. 从执行队列获取任务。
2. 获取 Task 和 Execution 信息。
3. 获取必要的上下文。
4. 根据 Agent Type 装配对应 LangGraph。
5. 执行 Graph。
6. 保存 Checkpoint 和执行结果。
7. 发送 Heartbeat 和 Execution Events。
8. 上报成功、失败或等待状态。
9. 释放执行资源。

Worker 应尽可能无状态化。

这里的无状态并不意味着执行过程不需要状态，而是指 Worker 本身不应该成为任务状态的唯一持有者。

任务状态由持久化存储管理，Graph 状态由 Checkpoint Store 管理。

## 8.3 Worker Pool

Worker 应该支持按资源类型和任务类型进行水平扩展。

例如：

| Worker Pool | Workload |
|---|---|
| General Agent Pool | 普通问答和轻量任务 |
| Research Agent Pool | 长时间研究和复杂分析 |
| Financial Data Pool | 金融数据分析和计算 |
| Voice Processing Pool | ASR / TTS 等语音任务 |
| Heavy Compute Pool | 高资源消耗任务 |

不同 Worker Pool 可以配置不同的：

- CPU / Memory。
- GPU。
- 并发上限。
- Execution Timeout。
- Queue Priority。
- Retry Policy。
- Network Access Policy。

## 8.4 Worker Scaling

根据以下指标进行自动伸缩：

- Queue Depth。
- Queue Waiting Time。
- Active Executions。
- CPU / Memory Usage。
- GPU Utilization。
- Average Execution Duration。
- Worker Concurrency。

不建议所有 Agent 使用相同的 Worker 资源池。

不同任务的计算资源需求、执行时长和并发限制可能差异很大。

## 8.5 Worker Dispatcher

Dispatcher 负责将 Execution 分配给适合的 Worker Pool。

决策因素包括：

- Agent Type。
- Task Type。
- Required Capabilities。
- CPU / Memory / GPU Requirements。
- Priority。
- Queue Backlog。
- User Quota。
- Tenant Isolation。
- Execution Deadline。

Dispatcher 不负责 Agent 推理，也不应该承担 Task Lifecycle 的持久化职责。

---

# 9. LangGraph Integration

现有 LangGraph 执行框架继续负责具体 Agent 执行逻辑。

建议在现有 Runtime 外面增加统一的 Execution Adapter。

```text
          Worker
             |
      Execution Adapter
             |
       Agent Runtime
             |
          LangGraph
             |
        +----+----+
        |         |
      Model     Tools
        |         |
        +----+----+
             |
          Subgraphs
             |
          Results
```

## 9.1 Responsibilities

LangGraph 继续负责：

- Model Invocation。
- Tool Calling。
- Hook Execution。
- Subgraph Composition。
- Parallel Tool Execution。
- Agent Reasoning。
- Graph State Management。

## 9.2 Execution Adapter

Execution Adapter 负责：

1. 接收统一的 Execution Request。
2. 将平台级 Task 信息转换为 Graph Input。
3. 加载对应 Agent Graph。
4. 注入 Context、Tool Configuration 和 Execution Policy。
5. 管理 Cancellation Token。
6. 接收 Graph Execution Events。
7. 将 Graph State 映射为平台级 Execution Events。
8. 保存和管理 Checkpoint Reference。
9. 返回统一的 Execution Result。

这样 Personal Agent 不需要直接理解 LangGraph 的内部实现。

## 9.3 Agent Registry

建议引入 Agent Registry。

负责管理可用 Agent 的 Metadata：

- agent_id
- agent_type
- description
- supported_capabilities
- supported_task_types
- runtime_type
- version
- resource_requirements
- execution_policy

Orchestrator 根据 Registry 选择适合的 Agent。

Worker 根据 Registry 加载对应的 Runtime。

Agent Registry 不应该保存 Agent 的执行状态。

## 9.4 Runtime Independence

虽然初期复用 LangGraph，但平台级协议不应该与 LangGraph 深度耦合。

未来可能引入：

- LangGraph。
- 自研 Agent Runtime。
- 其他 Python Agent Framework。
- Java-based Agent。
- Specialized Execution Services。

因此，Task、Execution、Worker 和 Agent Runtime 之间应该通过统一的 Execution Protocol 通信。

---

# 10. Multimodal Input Architecture

从传统文本输入扩展到语音输入，需要增加独立的 Multimodal Gateway。

不建议将 ASR 逻辑直接塞进 Orchestrator。

## 10.1 Input Pipeline

```text
          User Input
               |
       Multimodal Gateway
               |
       Input Type Detection
               |
       +-------+-------+
       |               |
      Text            Audio
       |               |
       |              ASR
       |               |
       +-------+-------+
               |
       Normalized Input
               |
       Personal Agent
       Orchestrator
```

## 10.2 Voice Processing

语音输入主要包含：

1. Audio Upload / Streaming。
2. Audio Storage。
3. Audio Preprocessing。
4. ASR Transcription。
5. Text Normalization。
6. Optional Speaker Diarization。
7. Intent Understanding。

建议将 ASR 设计为独立服务，支持不同的 Model Provider。

## 10.3 Voice Processing Modes

| Mode | Description |
|---|---|
| Batch ASR | 用户上传完整音频后进行转录 |
| Streaming ASR | 用户说话过程中持续返回识别结果 |
| Real-time Voice Agent | 支持语音输入、Agent 执行和语音反馈的实时交互 |

初期建议先支持 Batch ASR 和基础 Streaming ASR。

实时语音对话可以作为后续独立能力。

## 10.4 Resource Isolation

ASR 和 Agent Execution 应该使用独立的资源池。

原因：

- ASR 可能需要 GPU。
- Agent Runtime 主要涉及模型 API 和工具调用。
- 不同任务的并发和资源使用模式不同。
- 独立资源池更容易实现弹性伸缩和容量管理。

## 10.5 Normalized Input Protocol

无论输入来自文本还是语音，进入 Orchestrator 前都应该转换为统一的输入协议。

建议至少包含：

- input_id
- user_id
- session_id
- input_type
- normalized_content
- attachment_references
- timestamp
- language
- metadata

原始音频和转录文本应该分别保存，并保留关联关系。

这样可以避免 Orchestrator 直接依赖某一种输入方式。

---

# 11. Result & Event Management

## 11.1 Result Management

Task Result 和 Execution Result 应该分开考虑。

Execution Result 表示一次执行的输出。

Task Result 表示整个业务任务的最终结果，可能需要汇总多个 Execution 的结果。

建议支持：

- Text Result。
- Structured Data。
- Reports。
- Files。
- Charts。
- External Resource References。

大文件和大型产物存放在 Object Storage，数据库只保存 Metadata 和引用。

## 11.2 Event Model

系统内部通过事件表达状态变化。

例如：

- TaskCreated
- TaskQueued
- ExecutionStarted
- ExecutionProgressUpdated
- ExecutionCompleted
- ExecutionFailed
- TaskWaiting
- TaskCompleted
- TaskCancelled
- ScheduleTriggered
- WorkerHeartbeatExpired

事件用于：

- 更新 Task 状态。
- 驱动 Orchestration。
- 触发依赖任务。
- 通知用户。
- 更新监控指标。
- 建立审计记录。

事件需要具备唯一 Event ID，并支持幂等消费。

## 11.3 Notification

任务执行不一定与用户当前在线状态绑定。

Notification Service 负责将重要状态变化反馈给用户。

例如：

- 任务开始。
- 任务需要用户补充信息。
- 任务执行失败。
- 任务完成。
- 定时任务产生新结果。

通知渠道可以逐步扩展，不应该与 Agent Worker 强耦合。

---

# 12. Persistence & Infrastructure

## 12.1 Infrastructure Components

| Infrastructure | Responsibility |
|---|---|
| Relational Database | Users、Topics、Tasks、Executions、Schedules |
| Message Broker | Task Dispatch、Event Delivery |
| Object Storage | Audio、文件、报告及大型执行产物 |
| Cache | 临时状态、热点数据 |
| Search Engine | Topic 和 Task 检索 |
| Checkpoint Store | LangGraph 持久化执行状态 |
| Observability Platform | Logs、Metrics、Tracing |

## 12.2 Data Ownership

建议明确每个服务的数据所有权：

| Service | Data Ownership |
|---|---|
| Topic Service | Topic Metadata |
| Task Service | Task 和 Execution Metadata |
| Scheduling Service | Schedule Metadata |
| Agent Runtime | Graph Checkpoints |
| Result Service | 执行结果和产物 |
| Context Service | 长期上下文及其索引 |

其他服务通过 API 或事件访问数据，避免直接跨服务修改数据库。

初期可以采用模块化单体或少量服务部署，但逻辑上的数据所有权应该提前明确。

不需要为了追求微服务而在第一阶段拆分过多独立部署单元。

---

# 13. Security & Governance

Personal Agent 将长期持有用户上下文，并可能自动执行任务，因此需要在架构初期考虑安全边界。

## 13.1 User Isolation

所有 Task、Topic、Execution 和 Result 都应该有明确的 User / Tenant 归属。

跨用户的数据访问必须经过权限验证。

## 13.2 Agent Permission

Agent 执行外部工具时，应具备明确的权限范围。

建议区分：

- Read-only Operations。
- Write Operations。
- External Side Effects。
- Sensitive Operations。

对于可能产生实际金融交易或其他不可逆副作用的操作，需要额外授权和确认机制。

## 13.3 Execution Isolation

Worker 应根据任务安全等级和资源要求进行隔离。

不同任务不应该默认共享任意文件系统、凭证和执行环境。

## 13.4 Audit

以下操作应该能够追踪：

- 用户请求。
- Orchestration Decisions。
- Topic Changes。
- Task Creation。
- Agent Routing。
- Tool Invocation。
- External API Operations。
- Task Cancellation。
- Schedule Changes。

---

# 14. Observability & Monitoring

系统涉及多个异步组件，需要具备端到端的可观测性。

建议围绕以下实体建立统一追踪关系：

```text
User Request
     |
  Request ID
     |
Orchestration ID
     |
   Task ID
     |
Execution ID
     |
  Worker ID
     |
  Graph Run ID
     |
Tool Invocation IDs
```

## 14.1 Orchestration Metrics

- Intent Classification Accuracy。
- Topic Resolution Accuracy。
- Planning Latency。
- Routing Success Rate。
- Replanning Rate。

## 14.2 Task Metrics

- Task Creation Rate。
- Task Completion Rate。
- Task Failure Rate。
- Average Queue Waiting Time。
- Task Execution Duration。
- Retry Rate。
- Cancellation Rate。

## 14.3 Worker Metrics

- Worker Utilization。
- Active Execution Count。
- Worker Crash Rate。
- Resource Consumption。
- Queue Backlog。

## 14.4 Voice Metrics

- ASR Latency。
- Transcription Accuracy。
- Audio Processing Failure Rate。

## 14.5 Business Metrics

- User Task Completion Rate。
- User Engagement。
- Scheduled Task Success Rate。
- Agent Result Satisfaction。

所有 Task、Execution 和 Graph Run 都应该能够通过 Trace ID 关联起来。

---

# 15. Suggested Implementation Phases

不建议一次性实现完整的 Personal Agent 平台。

可以分阶段演进。

## Phase 1 — Unified Entry & Basic Orchestration

目标：实现统一入口和基础任务路由。

- 建立 Personal Agent Entry。
- 实现基础 Intent Classification。
- 实现 Topic Resolution。
- 支持自动创建 Topic。
- 将用户请求转换为 Task。
- 复用现有 LangGraph Runtime。
- 建立基础 Task Service。
- 支持简单同步和异步执行。

## Phase 2 — Async Task Infrastructure

目标：实现可靠的异步任务执行。

- Task Lifecycle Management。
- Message Broker。
- Worker Dispatcher。
- Worker Pool。
- Execution Tracking。
- Retry / Timeout / Cancellation。
- Heartbeat / Lease。
- Checkpoint & Recovery。
- 基础 DLQ 处理。

## Phase 3 — Advanced Orchestration

目标：实现复杂任务组织能力。

- Task Decomposition。
- Parallel Task Execution。
- Multi-Topic Routing。
- Task Dependency Management。
- Result Aggregation。
- Agent Fallback。
- Dynamic Replanning。
- Orchestration State Persistence。

## Phase 4 — Scheduling

目标：支持长期、周期性和延迟任务。

- Schedule Service。
- Cron Scheduling。
- Delayed Execution。
- Recurring Tasks。
- Schedule Lifecycle。
- Misfire Handling。
- Schedule Execution Policy。

## Phase 5 — Multimodal Input

目标：支持语音交互。

- Audio Gateway。
- Audio Storage。
- ASR Service。
- Streaming ASR。
- Voice Input Normalization。
- 独立语音处理资源池。

## Phase 6 — Intelligent Resource Management

目标：实现完整的 Agent Execution Platform。

- 多类型 Worker Pool。
- Dynamic Worker Scaling。
- Priority Scheduling。
- Resource-aware Routing。
- Execution Cost Optimization。
- 多 Agent Runtime 管理。

---

# 16. Open Questions & Design Decisions

本节用于记录尚未确定的架构问题。

这些问题不影响 V0.1 作为整体设计起点，但需要在详细设计阶段逐步明确。

## 16.1 Domain Model

1. Topic 和 Task 是否应该允许多对多关系？
2. Topic 是否需要父子层级，还是保持扁平结构？
3. 是否需要独立的 Project 概念来组织多个相关 Topic？
4. 一个 Task 是否允许同时属于多个 Orchestration？
5. Session 与 Task 的关联关系应该如何定义？
6. Topic 的创建、合并和归档是否完全由 Orchestrator 决定，还是需要用户参与？

## 16.2 Orchestration

1. Orchestrator 应该是一个独立的 LangGraph，还是一个普通服务调用多个模型和策略模块？
2. Orchestration 是否需要完整的 Durable Workflow 能力？
3. 简单问题和复杂任务如何自动区分？
4. Topic Resolution 使用规则、关键词检索、Embedding，还是 LLM 综合判断？
5. 是否允许多个 Agent 同时尝试同一个任务？
6. Fallback 和 Replanning 的触发条件如何定义？
7. Orchestrator 是否需要支持人工审批和 Human-in-the-loop？
8. 如何避免 Orchestrator 自身无限规划、反复分解和循环路由？

## 16.3 Task Infrastructure

1. Task Service 是否同时管理 Execution，还是应该进一步拆分 Execution Service？
2. Task 状态由哪个组件作为唯一权威来源？
3. Task Graph 和 Execution Graph 是否应该采用不同的数据模型？
4. 如何处理长时间运行且需要等待外部事件的 Execution？
5. LangGraph Checkpoint 与 Task Lifecycle 如何协同？
6. Worker 宕机后如何判断可以恢复还是必须重新执行？
7. 如何保证外部 Tool 调用的幂等性？
8. Task Cancellation 如何在不同 Agent Runtime 中统一实现？
9. 是否需要支持 Task Priority 和用户级别的并发配额？

## 16.4 Worker & Resource Scheduling

1. Worker 是长期运行的 Message Consumer，还是由 Dispatcher 动态分配？
2. 是否采用多个独立 Worker Pool？
3. Agent Runtime 是否与 Worker 一一对应？
4. 如何处理 CPU-bound、GPU-bound、I/O-bound 任务？
5. Worker 如何根据资源需求和执行能力进行路由？
6. 是否需要 Kubernetes-based Autoscaling？
7. 如何限制单个用户占用过多执行资源？
8. 如何处理不同优先级任务之间的资源竞争？

## 16.5 Scheduling

1. Schedule 是否每次触发都创建一个新的 Task？
2. 如何定义周期任务重叠执行策略？
3. Scheduler 是否与 Task Service 共用数据库？
4. 是否需要支持 Event-driven Scheduling？
5. 如何处理错过的定时任务？
6. 如何处理时区和夏令时？
7. Schedule 修改时，已经创建的待执行 Task 是否需要同步修改？

## 16.6 Context & Memory

1. User Context 和 Topic Context 是否需要不同的存储和检索机制？
2. Topic Context 是结构化数据、文档，还是两者结合？
3. 是否需要独立的 Memory Consolidation Workflow？
4. 多个并发 Task 如何安全地更新 Topic Context？
5. 历史 Task Result 如何转化为长期上下文？
6. 是否需要支持用户主动修改和删除长期记忆？

## 16.7 Multimodal

1. ASR 是采用内部部署模型还是外部 API？
2. 是否需要支持 Streaming ASR？
3. 是否需要支持实时语音对话？
4. TTS 是否属于第一阶段范围？
5. Audio 是否需要长期保存？
6. 如何处理语音输入中的任务指令和普通对话？

## 16.8 Infrastructure & Technology Selection

1. Message Broker 选择 RabbitMQ、Kafka 还是其他方案？
2. 是否需要独立的 Event Bus？
3. Relational Database 是否足以承担初期 Task Management？
4. Checkpoint Store 是否使用现有 LangGraph 支持的存储？
5. Scheduling 是否采用成熟的 Workflow / Scheduling Engine？
6. 是否需要引入 Temporal 等 Durable Execution Platform？
7. 服务拆分采用模块化单体逐步演进，还是一开始就采用微服务？

---

# 17. Architecture Principles & Summary

整个 Personal Agent 平台建议遵循以下原则：

1. **User-oriented, not Session-oriented**：用户拥有一个长期存在的个人 Agent 入口，Session 只是交互记录的一种组织形式。
2. **Task as the First-class Entity**：Task 是调度、执行、生命周期管理和结果追踪的核心。
3. **Topic as the Long-term Context Boundary**：Topic 负责跨 Task 的长期主题组织和上下文积累。
4. **Orchestration and Execution Separation**：Orchestrator 决定做什么，Agent Runtime 负责具体怎么做。
5. **Orchestrator and Scheduler Separation**：Orchestrator 负责智能规划，Scheduler 负责时间触发。
6. **Task and Execution Separation**：业务任务和实际执行尝试拥有独立生命周期。
7. **Async by Default**：长时间运行的工作不应该依赖 HTTP 请求生命周期。
8. **Durable Execution**：任务状态、执行进度和关键事件必须能够持久化和恢复。
9. **Separate State Machines**：Task Lifecycle State、Orchestration State 和 Graph Execution State 必须明确分离。
10. **Stateless and Scalable Workers**：Worker 尽可能无状态化，执行状态由持久化存储管理。
11. **Agent Runtime Independence**：平台不应该与 LangGraph 深度耦合。
12. **Resource-aware Scheduling**：根据任务类型和资源需求分配不同 Worker。
13. **Multimodal-ready**：入口层支持文本、语音及未来更多输入形式。
14. **Reliable Event-driven Architecture**：通过持久化事件、幂等消费和状态协调支持可靠的异步执行。

最终希望形成一个统一的 Personal Agent Platform：

**One User → One Personal Agent → Multiple Topics → Multiple Tasks → Multiple Executions → Scalable Agent Workers.**

这套平台不仅服务于当前金融数据分析 Agent，也应该能够作为未来不同领域 Agent 的统一基础设施。