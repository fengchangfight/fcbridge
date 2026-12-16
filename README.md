# Personal Agent · Realtime Interaction

一套现实可落地的 Dot-like 交互方案：让用户通过语音和文字持续委托工作；连接可以结束，Agent 工作可以继续；用户回来时能够恢复上下文、查看进度并接收结果。

## 01 · 产品目标与边界

把 Dot-like 能力理解为“持续可达的个人工作代理”，而不是一个一直开着麦克风的语音聊天机器人。

- **自然交互**：语音、文字、文件都能进入同一套交互入口；允许用户打断、补充和切换话题。
- **持续工作**：复杂请求转为后台 Task；用户挂断、关页面或离线，不影响任务执行。
- **持续上下文**：Topic 跨会话存在；重连后可恢复最近话题、活动任务和未读结果。

> **核心设计原则：**Connection、Interaction Session、Topic、Turn、Task、Notification 必须是不同的概念，拥有独立状态和生命周期。

### 第一版明确不做

- 不做默认常开麦克风、环境监听或唤醒词。
- 不自研 WebRTC SFU、ASR 模型或 TTS 引擎。
- 不让语音连接持有 Agent 执行状态。
- 不追求所有请求都实时语音回答；耗时工作以确认受理、后台执行、完成通知为主。

## 02 · 核心领域模型

| 实体 | 回答的问题 | 生命周期 | 关键关系 |
| --- | --- | --- | --- |
| **Connection** | 网络通道是否连着？ | 秒～小时 | 属于 User；可承载一个 Session 的实时流量 |
| **Interaction Session** | 这次连续交互是什么？ | 分钟～小时 | 属于 User；可跨多个 Topic；可经历多个 Connection |
| **Topic** | 长期在讨论什么？ | 天～年 | 属于 User；关联多次 Session、Message、Task |
| **Turn** | 当前一轮输入/响应处于什么阶段？ | 秒～分钟 | 属于 Session；一个用户 Turn 可产生多个 Agent Action |
| **Task** | 被委托的工作是否完成？ | 秒～天 | 属于 User，可关联 Topic / Request；独立于连接 |
| **Notification** | 有什么结果需要用户知道？ | 持久化 | 通常关联 Task；在线推送只是投递方式 |

```text
User
 ├─ Connection
 └─ Interaction Session ── Turn / Message
                         ├─ Topic
                         └─ Task ── Notification
```
注：逻辑关系示意；Session 与 Topic 可多对多关联。

说明：图示是逻辑关系，不代表必须按图拆成微服务或数据库外键。Session 与 Topic 是多对多更合理；Task 可由一次请求产生，也可由多个请求共同推动。

### 建议的 Topic 解析优先级

用户显式选择 最高优先级 → 明确提及已有话题 高优先级 → 上下文 / 最近活动推断 需要置信度 → 询问用户或创建新 Topic 兜底

## 03 · 总体架构

采用“实时交互平面 + 持久化工作平面”的双平面架构。实时平面负责低延迟输入输出；工作平面负责可靠执行、状态持久化和离线通知。

```text
Client
  ├─ Realtime Edge (WebRTC / WebSocket)
  └─ Media & Speech Adapter (LiveKit / VAD / ASR / TTS)
             ↓
      Interaction Runtime
             ↓
        Orchestrator
        ├─ Synchronous Agent Path
        └─ Task Service + Event Bus → Agent Workers
```

### 部署边界建议

| 组件 | 第一版部署建议 | 何时拆分 |
| --- | --- | --- |
| Realtime Gateway + Interaction Runtime | 同一应用、清晰模块边界 | 连接规模或发布节奏要求独立扩容时 |
| Speech Provider | 外部托管服务 / LiveKit Agent 集成 | 成本、延迟、数据驻留要求驱动 |
| Orchestrator | 独立业务模块或服务 | 成为多入口共享的核心控制平面时 |
| Task Service / Workers | 复用现有异步任务体系 | 按队列、资源类型和租户公平性扩容 |
| Notification | 可先作为 Task Service 的独立模块 | 渠道、投递量、重试策略复杂后 |

## 04 · 实时语音链路

### 第一阶段采用 Chained Pipeline

