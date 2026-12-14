# Personal Agent 分布式定时任务调度系统设计

## 1. 项目目标

为企业级 Personal Agent 构建一个高可用、高吞吐的分布式定时任务调度系统。

业务模型：

- 面向约 100 万用户。
- 每个用户可以创建任意数量的定时任务。
- 预计支持 1000 万级 Schedule。
- 所有用户共享统一的 Agent 入口，不区分 Session。
- Scheduler 只负责准时触发任务，并将 Trigger Event 投递到消息队列。
- 不负责 Agent Task 的执行、消费和执行结果管理。

### 核心性能目标

假设 1000 万个 Schedule 同时到期：

- 要求在 60 秒内全部成功投递到 MQ。
- 平均投递吞吐量约 166,667 events/s。
- 以 Broker 确认成功作为投递完成标准。
- 允许极少量重复投递，但不能因为 Scheduler 故障而丢失任务。
- 接受 At-Least-Once Delivery，通过 event_id 实现幂等。

注意：60 秒是目标 SLA，需要通过真实环境 Benchmark 验证，不是预设的性能保证。

---

## 2. 核心架构原则

采用：

**PostgreSQL + Distributed Scheduler + Kafka**

整体架构：

```text
Schedule Management API
          |
          v
     PostgreSQL
  (Source of Truth)
          |
          v
    Schedule Loader
          |
     Virtual Sharding
          |
    Scheduler Cluster
          |
     Local Queues
          |
   Async Batch Producer
          |
          v
        Kafka
          |
          v
   Agent Consumers
```

核心职责：

### PostgreSQL

- 保存完整 Schedule 定义。
- 保存 Schedule 状态。
- 保存 next_fire_time。
- 保存版本号。
- 作为唯一权威数据源。
- 支持 Scheduler 故障后的数据恢复。

### Schedule Loader

- 提前加载即将到期的 Schedule。
- 按逻辑分片分配调度任务。
- 避免到期时才查询数据库。
- 支持批量读取。

### Scheduler Cluster

- 负责分布式分片管理。
- 负责发现到期 Schedule。
- 负责 Trigger Event 构建。
- 负责异步投递 Kafka。
- 不负责 Agent Task 执行。

### Kafka

- 持久化 Trigger Event。
- 支持高吞吐异步投递。
- Scheduler 不等待 Consumer 消费完成。

---

## 3. PostgreSQL 数据设计

PostgreSQL 是唯一权威存储。

建议 Schedule 至少包含：

```text
id
tenant_id
schedule_type
cron_expression
next_fire_time
status
version
payload
created_at
updated_at
```

建议考虑以下索引：

```sql
CREATE INDEX idx_schedule_due
ON schedules (shard_id, next_fire_time, id)
WHERE status = 1;
```

注意：

- 根据实际 PostgreSQL 版本和查询计划验证索引。
- next_fire_time 使用带时区的时间类型，统一使用 UTC。
- 不要对索引列使用函数包装。
- 通过 EXPLAIN ANALYZE 验证批量到期查询。
- 不要使用 OFFSET 深分页。
- 如果规模需要，再考虑 PostgreSQL Declarative Partitioning。

PostgreSQL 原生支持 Partial Index、Partitioning、SKIP LOCKED 等能力，可以作为设计基础。

---

## 4. Schedule 分片设计

采用 Virtual Sharding。

例如：

```text
shard_id = hash(schedule_id) % 1024
```

1024 只是初始设计参数，需要通过 Benchmark 调整。

原则：

- 按 Schedule ID 分片，而不是 User ID。
- 一个用户的 Schedule 可以分散在多个 Shard。
- Scheduler 节点领取逻辑 Shard。
- Scheduler 扩容时重新分配 Shard。
- 不要将 Schedule Shard 与 Kafka Partition 强绑定。

需要考虑节点故障后的 Shard 接管。

可使用 etcd Lease 或 PostgreSQL Advisory Lock 等机制进行协调。

无论采用哪种机制，都需要考虑租约过期、节点暂停、网络分区和旧节点恢复后的 fencing 问题。

---

## 5. Schedule Loading 与调度

不要为每个 Schedule 创建独立线程或 Timer。

采用批量预加载。

建议：

1. Scheduler 提前加载未来 1～5 分钟内需要触发的 Schedule。
2. 按 Shard 批量读取。
3. 加载到本地有界队列。
4. 到期后批量 Drain。
5. 交给异步 Producer。

推荐初期使用：

- PostgreSQL：持久化与批量读取。
- Java PriorityQueue 或其他合适的本地队列。
- 有界队列：控制内存和背压。
- 独立 Loader Pool 与 Dispatcher Pool。

不必一开始引入 Redis ZSET 或 Timing Wheel。

如果 PostgreSQL 在实际压测中无法满足加载吞吐量，再考虑增加 Redis 热索引或其他时间索引结构。

---

## 6. Kafka 投递

采用 Kafka Async Producer。

核心原则：

