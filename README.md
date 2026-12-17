当然可以。这个任务根本不需要 Python 或数据分析能力，直接提供 Markdown 内容即可。

下面这份文档重点放在**设计原则、架构分层、核心组件、职责边界和组件协作关系**，不急于规定数据库表结构或具体技术实现，方便你交给 Coding Agent 结合现有代码库落地。

# Personal Agent — Routing System Architecture

## 1. 设计目标

Personal Agent 提供统一的用户交互入口，用户通过自然语言表达需求，系统需要判断用户意图，并将请求路由到合适的 Topic、Task、Agent 或 Workflow。

但 Router 不应该只是一个简单的 LLM Intent Classifier。

真实使用场景中：

- 用户表达可能不完整或存在歧义。
- 用户可能纠正系统对其意图的理解。
- 用户可能逐步补充任务信息和约束。
- 用户可能在多个 Task 之间切换。
- 用户可能在执行过程中改变目标。
- Agent 执行过程中可能发现新的需求，需要重新路由。
- 系统需要逐渐理解用户长期偏好，但不能把临时要求误认为永久偏好。

因此，Router 应该被设计为一个：

**Stateful、Feedback-driven、Incremental Decision System。**

核心目标不是保证第一次判断永远正确，而是确保系统能够通过持续交互和反馈，逐步收敛到正确的执行路径。

---

## 2. 核心设计原则

### 2.1 Routing is a Continuous Decision Process

路由不是一次性的动作，而是一个持续的决策过程。

传统设计：

```text
User Input
    |
    v
LLM Classification
    |
    v
Select Agent
    |
    v
Execute
```

推荐设计：

```text
User Input
    |
    v
Understand Intent
    |
    v
Resolve Context
    |
    v
Make Routing Decision
    |
    v
Clarify / Confirm / Execute
    |
    v
Observe Feedback
    |
    v
Update Decision
    |
    +------> Re-evaluate
```

每次用户输入、用户纠错、信息补充、执行反馈，都可能触发新一轮决策。

### 2.2 LLM Is a Decision Assistant, Not the Decision Authority

LLM 擅长理解自然语言、推断意图、识别上下文和生成候选方案。

但不应该让 LLM 独自决定所有事情。

应当采用混合决策机制：

| 决策类型 | 主要实现方式 |
|---|---|
| 自然语言意图理解 | LLM |
| 上下文关联 | LLM + Context Resolver |
| 明确命令匹配 | Rule Engine |
| Agent 能力匹配 | Capability Registry + Ranking |
| 权限检查 | Policy Engine |
| 高风险操作确认 | Deterministic Rules |
| 决策状态管理 | State Machine |
| 用户反馈处理 | Feedback Processor |

LLM 输出的是决策建议，最终执行必须经过系统规则和策略校验。

### 2.3 Decision Must Be Stateful

所有重要路由决策都应该具有明确的状态。

不能只依赖 LLM 对话历史记住之前做过什么决定。

系统应该能够回答：

- 用户最初想做什么？
- 系统最初如何理解？
- 用户后来纠正了什么？
- 当前任务有哪些约束？
- 当前由哪个 Agent 负责？
- 为什么发生了重新路由？
- 当前决策处于什么状态？

每次决策更新都应产生新的 Revision，而不是覆盖旧记录。

### 2.4 User Correction Is a First-Class Event

用户纠错不是普通的新消息，而是系统的重要输入事件。

例如：

```text
User:
帮我收集 AI 新闻。

Router:
准备收集一般 AI 新闻。

User:
不对，我主要关注 Agent Runtime 的工程实践。
```

Router 应该：

1. 识别用户是在纠正当前任务。
2. 找到对应 Task。
3. 修改原有意图和约束。
4. 保留没有被修改的其他约束。
5. 重新评估路由。
6. 必要时停止原有执行并启动新的执行路径。

不能简单地把第二句话当成一个全新的任务。

### 2.5 Incremental Information Enrichment

用户不需要一次性提供所有任务信息。

例如：

```text
User:
每天帮我收集 AI 新闻。

Router:
创建一个初始 Task。
已知：frequency = daily
缺失：execution_time

User:
每天早上八点。

Router:
更新原 Task。
已知：frequency = daily
已知：execution_time = 08:00
```

Router 应支持部分信息状态。

只询问影响下一步执行的必要信息，不要为了追求参数完整而频繁打断用户。

### 2.6 Separate Temporary Context and Long-term Preferences