麦克风 Audio Capture → WebRTC 音频媒体流 → VAD + Streaming ASR Partial / Final → Turn Manager 确定用户说完 → Orchestrator 统一文本输入 → Agent Response + TTS 流式输出

选择这条路线的理由：与现有文本 Agent 复用度高、可观测性好、Transcript 容易持久化、Provider 可替换。后续再增加 Speech-to-Speech Adapter，不改变 Topic / Task / Notification 领域模型。

> **关键规则：**Partial Transcript 用于字幕和实时反馈；只有 Final Transcript（或明确提交的语义片段）才进入正式请求处理。不要每识别几个字就触发一次 Agent。

### 语音与文字统一输入

```json
{
  "event_id": "evt_01J...",
  "event_type": "USER_INPUT_FINALIZED",
  "input_type": "AUDIO_TRANSCRIPT",
  "user_id": "usr_123",
  "session_id": "ses_123",
  "turn_id": "turn_008",
  "client_sequence": 42,
  "payload": {
    "text": "帮我研究一下 Temporal 的持久化机制",
    "language": "zh-CN",
    "audio_duration_ms": 4200
  }
}
```

文字输入使用相同 Envelope，只将 `input_type` 设为 `TEXT`。原始音频是否保存应作为单独的隐私与产品策略，不要默认永久留存。

### 打断（Barge-in）必须分层

| 动作 | 默认处理 | 不能误做的事 |
| --- | --- | --- |
| 停止当前 TTS 播放 | 立即停止客户端播放并清理输出缓冲 | 不能因此删除已完成的消息 |
| 取消当前回答生成 | 取消当前 Turn 的 generation | 不能自动取消后台 Task |
| 取消后台 Task | 仅在用户明确要求或策略允许时取消 | 不能把“打断说话”理解成“取消工作” |

### Turn 状态机

IDLE 等待输入 → USER_SPEAKING VAD 检测到讲话 → USER_TURN_FINAL ASR 确认提交 → AGENT_THINKING 处理 / 路由 → AGENT_SPEAKING 流式回答 → INTERRUPTED 回到输入阶段

实现时状态机应允许超时、取消、重试和异常转移；不要只靠前端按钮状态推断服务端状态。

## 05 · Agent 协调模型

Realtime Runtime 管“这轮交互怎么进行”；Orchestrator 管“用户想做什么”；Task Service 管“被委托的工作如何可靠完成”。

- **交互型请求 · Synchronous**：解释概念、简短问答、澄清问题。尽量在当前 Turn 内给出响应，可流式返回。
- **工作型请求 · Asynchronous**：研究、生成报告、批量处理、定时监控。先持久化 Task，再异步执行。

### 推荐决策流程

1. 将最终文本 / 文件 / 显式控制指令标准化为 User Input。
2. 解析用户意图、当前 Topic、相关历史和活动 Task。
3. 判断是否需要澄清、即时回答、创建 Task，或更新已有 Task。
4. 若创建 Task：先写入数据库，再可靠发布事件；收到持久化成功后才向用户承诺“已创建”。
5. 执行结果更新 Task 状态，并创建 Notification；若用户在线则额外实时推送。

### “听到了”不等于“办妥了”

| 业务状态 | 用户表达 | 可信条件 |
| --- | --- | --- |
| RECEIVED | 我听到了 / 收到你的消息 | 输入事件已被服务端接收 |
| UNDERSTOOD | 我理解你想做什么 | 意图解析完成；必要时仍需确认 |
| ACCEPTED | 我来处理 | 系统决定接单，但尚未保证执行启动 |
| QUEUED / RUNNING | 已经开始处理 | Task 已持久化并进入可执行队列 / Worker 已领取 |
| COMPLETED | 已经完成 | 结果已持久化，状态提交成功 |
| FAILED / CANCELLED | 执行失败 / 已取消 | 终态已持久化 |

> **产品文案约束：**“我听到了”可以在接收后说；“已经设置好了”必须等 Scheduler / Task Service 确认持久化成功后再说。自然语言承诺必须由真实业务状态支撑。

### 并行与依赖

一次用户请求可以创建一个 Task，也可以创建 Task Group。相互独立的工作并行执行；有依赖关系的工作由 Workflow / Task Service 编排。不要让语音 Runtime 负责 DAG 调度。

