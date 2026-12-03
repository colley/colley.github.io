## 消息队列

消息队列（MQ）解决三个经典问题：**解耦**（生产者不关心谁消费）、**异步**（主流程不等下游）、**削峰填谷**（把瞬时洪峰暂存，消费者按能力处理）。代价是引入最终一致性、重复消息、消息丢失和运维复杂度——能用数据库事务表解决的简单场景，不一定要上 MQ。

### 一、两种模型

| 模型 | 特点 | 典型实现 |
| --- | --- | --- |
| 队列（Queue） | 一条消息只被一个消费者消费，竞争消费 | RabbitMQ、RocketMQ、JMS |
| 发布订阅（Topic） | 一条消息被每个消费者组各消费一次 | Kafka、RocketMQ、Pulsar |

Kafka 的消费者组（Consumer Group）同时实现了两种语义：**组内是队列**（同一 Partition 只分配给组内一个消费者），**组间是发布订阅**（不同组各自维护 offset）。

### 二、主流 MQ 对比

| 维度 | Kafka | RocketMQ | RabbitMQ | Pulsar |
| --- | --- | --- | --- | --- |
| 定位 | 高吞吐日志/流处理 | 业务消息、事务消息 | 灵活路由的企业消息 | 云原生存算分离 |
| 吞吐 | 极高（顺序写页缓存 + 零拷贝） | 高 | 中 | 高 |
| 延迟 | ms 级（批量带来轻微延迟） | ms 级 | µs~ms 级 | ms 级 |
| 顺序 | Partition 内有序 | 队列内严格有序 | 单队列有序 | Partition 内有序 |
| 事务消息 | 支持（read_committed） | 半消息 + 事务回查（成熟） | 不支持完整事务消息 | 支持事务 |
| 延迟消息 | 需自己实现（时间轮/外部存储） | 内置延迟等级 | TTL + 死信交换机 | 内置 |
| 运维 | 3.x 起 KRaft 可去掉 ZooKeeper | NameServer + Broker | Erlang，镜像队列/Quorum Queue | BookKeeper，较重 |

选型经验：**日志采集/大数据管道 → Kafka；电商交易类、要事务消息和延迟消息 → RocketMQ；复杂路由、低延迟、小规模 → RabbitMQ**。

### 三、Kafka 关键机制

#### 1. 存储与读写

- Topic 划分为多个 Partition，每个 Partition 是一个**append-only 日志段**，顺序写磁盘、零拷贝（`sendfile`）发送，这是高吞吐的根本。
- 每个 Partition 有 Leader 和若干 Follower；ISR（in-sync replicas）是与 Leader 保持同步的副本集合。Leader 宕机只从 ISR 中选新 Leader。
- 消费位点 offset 由消费者自己提交，Broker 不记录"是否已消费"。

#### 2. KRaft 模式（你当前用的 3.9.0）

KRaft 用 Raft 一致性协议把元数据（Topic、Partition、Controller、ISR）存在 Kafka 自身，不再依赖 ZooKeeper：

```properties
# config/kraft/server.properties 关键配置
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@192.168.56.200:9093,2@192.168.56.201:9093,3@192.168.56.202:9093
listeners=PLAINTEXT://:9092,CONTROLLER://:9093
inter.broker.listener.name=PLAINTEXT
log.dirs=/data/kraft-combined-logs
```

部署要点：
1. 先 `kafka-storage.sh format -t <cluster-id> -c config/kraft/server.properties`，**集群所有节点用同一个 cluster-id**；
2. 生产环境至少 3 个 controller 投票节点（奇数），controller 与 broker 可分离部署；
3. 单节点 KRaft 只适合开发调试，不能提供故障切换；
4. 数据目录挂载后不要重复 format，否则元数据丢失；
5. 4.x 起 ZooKeeper 模式被移除，新集群一律 KRaft。

#### 3. 可靠性三道关卡

| 环节 | 风险 | 配置/做法 |
| --- | --- | --- |
| 生产端 | Leader 切换时消息丢失 | `acks=all` + `enable.idempotence=true` + `min.insync.replicas=2` |
| Broker 端 | 选举了落后副本 | `unclean.leader.election.enable=false`（宁可不可用，不要丢数据） |
| 消费端 | 自动提交导致"消费了但没处理完" | `enable.auto.commit=false`，业务处理成功后手动提交 |

```java
@Configuration
public class KafkaConfig {
    @Bean
    public ProducerFactory<String, String> producerFactory() {
        Map<String, Object> props = new HashMap<>();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "192.168.56.200:9092");
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);
        props.put(ProducerConfig.MAX_IN_FLIGHT_REQUESTS_PER_CONNECTION, 5);
        props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "lz4");
        return new DefaultKafkaProducerFactory<>(props);
    }

    @Bean
    public KafkaTemplate<String, String> kafkaTemplate() {
        return new KafkaTemplate<>(producerFactory());
    }
}
```

```java
@KafkaListener(topics = "order-created", groupId = "inventory-group",
        containerFactory = "manualAckFactory")
public void onMessage(ConsumerRecord<String, String> record, Acknowledgment ack) {
    try {
        orderService.handle(record.key(), record.value()); // 必须幂等
        ack.acknowledge();                                  // 处理成功才提交
    } catch (Exception e) {
        // 不提交，交给重试/死信队列；不要吞异常后直接 ack
        throw e;
    }
}
```