系统需要区分：

| 类型 | 生命周期 | 示例 |
|---|---|---|
| Message Context | 单条消息 | 用户刚刚纠正一个日期 |
| Task Context | 当前任务 | 这个研究只关注开源项目 |
| Conversation Context | 当前会话 | 本次讨论使用中文 |
| User Preference | 长期 | 技术报告优先关注工程实践 |

一次纠错不应该自动变成永久用户偏好。

长期偏好需要独立管理，支持确认、修改和撤销。

### 2.7 Context Must Be Selective

不要把整个历史对话全部塞给 Router。

应该根据当前请求动态加载：

- 当前消息。
- 最近相关对话。
- 活动 Task 摘要。
- 与当前任务有关的历史信息。
- 相关用户偏好。

尤其需要支持用户在长对话中突然提出一个完全独立的简单问题。

这种情况下，不应该强行继承之前冗长的上下文。

### 2.8 Execution Can Trigger Re-routing

Routing 不应该只发生在用户输入之后。

执行过程中，Agent 可能发现：

- 当前 Agent 不具备所需能力。
- 需要另一个领域的 Agent。
- 需要创建子任务。
- 外部服务不可用。
- 原始意图理解有误。

系统应该允许执行侧提交 Re-routing Proposal，由 Router 重新评估。

---

## 3. 核心组件设计

建议将 Routing System 拆分为以下组件。

### 3.1 Input Gateway

统一接收用户输入和系统内部事件。

职责：

- 接收文本、多模态输入。
- 识别 User、Tenant、Conversation。
- 注入可信身份和权限上下文。
- 生成 Message ID、Correlation ID。
- 进行基础校验和限流。
- 将输入交给 Router。

不负责意图理解和 Agent 选择。

### 3.2 Intent Understanding Engine

负责理解用户当前表达的真实意图。

主要职责：

- Intent Classification。
- Topic Identification。
- Multi-intent Detection。
- Entity Extraction。
- Constraint Extraction。
- Ambiguity Detection。
- Missing Information Detection。

输出结构化的 Intent Representation。

例如：

```json
{
  "primary_intent": "technical_research",
  "topics": ["AI Agent", "Agent Runtime"],
  "constraints": {
    "focus": "engineering_practice",
    "time_range": "last_30_days"
  },
  "missing_information": [],
  "ambiguities": []
}
```

这个组件只负责理解用户想做什么，不负责决定由哪个 Agent 执行。

### 3.3 Context Resolver

负责判断当前消息与现有上下文的关系。

这是 Personal Agent 非常重要的组件。

需要识别：

| Relation | 含义 |
|---|---|
| NEW_TASK | 创建新任务 |
| CONTINUE_TASK | 延续当前任务 |
| ADD_CONSTRAINT | 补充任务约束 |
| CORRECT_INTENT | 纠正之前的意图 |
| MODIFY_TASK | 修改已有任务 |
| CANCEL_TASK | 取消任务 |
| REFERENCE_TASK | 引用历史任务 |
| MULTI_TASK | 包含多个任务 |
| UNRELATED | 与当前任务无关 |
| AMBIGUOUS | 无法确定关联关系 |

例如：

```text
User:
帮我研究一下 OpenAI 的 Agent 技术。

User:
重点看看它的 Runtime。

User:
另外，Redis 的单线程模型是怎么回事？
```

Context Resolver 应当理解：

- 第一条：NEW_TASK。
- 第二条：ADD_CONSTRAINT。
- 第三条：UNRELATED / NEW_TASK。

它不能假设所有新消息都属于当前 Task。

### 3.4 Routing Decision Engine

核心路由决策组件。

它综合以下信息：

- Intent Representation。
- Context Resolution。
- Available Capabilities。
- User Preferences。
- System Policies。
- Task Constraints。
- Agent Health。
- Execution Cost。

最终决定下一步动作。

支持的动作：

| Action | 含义 |
|---|---|
| ROUTE | 路由到目标 Agent / Workflow |
| CLARIFY | 向用户询问缺失信息 |
| CONFIRM | 请求用户确认 |
| WAIT | 等待外部事件或用户输入 |
| REJECT | 拒绝执行 |
| HANDOFF | 转交人工处理 |
| NO_OP | 无需执行任务 |

决策应采用混合策略：

1. Rule-based Decision。
2. LLM-based Semantic Decision。
3. Capability-based Matching。
4. Policy-based Validation。