## 06 · 生命周期与断线恢复

### 连接断开不等于会话结束，更不等于任务取消

| 事件 | Connection | Session | Task |
| --- | --- | --- | --- |
| 用户主动挂断 | 关闭 | ENDED 或 PAUSED | 继续运行 |
| 网络意外断开 | DISCONNECTED | 短暂 SUSPENDED | 继续运行 |
| 用户稍后回来 | 创建新连接 | 恢复或创建新 Session | 加载活动任务状态 |
| 用户明确取消任务 | 不要求断开 | 继续 | 发出取消请求，按执行器能力协作取消 |

### 重连恢复流程

新 Connection 重新鉴权 → 恢复 User Context 加载偏好与权限 → Topic Index 最近话题与摘要 → Active Tasks 状态与进度 → Inbox 未读完成结果

不要尝试复活旧的 WebRTC 连接。重连创建新 Connection，通过持久化 Session / Topic / Task 恢复业务体验。

### Notification Inbox

通知必须先持久化，再尝试 WebSocket / Push 投递。客户端断线时通知仍保留；重新连接后通过游标拉取未读通知，避免“推送丢了就永远不知道”。

## 07 · PostgreSQL 数据模型建议

PostgreSQL 作为业务事实来源（source of truth）。Redis 可承载短期连接路由、限流和临时状态；不要把关键 Task 状态只放 Redis。

```json
users
  id, ...

connections
  id, user_id, device_id, gateway_id, status,
  connected_at, last_seen_at, disconnected_at

interaction_sessions
  id, user_id, status, started_at, last_active_at, ended_at

session_topics
  session_id, topic_id, relation_type, created_at

topics
  id, user_id, title, summary, status, last_active_at

turns
  id, session_id, topic_id, status, started_at, completed_at

messages
  id, user_id, session_id, topic_id, turn_id,
  role, modality, content, created_at

tasks
  id, user_id, topic_id, source_turn_id, status,
  task_type, idempotency_key, progress, result_ref,
  created_at, updated_at, completed_at

task_events
  id, task_id, event_type, payload, created_at

notifications
  id, user_id, task_id, type, payload,
  created_at, read_at, delivery_status

outbox_events
  id, aggregate_type, aggregate_id, event_type,
  payload, created_at, published_at
```

### 关键索引与约束

- `tasks(user_id, status, updated_at)`：加载用户活动任务。
- `topics(user_id, last_active_at DESC)`：最近 Topic 列表。
- `messages(topic_id, created_at)`：按 Topic 读取消息。
- `notifications(user_id, read_at, created_at)`：Inbox 未读查询。
- `UNIQUE(user_id, idempotency_key)`：防止重复创建任务。
- 所有租户数据访问必须带 `user_id` 约束；高隔离需求可进一步使用 PostgreSQL RLS。

> 不建议把每个 Partial Transcript、每个音频帧都写 PostgreSQL。只持久化最终确认的用户输入、必要的审计事件和业务状态变化。

## 08 · 事件与 API 契约

### 客户端到服务端

| 事件 / API | 用途 | 可靠性要求 |
| --- | --- | --- |
| `POST /realtime/session` | 创建或恢复交互 Session，签发短期连接凭证 | 鉴权、幂等 |
| `POST /realtime/token` | 获取 LiveKit / WebRTC 短期 Token | 短时有效、限定 Room / 权限 |
| `USER_TEXT_SUBMITTED` | 提交文字输入 | 持久化、幂等 |
| `USER_AUDIO_FINALIZED` | ASR 最终文本进入业务流程 | 持久化、幂等 |
| `CLIENT_INTERRUPT` | 停止当前播放 / 请求取消当前生成 | 低延迟、可重复 |
| `CLIENT_DISCONNECTED` | 连接关闭提示 | 可由心跳超时补偿 |

### 服务端到客户端

| 事件 | 客户端行为 |
| --- | --- |
| `TRANSCRIPT_PARTIAL` | 更新临时字幕，不当成正式消息 |
| `TURN_STATE_CHANGED` | 显示聆听、思考、回答状态 |
| `AGENT_TEXT_DELTA` | 流式显示文字 |
| `AGENT_AUDIO_CHUNK` | 播放音频片段（若采用服务端音频输出） |
| `TASK_STATE_CHANGED` | 显示任务已受理、执行中、完成或失败 |
| `NOTIFICATION_AVAILABLE` | 刷新 Inbox；事件本身不是唯一数据来源 |

