# MIRA vs Orca：Agent 架构与 Runtime 深度对比

**研究日期：2026 年 12 月 31 日**

## 一、先给结论

MIRA 和 Orca 都涉及 Agent 的组织、执行和管理，但它们解决问题的出发点不同。

- **MIRA：以长期任务和项目为中心，解决复杂 Agent 工作如何持续推进、积累结果和交付的问题。**
- **Orca：以 Agent 执行和多 Agent 协作为中心，解决如何分配工作、管理 Worker、协调执行和跟踪完成状态的问题。**

一个重要区别：

MIRA 更关注一项复杂工作从开始到结束的生命周期；Orca 更关注多个 Agent 如何围绕工作目标协同执行。

先澄清一个命名问题：目前至少有两个容易混淆的 Orca 项目：
1. [Orca.dev](https://orca.dev/)：Agent CLI / 多 Agent 编排工具。
2. [Orca Agent Engine](https://www.runorca.ai/)：生产级托管 Agent Runtime，提供 Registry、Harness、Sandbox、Gateway 等基础设施。

考虑到你最初说的是 Orca 这个 Agent Orchestrator，下面主要拿 **MIRA-Intelligence 与 Orca.dev** 比较，并单独解释 Orca Agent Engine，避免把三个产品混在一起。

## 二、产品定位

| 维度 | MIRA-Intelligence | Orca.dev |
|---|---|---|
| 核心定位 | 长期任务型 Agent Framework | 多 Agent Orchestration |
| 核心目标 | 完成复杂、长期的研究和工程工作 | 协调多个 Agent 完成工作 |
| 组织中心 | Project | Run / Task |
| 执行单元 | ModuleRun | Dispatch |
| 执行角色 | Supervisor / Student / Critic | Coordinator / Worker |
| 执行方式 | 模块化工作流 | Worker 并行或分阶段执行 |
| 结果管理 | Artifacts / Experiments / Candidates | Task 状态 / Messages / 文件 |
| 主要关注 | 工作连续性、实验、成果追溯 | 任务分配、执行协调、完成确认 |

官方资料：
- [MIRA GitHub](https://github.com/MIRA-Intelligence)
- [MIRA Concepts](https://mira-intelligence.github.io/en/docs/concepts)
- [Orca Orchestration](https://orca.dev/docs/cli/orchestration)

这里有一个非常重要的观察：

**MIRA 的核心抽象是 Project，而 Orca 的核心抽象是 Run。**

两者虽然都能拆解任务，但对任务的理解不同。

## 三、核心架构对比

### 3.1 MIRA：Project-centric Architecture

MIRA 的组织方式是：

```text
Workspace
   |
   +-- Project A
   |     |
   |     +-- Research ModuleRun
   |     |       |
   |     |       +-- Attempt 1
   |     |       +-- Attempt 2
   |     |       +-- Artifacts
   |     |
   |     +-- Experiment ModuleRun
   |     |       |
   |     |       +-- Experiment 1
   |     |       +-- Experiment 2
   |     |       +-- Candidates
   |     |
   |     +-- Delivery ModuleRun
   |             |
   |             +-- Final Report
   |
   +-- Project B
```

它的关键特点：

**第一，Project 是长期工作空间。**

一个 Project 不等于一次对话，也不等于一次 Agent Run。它可以经历多次独立的模块执行。

**第二，ModuleRun 是执行边界。**

每次调研、实验、交付都可以独立启动，有自己的输入、输出、状态、对话和 Checkpoint。

**第三，模块之间通过明确的产物传递信息。**

例如实验模块完成后，交付模块可以选择某个 Candidate 作为输入，而不是直接继承前一个 Agent 的完整聊天历史。

这实际上是一种显式的上下文传递机制。

**第四，支持分支。**

如果你发现原来的实验方向不对，可以选择另一个 Candidate，重新启动下游工作，同时保留之前的执行结果。

这些都是 MIRA 官方文档明确描述的机制。[MIRA](https://mira-intelligence.github.io/en/docs/concepts?utm_source=chatgpt.com)

### 3.2 Orca：Run-centric Orchestration

Orca 的组织方式：

```text
Run
 |
 +-- Coordinator
 |       |
 |       +-- Inbox
 |       +-- Decision Gates
 |
 +-- Task A
 |       |
 |       +-- Dispatch 1
 |       |       |
 |       |       +-- Worker: Codex
 |       |
 |       +-- Dispatch 2 (Retry)
 |               |
 |               +-- Worker: Claude
 |
 +-- Task B
 |       |
 |       +-- Dispatch 1
 |               |
 |               +-- Worker: Codex
 |
 +-- Task C
         |
         +-- Dependencies
```

Orca 的几个核心概念：

| 概念 | 实际职责 |
|---|---|
| Run | 持久化的协调空间，包含 Coordinator Inbox |
| Task | 一个具体工作项，有依赖和状态 |
| Dispatch | 把 Task 分配给 Worker 的一次执行 |
| Worker | 实际执行工作的 Agent |
| Message | Worker 和 Coordinator 之间的通信 |
| Decision Gate | 需要协调者或人工决策的问题 |

这里有一个非常重要的细节：

**Orca 的 Dispatch 和 MIRA 的 Attempt 并不完全等价。**

Orca 的 Dispatch 是一次 Task 在某个 Terminal 上的派发执行，拥有独立的生命周期和完成确认机制。

MIRA 的 Attempt 则是 ModuleRun 内的一次执行尝试，包含恢复、回答表单和重试等情况。

另外，Orca 的 Run 本身不负责调度或放置 Worker；具体派发由独立的 orchestration 命令完成。[Orca](https://orca.dev/docs/cli/orchestration?utm_source=chatgpt.com)

### 3.3 两者的执行流程对比

假设任务是：

> 开发一个完整的 RAG 系统，并完成性能测试。

MIRA：

```text
Project: Build RAG System
       |
       v
Planning
       |
       v
Research
       |
       v
Experiment
       |
       v
Select Candidate
       |
       v
Delivery
       |
       v
Final Report
```

Orca：

```text
Run: Build RAG System
       |
       v
Coordinator
       |
       +----------+----------+
       |          |          |
       v          v          v
    Task A     Task B     Task C
   Research   Backend    Frontend
       |          |          |
       v          v          v
    Codex      Claude      Codex
       |          |          |
       +----------+----------+
                  |
                  v
           Coordinator Review
                  |
                  v
             Integration
```

可以看到：

MIRA 更像是组织一条具有明确阶段和成果传递关系的工作流水线。

Orca 更像是一个多 Agent 项目经理，负责把工作分配给不同 Worker，并跟踪它们的执行情况。

---

## 四、关键工程能力对比

| 工程能力 | MIRA | Orca.dev |
|---|---|---|
| 任务拆解 | 有规划和模块化执行 | Coordinator 创建 Task |
| 并行执行 | 支持团队角色协作 | 支持多个 Worker |
| Worker 调度 | Supervisor 驱动角色协作 | 显式 Worker Dispatch |
| 执行恢复 | Attempt / Checkpoint | Dispatch Retry |
| 人工介入 | 执行前确认、实验审核 | Decision Gate、权限审批 |
| 状态管理 | Project / ModuleRun 状态 | Run / Task / Dispatch 状态 |
| 执行通信 | 共享 Team Conversation 等机制 | Inbox / Message |
| 结果管理 | Artifact / Candidate | Worker 输出、文件、状态 |
| 任务依赖 | 模块衔接和分支 | Task Dependencies / DAG |
| 跨机器执行 | Remote Gateway 等部署方式 | Federated Workers / SSH |
| 模型选择 | 多 Provider、角色模型 | 多种外部 Agent CLI |
| 执行环境隔离 | 输入路径授权，不等于 OS Sandbox | Worktree 隔离 |

需要特别指出两个区别：

1. MIRA 的 Team Mode 不应简单理解成多个完全独立的 Agent Session，它采用共享 Conversation Context 的协作设计。
2. Orca.dev 的 Worker 可以使用 Codex、Claude、Cursor 等不同 Agent，而不是要求所有 Worker 都使用同一种 Agent Runtime。[MIRA](https://mira-intelligence.github.io/en/?utm_source=chatgpt.com)

## 五、Orca Agent Engine：不要与 Orca.dev 混淆

如果你研究的是企业级 Agent Runtime，那么还有一个更值得关注的产品：**Orca Agent Engine**。

它和前面 Orca.dev 的定位完全不同。

Orca Agent Engine 的架构：

```text
             Client SDK / CLI / UI
                      |
                      v
                  Registry
                      |
             Harness Server
                      |
              Agent Execution
                      |
                 Sandbox
                      |
             AI Gateway
               /       \
              v         v
          LLM API    MCP Tools
                      |
                      v
                 Event Store
```

它有五个核心组件：

| 组件 | 职责 |
|---|---|
| Registry | 管理 Agent 定义、版本、Session 等资源 |
| Harness | 驱动 Agent Loop |
| Sandbox | 隔离执行代码和工具调用 |
| AI Gateway | 管理模型和 MCP 请求的认证、凭证与审计 |
| Event Store | 保存执行事件，支持观察和回放 |

尤其值得注意的是：

**Harness 和 Sandbox 是两个不同的东西。**

Harness 负责决定 Agent 下一步做什么，Sandbox 负责实际执行工具操作。

Orca 还支持不同 Harness，例如 Claude Agent SDK、Claude Code、Codex SDK 和 Pi SDK。

它的目标是让企业可以使用自己喜欢的 Agent Loop，同时把安全隔离、凭证管理、审计等能力交给统一 Runtime。

这是典型的基础设施层设计。[Orca Docs](https://docs.runorca.ai/agent-engine/get-started?utm_source=chatgpt.com)

---

## 六、从架构设计思想看，谁更值得学习？

我会这样评价：

| 研究方向 | 更值得研究 | 原因 |
|---|---|---|
| 长期任务管理 | MIRA | Project / ModuleRun / Attempt |
| 多 Agent 协作 | Orca.dev | Coordinator / Worker / Dispatch |
| 任务依赖管理 | Orca.dev | Task DAG |
| 上下文传递 | MIRA | 显式 Artifact / Candidate |
| 执行恢复 | 两者 | 不同层次的执行生命周期 |
| 人工审批 | 两者 | 不同的介入位置 |
| Agent Runtime | Orca Agent Engine | Harness / Sandbox |
| 安全治理 | Orca Agent Engine | Gateway / Vault / Audit |
| 多模型、多 Agent CLI | Orca.dev | Worker 可使用不同 Agent |

### 我认为最有价值的三个设计

**1. MIRA：上下文与成果解耦**

这是非常好的设计理念。

不要认为一个 Agent 的全部历史对话就是它的上下文。

真正需要传递给下一个任务的，应该是明确选择的：
- 任务输入
- 前序结论
- 重要文件
- 执行结果
- 相关证据

而不是无差别继承全部 Conversation History。

**2. Orca.dev：任务与派发解耦**

Task 是工作本身，Dispatch 是工作被某个 Worker 执行的过程。

一个 Task 可以重新派发给另一个 Worker，而不必重新定义工作本身。

这对失败恢复、Worker 替换、执行追踪很有价值。

**3. Orca Agent Engine：Agent Loop 与执行环境解耦**

不要把 Agent Loop、工具执行、凭证管理和审计全部塞在一个进程里。

Harness 负责控制，Sandbox 负责执行，Gateway 负责受控访问外部资源。

这是企业级 Runtime 很重要的设计原则。

---

## 七、对你的 Personal Agent 架构有什么启发？

结合你之前设计的 Task Service、Orchestrator、Router、Scheduler，我建议考虑下面这种组合架构。

注意：这是我的设计建议，不是 MIRA 或 Orca 的原样架构。

```text
                 User
                  |
                  v
              Main Entry
                  |
                  v
                Router
                  |
                  v
              Orchestrator
                  |
          +-------+-------+
          |               |
          v               v
       Task A           Task B
          |               |
          v               v
      Execution        Execution
          |               |
      +---+---+       +---+---+
      |       |       |       |
      v       v       v       v
    Agent   Agent   Agent   Agent
      |       |       |       |
      +-------+-------+-------+
                  |
                  v
             Artifact Store
                  |
                  v
             Context Store
                  |
                  v
              Delivery
```

我建议采用以下抽象：

| 你的系统 | 借鉴对象 | 建议 |
|---|---|---|
| Topic | MIRA Project | 长期主题上下文 |
| Task | Orca Task | 用户希望完成的工作 |
| Run | MIRA ModuleRun / Orca Run | 一次任务执行或协调生命周期，需明确区分两种语义 |
| Attempt | MIRA Attempt | 一次执行尝试 |
| Dispatch | Orca Dispatch | 将工作交给某个 Agent |
| Step | 两者的执行步骤 | 具体执行节点 |
| Artifact | MIRA Artifact | 持久化执行结果 |
| Event | Orca Message / Events | 记录执行过程 |
| Checkpoint | MIRA Checkpoint | 支持恢复 |

### 一个特别值得注意的设计

我不建议把 Run 和 Attempt 合并。

例如：

用户说：

> 帮我研究一下最近的 AI Agent 技术。

系统创建：

```text
Task: AI Agent Research
  |
  +-- Run 001
  |     |
  |     +-- Attempt 001
  |     +-- Attempt 002
  |
  +-- Run 002
        |
        +-- Attempt 001
```

用户第二天又说：

> 再帮我研究一下最近的 AI Agent 技术。

这是一个新的 Run，而不是原来 Run 的 Retry。

如果只是上一次执行中断，恢复则可以是原 Run 的新 Attempt。

这三个层次的身份必须清晰。

---

# 八、最终结论

如果让我给三个项目分别定位：

| 产品 | 一句话定位 |
|---|---|
| MIRA | 让 Agent 能够持续完成复杂工作 |
| Orca.dev | 让多个 Agent 能够协同完成工作 |
| Orca Agent Engine | 让 Agent 能够在企业环境安全、可靠地运行 |

**对于你的 Personal Agent，我建议研究优先级：**

1. Orca.dev：重点研究 Coordinator、Task、Dispatch、Worker 生命周期。
2. MIRA：重点研究 Project、ModuleRun、Attempt、Artifact、Context 传递。
3. Orca Agent Engine：重点研究 Harness、Sandbox、Gateway、Registry。

最后有一个架构判断：

**一个成熟的 Personal Agent，很可能同时需要这三种能力：长期任务管理、多 Agent Orchestration、底层 Agent Runtime。它们并不是相互替代的关系。**

---

### 官方资料与源码入口

- [MIRA 官方文档](https://mira-intelligence.github.io/en/?utm_source=chatgpt.com)
- [MIRA GitHub](https://github.com/MIRA-Intelligence?utm_source=chatgpt.com)
- [Orca.dev Orchestration 文档](https://orca.dev/docs/cli/orchestration?utm_source=chatgpt.com)
- [Orca Agent Engine 架构文档](https://docs.runorca.ai/agent-engine/get-started/architecture?utm_source=chatgpt.com)
- [Orca Agent Engine GitHub](https://github.com/run-orca?utm_source=chatgpt.com)

**我的建议：下一步直接深入 Orca.dev 的 Coordinator → Task → Dispatch → Worker 整个执行链路。** 这部分与你目前正在做的 Personal Agent Orchestrator 最接近，研究价值最高。