### 3.5 Capability Registry

维护整个 Personal Agent 系统可用的能力注册中心。

不要简单地把 Agent 名称写死在 Router Prompt 中。

每个 Agent / Workflow 应声明：

- Capability ID。
- 描述。
- 支持的 Intent。
- 输入和输出 Schema。
- 所需权限。
- 依赖的 Tools。
- 是否支持异步执行。
- 是否支持取消和恢复。
- 成本和延迟等级。
- 当前健康状态。
- 版本信息。

Router 根据任务要求选择合适的 Capability。

需要注意：

**Topic 不等于 Agent，Intent 也不等于 Agent。**

同一个 Topic 可能由多个 Agent 处理；同一个 Agent 也可能服务多个 Topic。

应该以 Capability 作为主要路由依据。

### 3.6 Decision State Manager

这是整个系统最重要的基础组件之一。

负责管理路由决策的完整生命周期。

主要职责：

- 创建 Decision。
- 更新 Decision。
- 管理 Decision Revision。
- 管理 Decision State。
- 记录用户纠错。
- 记录决策变化。
- 处理并发更新。
- 保证状态转换合法。
- 提供历史查询和审计。

建议至少区分两类状态：

**Decision State**

```text
RECEIVED
UNDERSTANDING
EVALUATING
NEEDS_CLARIFICATION
WAITING_USER
NEEDS_CONFIRMATION
WAITING_APPROVAL
READY
DISPATCHED
REJECTED
NO_ACTION
```

**Task Execution State**

```text
CREATED
QUEUED
RUNNING
SUCCEEDED
FAILED
BLOCKED
CANCELLED
```

Decision 管理路由决策生命周期，Task 管理实际工作生命周期。

二者不能混为一谈。

### 3.7 Feedback Processor

负责处理来自用户和执行系统的反馈。

反馈来源包括：

1. 用户显式纠错。
2. 用户补充信息。
3. 用户确认或拒绝。
4. Agent 执行结果。
5. Tool 执行失败。
6. 外部系统状态变化。
7. 用户对最终结果的评价。

Feedback Processor 将反馈转化为结构化事件，交给 Decision State Manager 和 Routing Decision Engine。

它不应该直接修改长期用户偏好。

### 3.8 Execution Orchestrator

负责真正执行路由结果。

主要职责：

- 根据 Decision 启动 Agent。
- 创建和调度 Workflow。
- 管理子任务。
- 传递必要上下文。
- 管理执行状态。
- 接收执行事件。
- 处理超时、重试和取消。
- 在必要时提交 Re-routing Proposal。

Router 决定怎么走，Orchestrator 负责让它真正运行起来。

### 3.9 Policy Engine

企业级系统必须有独立的策略控制层。

主要负责：

- Tenant Isolation。
- User Authorization。
- Agent Permission。
- Tool Permission。
- Data Access Policy。
- Risk Classification。
- Confirmation Requirements。
- Rate Limits。
- Cost Budgets。

LLM 不拥有权限授予能力。

所有重要操作必须由服务端 Policy Engine 验证。

### 3.10 User Preference Manager

负责管理长期用户偏好。

例如：

- 用户偏好的输出语言。
- 用户长期关注的 Topic。
- 用户对研究深度的偏好。
- 用户偏好的信息来源。
- 用户习惯的任务执行方式。

数据来源：

- 用户明确设置。
- 用户明确要求长期记住的偏好。
- 经产品策略确认的长期行为模式。

必须支持偏好的来源追踪、修改、撤销和作用范围管理。

---

## 4. 核心组件协作关系

```text
                  User Input
                       |
                       v
                  Input Gateway
                       |
                       v
              Intent Understanding
                       |
                       v
                 Context Resolver
                       |
                       v
              Routing Decision Engine
                       |
             +---------+---------+
             |         |         |
             v         v         v
       Capability   Policy    Preference
        Registry    Engine     Manager
             |         |         |
             +---------+---------+
                       |
                       v
               Decision State
                  Manager
                       |
           +-----------+-----------+
           |           |           |
           v           v           v
        CLARIFY      CONFIRM      ROUTE
           |           |           |
           v           v           v
        Feedback    Feedback   Execution
        Processor   Processor  Orchestrator
                                  |
                                  v
                              Agent /
                             Workflow
                                  |
                                  v
                           Execution Events
                                  |
                                  v
                           Feedback Processor
                                  |
                                  v
                         Decision State Manager
                                  |
                                  +----> Re-routing
```