### 事件 Envelope

```json
{
  "event_id": "evt_...",
  "event_type": "TASK_STATE_CHANGED",
  "user_id": "usr_...",
  "session_id": "ses_...",
  "topic_id": "top_...",
  "turn_id": "trn_...",
  "task_id": "tsk_...",
  "correlation_id": "req_...",
  "causation_id": "evt_previous",
  "sequence": 108,
  "occurred_at": "2026-12-16T06:00:00Z",
  "payload": { "status": "RUNNING", "progress": 0.35 }
}
```

### 事件分流原则

- **实时、可丢弃或可重建**：音频帧、Partial Transcript、临时字幕、播放 chunk。走 WebRTC / Data Channel / WebSocket，不进入业务消息队列。
- **业务事实、必须可恢复**：Final Input、Task Created / Completed、Topic 变更、Notification。数据库事务 + Outbox + Broker。

## 09 · 可靠性、扩展与故障处理

### 推荐可靠性模式

- **Transactional Outbox：**Task 状态与待发布事件在同一 PostgreSQL 事务提交，后台 Publisher 重试发布。
- **At-least-once + Idempotent Consumer：**接受消息可能重复；用 event_id / idempotency_key 去重，不追求端到端“绝对 exactly-once”。
- **Lease / Heartbeat：**Worker 领取 Task 使用租约；Worker 崩溃后租约过期，任务可重新调度。
- **状态机约束：**只允许合法状态转移；终态不可被迟到事件覆盖。
- **重连游标：**客户端记录最后处理的事件序号；重连后补拉缺失的持久化事件。

### 故障与降级

| 故障 | 系统行为 | 用户体验 |
| --- | --- | --- |
| ASR Provider 不可用 | 熔断、有限重试、切换备用 Provider | 提示语音暂不可用，可改用文字 |
| TTS 不可用 | 保留文本回答 | 文字继续可用 |
| Realtime Gateway 重启 | 客户端重连到其他实例；恢复业务状态 | 短暂断线，任务不中断 |
| Broker 暂时不可用 | Outbox 保留未发布事件，恢复后补发 | 任务可能延迟启动，不丢请求 |
| Worker 崩溃 | 租约过期、重试或进入 DLQ | 任务显示重试中 / 需要处理 |
| 推送失败 | Notification 仍保留 Inbox | 用户下次打开时仍可看到 |

### 扩容维度

- **Realtime Gateway**：按并发连接数、带宽、CPU 和连接 churn 水平扩容。
- **Speech Workers / Provider**：按并发音频流、实时延迟、供应商配额扩容。
- **Agent Workers**：按队列积压、任务类型、CPU / GPU / 外部 API 限额扩容。

不要用“在线用户数”作为唯一容量指标。音频并发、平均讲话时长、每分钟输入事件、ASR 实时因子、任务队列积压和 Provider 限额都要分别建模。

### 可观测性

| 指标 | 定义 / 关注点 |
| --- | --- |
| Connection Success Rate | 成功建连比例、建连耗时、异常断开率 |
| End-of-Speech → First Response | 用户说完到 Agent 首次反馈的端到端延迟 |
| ASR Finalization Latency | 语音结束到 Final Transcript 的耗时 |
| Barge-in Success Rate | 用户打断后播放停止的成功率和耗时 |
| Task Dispatch Latency | Task 持久化到 Worker 领取的耗时 |
| Event Lag / Outbox Age | 事件积压、未发布 Outbox 最老年龄 |
| Reconnect Recovery | 重连后状态恢复成功率、补拉事件数量 |

## 10 · 安全、隐私与成本

- **身份与权限**：短期媒体 Token；服务端验证 user_id / room / scope；工具调用重新鉴权；租户数据隔离。
- **音频与 Transcript**：明确告知采集状态；默认不永久保存原始音频；Transcript 设置保留策略和用户删除能力。
- **滥用防护**：连接数、音频时长、请求速率、并发 Task、Provider 成本配额；异常流量熔断。
- **成本控制**：VAD 静音检测、空闲超时、分层模型、ASR/TTS Provider 路由、用户可切换文字模式。