- 不同步等待每条消息的 ACK。
- 使用 Producer Batch。
- 使用 Callback 处理发送结果。
- 控制 In-flight 请求。
- 控制 Buffer Memory。
- 使用有界本地队列。
- Kafka 变慢时实施背压。
- 合理配置 acks=all、min.insync.replicas。
- 开启 Producer Idempotence。

初始 Benchmark 参数可以考虑：

```text
Partition: 256～512
Replication Factor: 3
Batch Size: 128KB～256KB
Compression: LZ4 / ZSTD
ACK: all
```

这些是测试起点，不是最终生产配置。

需要验证：

- 真实消息大小。
- Broker 写入能力。
- 副本复制能力。
- 网络带宽。
- Producer 吞吐量。
- P95/P99 ACK 延迟。

---

## 7. 可靠性设计

采用 At-Least-Once，不追求跨 PostgreSQL 与 Kafka 的 Exactly-Once。

核心要求：

### 7.1 Trigger Event 独立建模

Schedule Definition 与 Trigger Instance 不应该混为一谈。

Trigger Event 建议包含：

```json
{
  "event_id": "deterministic-event-id",
  "tenant_id": "tenant-001",
  "schedule_id": "schedule-001",
  "scheduled_at": "2026-12-14T12:00:00Z",
  "schedule_version": 1,
  "payload": {}
}
```

event_id 应根据 schedule_id 和本次计划触发时间确定性生成。

### 7.2 防止重复投递造成问题

可能出现：

1. Kafka 成功收到消息。
2. Scheduler 尚未更新 PostgreSQL。
3. Scheduler 崩溃。
4. 新节点接管并重新投递。

允许重复投递，但 event_id 必须保持一致。

消费者通过 event_id 实现幂等。

### 7.3 状态推进

需要明确设计：

- Schedule 的下一次触发时间。
- 当前 Trigger 的投递状态。
- Kafka ACK。
- Scheduler 节点租约。
- 未确认 Trigger 的恢复。

不要在 Kafka ACK 之前永久删除当前 Trigger。

建议评估 PostgreSQL Outbox Pattern：

- 先将 Trigger Event 持久化到 Outbox。
- 异步 Dispatcher 投递 Kafka。
- Broker ACK 后标记 Published。
- 故障后恢复未发布记录。

但必须通过 Benchmark 评估 Outbox 对 16.7 万 events/s 的写入压力。

可以比较 Outbox 和直接投递加恢复机制的复杂度及性能，不要未经验证就假设其中一种一定更优。

---

## 8. 容量规划目标

目标场景：

| 指标 | 数值 |
|---|---:|
| 用户数量 | 100 万 |
| Schedule 数量 | 1000 万 |
| 同时到期数量 | 1000 万 |
| 投递时间窗口 | 60 秒 |
| 平均投递 TPS | 166,667 |
| 平均消息大小 | 暂按 1KB |
| 总消息数据量 | 约 10GB |

需要 Benchmark：

1. PostgreSQL 批量加载 1000 万 Schedule。
2. Scheduler 内存加载及分发能力。
3. Kafka 1000 万条消息的实际 ACK 吞吐量。
4. 完整链路 60 秒投递能力。
5. Scheduler 节点故障后的恢复能力。
6. Kafka 暂时不可用时的积压与恢复能力。

建议分别测试正常场景和 1000 万任务集中到期的极端场景。

---

## 9. 暂时不引入的组件

初期尽量保持架构轻量：

- 不引入 Quartz。
- 不引入 PowerJob。
- 不引入 Temporal。
- 不引入 Airflow。
- 不引入 Redis Cluster，除非 Benchmark 证明 PostgreSQL 需要热索引加速。
- 不使用每个 Schedule 一个线程的设计。
- 不实现复杂的 DAG、Workflow 和 Task Execution Lifecycle。

---

## 10. 给 Coding Agent 的实施要求

请先检查现有代码库，再制定具体改造方案。

不要直接按照本文重写系统。

重点检查：

1. 当前使用的 PostgreSQL 版本。
2. 现有 Schedule 数据模型。
3. 当前 MQ 类型和 Producer 实现。
4. 当前服务部署方式。
5. 是否已有分布式锁或协调机制。
6. 当前代码中 Schedule 的创建、修改、暂停、删除流程。
7. 是否已有任务执行入口和统一 Agent Event Schema。

然后：

- 尽量复用现有架构和组件。
- 保持 Schedule Management API 与 Trigger Event Schema 稳定。
- 将 Scheduler 与 Agent Execution 解耦。
- 设计分片、批量加载、异步投递和故障恢复。
- 避免引入不必要的基础设施。
- 为核心调度链路提供可独立运行的 Benchmark。
- 先输出改造方案和架构差异，再实施代码修改。

最终验收标准：

**在可复现的测试环境中，1000 万个 Schedule 同时到期，60 秒内全部获得 Kafka Broker ACK，且 Scheduler 节点故障不会造成已确认或未确认 Trigger 的永久丢失。**