> `max.in.flight.requests.per.connection <= 5` 是开启幂等后的要求；幂等生产者通过 PID + SequenceNumber 去重，只能保证**单生产者单分区**不重复。跨分区原子写入要用 Kafka 事务（`transactional.id` + `read_committed`）。

### 四、四个必答题

#### 1. 消息重复怎么解决？

MQ 只能提供 at-least-once，"恰好一次"要业务层兜底：

- **唯一键 + 数据库唯一索引**：消息带业务幂等键（订单号），消费前 `INSERT ... ON DUPLICATE KEY UPDATE`；最可靠。
- **Redis SETNX**：`SET msg:{id} 1 EX 86400 NX` 抢占成功才处理，注意删锁和过期的竞态。
- **状态机校验**：订单状态已是"已支付"时忽略重复扣减消息。

#### 2. 怎么保证顺序？

- Kafka：同一业务键（如订单 ID）Hash 到同一 Partition，分区内有序；`max.in.flight.requests.per.connection=1` 保证重试不打乱顺序（吞吐下降）。
- RocketMQ：`MessageQueueSelector` 把同一业务 ID 固定发到同一 MessageQueue，消费端用顺序监听器。
- 全局有序意味着单分区单消费者，吞吐极低——**绝大多数场景只需要分区/队列内有序**。

#### 3. 事务消息怎么做？

以 RocketMQ 半消息为例：

1. 发送半消息（对消费者不可见）；
2. 执行本地事务；
3. 根据本地事务结果 COMMIT / ROLLBACK；
4. Broker 未收到结果时回查生产者本地事务状态。

```java
@RocketMQTransactionListener
public class OrderTransactionListener implements RocketMQLocalTransactionListener {
    @Override
    public RocketMQLocalTransactionState executeLocalTransaction(Message msg, Object arg) {
        try {
            orderService.createOrder((OrderDTO) arg);
            return RocketMQLocalTransactionState.COMMIT;
        } catch (Exception e) {
            return RocketMQLocalTransactionState.ROLLBACK;
        }
    }

    @Override
    public RocketMQLocalTransactionState checkLocalTransaction(Message msg) {
        // 查本地事务表/订单表判断状态，返回 UNKNOWN 会继续回查
        return orderService.exists(msg.getHeaders().get("orderId"))
                ? RocketMQLocalTransactionState.COMMIT
                : RocketMQLocalTransactionState.ROLLBACK;
    }
}
```

Kafka 事务用于"消费-处理-生产"原子链路（`sendOffsetsToTransaction`），不是本地数据库事务的替代品；跨 DB 的一致性仍要看[分布式事务](Interview/distributed-transaction.md)。

#### 4. 消息积压怎么处理？

先定位是**生产突增**还是**消费变慢**（下游 DB 慢、消费线程少、每条消息都调外部接口）：

1. 消费能力问题 → 扩容消费者实例（Kafka 注意消费者数不能超过 Partition 数，不够就先扩 Partition）；
2. 消费逻辑慢 → 把耗时外部调用异步化，批量写库；
3. 已经积压百万级 → 写临时转发程序把消息搬到 N 倍分区的新 Topic，用更多消费者追平，再切回原 Topic；
4. 非关键消息 → 降级：设置过期时间直接丢弃或转储到死信队列，保住主链路。

> 切记：**不要简单加消费者指望线性提升**，消费者数超过 Partition 数后多余实例只会空转；也不要在积压时重启消费者组，rebalance 期间消费会暂停。

### 五、消费端重试与死信

推荐"本地重试 + 死信队列"两级处理：

```yaml
spring:
  kafka:
    listener:
      retry:
        max-attempts: 3
        initial-backoff: 1000
        multiplier: 2
        max-backoff: 10000
```

三次失败后发送到 `<topic>.DLT`，由人工或补偿任务处理。注意开启重试时监听器本身要幂等，且重试间隔要大于下游故障恢复窗口，否则重试只会放大压力。

### 六、常见踩坑

- **消息体不带版本号**：字段增删后新旧消费者并存导致反序列化失败；消息体统一带 `version` 和 `eventId`。
- **大消息**：Kafka 默认单条上限 1MB，大消息要改为"对象存储 + MQ 传指针"。
- **消费者 rebalance 频繁**：`max.poll.interval.ms` 小于单批业务处理时间会被踢出组，调大间隔或减小 `max.poll.records`。
- **/topic 命名混乱**：统一 `<域>.<事件>.<版本>`，如 `order.created.v1`，方便治理和重放。
- **把 MQ 当数据库用**：MQ 是临时存储，保留期有限；需要长期追溯要落库或入湖。

### 七、面试高频问法

1. **如何保证消息不丢？** 生产端 acks=all + 幂等/事务，Broker 端多副本 + ISR 限制，消费端手动提交 + 幂等；三端缺一不可。
2. **Kafka 为什么快？** 分区顺序写磁盘、页缓存、零拷贝、批量压缩、稀疏索引 + 二分查找。
3. **Kafka 和 RocketMQ 事务消息的区别？** RocketMQ 用半消息 + 回查实现本地事务与消息最终一致；Kafka 事务保证多分区生产与位点提交的原子性，不提供回查。
4. **如何保证消息只被消费一次？** 协议层做不到，只能 at-least-once + 业务幂等；宣称 exactly-once 的方案本质也是事务 + 去重。