> 浏览器或客户端只拿短期、受限的连接凭证。模型供应商 API Key、工具凭证和长期访问令牌必须留在服务端。

### 语音权限与主动行为

- 第一版仅在用户显式开启语音模式后采集音频；挂断后立即停止采集。
- Agent 主动通知通过 Inbox / Push 完成，不等于后台监听麦克风。
- 涉及发送邮件、付款、删除数据、对外发布等高影响操作，应根据风险要求二次确认。

## 11 · 实施路线与验收标准

| 阶段 | 交付范围 | 验收标准 |
| --- | --- | --- |
| **0 · 基础契约** | 领域模型、事件 Envelope、Task 状态契约、Session API | 文字输入和现有 Agent 能通过统一 Interaction API 工作 |
| **1 · Voice MVP** | LiveKit / WebRTC、Streaming ASR、VAD、TTS、基础 Turn Manager | 可自然完成一轮语音问答；Final Transcript 正确落库 |
| **2 · Multimodal Session** | 语音与文字混合输入、Topic Resolver、重连恢复 | 同一 Session 可语音/文字切换；Topic 不依赖 Connection |
| **3 · Background Agent** | Task Service 集成、异步执行、Inbox、在线推送 | 挂断后任务继续；完成结果可在下次打开时找回 |
| **4 · Production Hardening** | 幂等、Outbox、限流、熔断、指标、压测、权限 | Gateway 重启不丢业务任务；重复提交不会重复创建任务 |
| **5 · Natural Voice** | Speech-to-Speech、低延迟 Barge-in、多设备控制 | 模型可替换；打断语音不会误取消后台任务 |

### MVP 建议先做的垂直切片

用户说一句话 “研究 Temporal” → ASR Final 得到文本 → 创建 Task PG 提交成功 → 语音确认 “已开始研究” → 用户挂断 连接释放 → Worker 完成 结果入库 → Inbox 通知 回来可查看

这个切片比先追求完美的语音自然度更有价值：它验证了 Dot-like 产品最核心的承诺——用户可以委托工作，然后离开。

## 12 · 最终推荐与待确认决策

### 建议直接采用的方案

| 领域 | 推荐 | 原因 |
| --- | --- | --- |
| 媒体传输 | LiveKit / WebRTC | 避免自研媒体基础设施；支持实时音频与数据通道 |
| 语音处理 | 第一版 Streaming ASR + VAD + TTS | 最大化复用文本 Agent；易调试和替换 |
| 交互入口 | 统一 Interaction Event | 文字、语音、文件共用同一业务入口 |
| 上下文 | Topic 独立于 Session | 跨天、跨设备延续话题 |
| 长任务 | 复用现有 Task Service / Worker | 断线不影响执行，避免重复造轮子 |
| 持久化 | PostgreSQL + Outbox | 业务状态可靠；事件可恢复发布 |
| 实时状态 | WebSocket / Data Channel | 用于低延迟 UI 更新，不作为事实来源 |
| 离线结果 | Notification Inbox | 推送失败或用户离线时仍可找回 |

### 实施前只需要拍板的五件事

1. **媒体层：**采用托管 LiveKit Cloud，还是自托管 LiveKit？先按部署与数据驻留要求决策。
2. **语音供应商：**首选 ASR / TTS Provider，以及是否需要备用供应商。
3. **Session 产品语义：**用户回来时恢复原 Session，还是创建新 Session 并关联旧 Topic？建议默认新 Session、恢复 Topic。
4. **多设备策略：**第一版采用一个用户一个 Active Voice Controller，其余设备只读 / 可接管。
5. **音频保留：**是否保存原始音频、保存多久、用户如何删除；建议默认不保存原始音频。

> **最终架构判断：**把 Realtime Interaction 做成 Personal Agent 的统一入口，而不是把 Agent 改造成一个语音程序。语音负责“实时交流”，Orchestrator 负责“理解与分配”，Task 系统负责“持续完成工作”，Inbox 负责“用户回来后拿到结果”。