---

## 5. 关键交互场景

### 场景一：普通新任务

```text
User Input
    |
    v
Intent Understanding
    |
    v
Context Resolver -> NEW_TASK
    |
    v
Routing Decision
    |
    v
Capability Selection
    |
    v
Policy Validation
    |
    v
Decision = ROUTE
    |
    v
Execution
```

### 场景二：用户纠正意图

```text
User Input
    |
    v
Context Resolver
    |
    v
CORRECT_INTENT
    |
    v
Locate Existing Task
    |
    v
Feedback Processor
    |
    v
Update Decision Revision
    |
    v
Re-evaluate Routing
    |
    v
New Execution Path
```

### 场景三：用户补充信息

```text
Initial Request
    |
    v
Create Partial Task
    |
    v
Missing Information
    |
    v
CLARIFY
    |
    v
User Response
    |
    v
Update Existing Task
    |
    v
Re-evaluate Decision
    |
    v
ROUTE
```

### 场景四：执行过程中重新路由

```text
Agent A
   |
   v
Execution Event
   |
   v
Routing Proposal
   |
   v
Routing Decision Engine
   |
   v
Policy Validation
   |
   v
Decision Revision
   |
   v
Agent B
```

---

## 6. 企业级非功能要求

| 维度 | 设计要求 |
|---|---|
| Scalability | 支持大量用户、会话和并发 Task |
| Reliability | 决策和任务状态持久化，支持恢复 |
| Consistency | 决策版本控制、并发更新保护 |
| Idempotency | 重复消息和事件不能导致重复副作用 |
| Security | 租户隔离、最小权限、工具调用授权 |
| Observability | 每次路由可追踪、可解释、可审计 |
| Extensibility | Agent 和 Capability 可动态注册 |
| Resilience | LLM、数据库、队列和 Agent 故障时安全降级 |
| Cost Control | 模型调用预算、Agent 执行预算和租户配额 |
| Maintainability | 组件职责明确，策略和模型可独立演进 |
| Testability | 支持离线评估、集成测试和端到端测试 |

### 特别需要关注的工程问题

- LLM 输出必须经过 Schema Validation。
- Router 不得信任 Agent 自行声明的权限。
- 外部网页、文件和工具返回内容不能覆盖系统指令。
- 使用 Revision / Optimistic Lock 避免并发覆盖。
- 使用 Outbox 等机制保证状态提交和事件发布的一致性。
- 对 Agent 间循环调用设置上限。
- 对高风险操作要求明确授权。
- 数据库或 Policy Engine 不可用时，敏感操作必须 Fail Closed。
- 所有路由决策必须能够回放和追踪。

---

## 7. 推荐实施顺序

不要一次性实现所有能力，建议分阶段交付。

| 阶段 | 核心能力 | 目标 |
|---|---|---|
| Phase 1 | Intent + Context + Basic Routing | 实现可靠的基础路由 |
| Phase 2 | Decision State + Revision | 让决策具有状态和生命周期 |
| Phase 3 | Correction + Clarification | 支持用户纠错和信息补充 |
| Phase 4 | Capability Registry + Policy | 实现可扩展的企业级治理 |
| Phase 5 | Execution Feedback + Re-routing | 支持执行期动态调整 |
| Phase 6 | Preference Learning + Optimization | 实现长期个性化和持续优化 |

---

## 8. 最终架构原则

整个 Routing System 最重要的不是某一个 LLM，也不是某一个复杂 Prompt，而是以下几个基础能力：

1. **Intent Understanding**：正确理解用户想做什么。
2. **Context Resolution**：正确判断用户当前消息与哪些任务有关。
3. **Routing Decision**：根据能力、策略和上下文决定下一步动作。
4. **Decision State Management**：让决策具有持久化、版本化的生命周期。
5. **Feedback Loop**：让用户纠错和执行反馈能够改变决策。
6. **Capability & Policy Governance**：保证系统可扩展、安全、可控。

最终形成一个持续演进的闭环：

```text
Understand
    |
    v
Resolve Context
    |
    v
Decide
    |
    v
Clarify / Confirm / Execute
    |
    v
Observe
    |
    v
Receive Feedback
    |
    v
Update Decision
    |
    +------> Re-evaluate
```

**核心结论：Router 不应该是一个负责猜测用户意图的 LLM，而应该是一个管理用户意图、任务上下文、执行能力和决策生命周期的企业级决策系统。**
