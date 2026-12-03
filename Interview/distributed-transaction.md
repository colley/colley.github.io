## 分布式事务

本地事务靠数据库的 ACID 就够了；一旦一个业务操作跨越多个数据库或多个服务，本地事务无能为力——这就是分布式事务问题。例如：下单要扣库存、扣余额、生成订单，分别在三个服务里。

### 一、先问：真的需要分布式事务吗

分布式事务的复杂度和性能代价很高，**优先通过设计规避**：

1. **聚合到一个服务/一个库**：库存和订单强耦合时，放在同一个限界上下文里用本地事务；
2. **最终一致性**：下单成功 → 发消息 → 异步扣库存，用户可容忍短暂延迟；
3. **对账 + 补偿**：金融场景用日终对账 + 人工/自动补偿，而不是实时强一致。

BASE 理论（Basically Available、Soft state、Eventually consistent）是分布式事务的思想基础：**接受中间状态，追求最终一致**。

### 二、方案全景

| 方案 | 一致性 | 性能 | 业务侵入 | 适用场景 |
| --- | --- | --- | --- | --- |
| 2PC / XA | 强一致 | 低（同步阻塞） | 低（DB 层） | 跨库短事务、金融核心 |
| TCC | 最终一致 | 高 | 高（写三个方法） | 需要明确预留资源的交易 |
| SAGA | 最终一致 | 高 | 中（写补偿） | 长流程、多参与方 |
| 本地消息表 | 最终一致 | 中 | 中 | 简单可靠，无 MQ 事务时 |
| 事务消息 | 最终一致 | 高 | 中 | RocketMQ 生态，下单类场景 |
| Seata AT | 最终一致（近似强） | 中 | 低（加注解） | Java 微服务、快速落地 |
| 最大努力通知 | 弱一致 | 高 | 低 | 支付结果通知等 |

### 三、2PC / XA

两阶段提交：

1. **Prepare**：协调者让所有参与者预提交，参与者写 redo/undo 并回复 Yes/No；
2. **Commit/Rollback**：所有参与者都 Yes 则提交，否则回滚。

问题：**同步阻塞**（参与者等协调者时锁住资源）、**协调者单点故障**、**第二阶段部分失败导致数据不一致**。三阶段提交（3PC）加入 CanCommit 和超时机制缓解阻塞，但不能完全解决网络分区问题。

MySQL XA 语法：

```sql
XA START 'tx1';
UPDATE inventory SET stock = stock - 1 WHERE sku_id = 1001;
XA END 'tx1';
XA PREPARE 'tx1';
XA COMMIT 'tx1';   -- 或 XA ROLLBACK
```

### 四、TCC（Try-Confirm-Cancel）

| 阶段 | 动作 |
| --- | --- |
| Try | 检查并**预留**资源（冻结库存、冻结余额） |
| Confirm | 真正执行，使用 Try 预留的资源，必须幂等 |
| Cancel | 释放预留资源，必须幂等 |

```java
@TccTransaction(confirmMethod = "confirmDeduct", cancelMethod = "cancelDeduct")
public void tryDeduct(DeductContext ctx) {
    inventoryMapper.freeze(ctx.getSkuId(), ctx.getCount());   // 可用库存 -N，冻结 +N
}

public void confirmDeduct(DeductContext ctx) {
    inventoryMapper.confirmFreeze(ctx.getOrderId());          // 冻结 -N，实际扣减
}

public void cancelDeduct(DeductContext ctx) {
    inventoryMapper.unfreeze(ctx.getOrderId());               // 冻结 -N，可用 +N
}
```

TCC 的三个经典问题：

- **幂等**：Confirm/Cancel 会被重复调用，必须按事务 ID 去重；
- **空回滚**：Try 未执行但收到 Cancel（Try 超时后协调者回滚），Cancel 要能识别并空回滚成功；
- **悬挂**：Cancel 先于 Try 到达，Try 之后不能再执行，要记录"已回滚"状态并拒绝。

### 五、SAGA

长事务拆成一系列本地事务 `T1, T2, ... Tn`，每个都有对应的补偿 `C1, C2, ... Cn`。失败时按逆序执行补偿。

- **编排式（Orchestration）**：一个协调器按流程调用各服务，逻辑集中清晰；
- **协同式（Choreography）**：各服务监听事件自行决定动作，松耦合但流程难追踪。

SAGA 不保证隔离性：中间状态对其他事务可见（如已扣款但未发货），业务上要能容忍或加状态屏蔽。

### 六、可靠消息最终一致性

#### 本地消息表

1. 本地事务中同时写业务数据和消息表（同一数据库事务）；
2. 后台任务扫描未发送消息投递到 MQ；
3. 消费方处理成功后更新消息状态，失败重试；
4. 定期扫描超时未完成消息做补偿。

#### RocketMQ 事务消息

见[消息队列](Interview/mq.md)：半消息 → 本地事务 → Commit/Rollback → 失败回查。相比本地消息表省去了消息表扫描任务。

### 七、Seata AT 模式

Seata 有三个角色：**TC（Transaction Coordinator，事务协调者）**、**TM（Transaction Manager，开启/提交全局事务）**、**RM（Resource Manager，管理分支事务）**。

AT 模式原理：

1. TM 向 TC 申请开启全局事务，拿到 XID；
2. 各 RM 执行本地业务 SQL 时，Seata 拦截并生成 `undo_log`（SQL 执行前后镜像），**在同一本地事务中提交业务数据和 undo_log**，此时就释放本地锁；
3. TM 通知 TC 全局提交/回滚；
4. 全局提交：TC 异步删除 undo_log；全局回滚：TC 通知 RM 根据 undo_log 反向补偿。

```java
@GlobalTransactional(rollbackFor = Exception.class)
public void createOrder(OrderDTO dto) {
    orderMapper.insert(dto);                 // 分支事务 1
    inventoryClient.deduct(dto.getSkuId());  // 分支事务 2（Feign 透传 XID）
    accountClient.debit(dto.getAmount());    // 分支事务 3
}
```

前置条件：每个参与事务的库都要有 `undo_log` 表；Seata Server（TC）要集群部署并配置数据库/Redis 存储。

AT 的局限：

- 依赖 SQL 解析，复杂 SQL/存储过程支持有限；
- 全局锁（`global_lock`）未释放时其他全局事务要等待，热点行会严重降级；
- 补偿是反向 SQL，不是业务补偿，不适合需要业务语义的场景（用 TCC）。

### 八、选型建议

| 场景 | 推荐 |
| --- | --- |
| 同库多表 | 本地事务，别用分布式事务 |
| 简单异步通知、可容忍延迟 | 本地消息表 / RocketMQ 事务消息 |
| 交易核心、需明确预留 | TCC |
| 长流程、第三方参与 | SAGA |
| 已有 Seata 基础设施、追求低侵入 | Seata AT |
| 跨库强一致、短事务、金融核心 | XA（接受性能代价） |

### 九、常见踩坑

- **以为加了注解就强一致**：AT/TCC/SAGA 都是最终一致，中间状态可见；
- **补偿接口不幂等**：网络重试导致重复扣减/重复退款；
- **忽略空回滚与悬挂**：TCC 实现里最容易被漏掉的两个场景；
- **全局锁热点**：所有订单都改同一库存行，Seata 全局锁排队，吞吐骤降；拆库存行或改用 Redis 预扣。
- **undo_log 堆积**：TC 异步删除失败导致表膨胀；定期清理 + 监控。
- **XID 透传丢失**：Feign/线程池/RPC 调用链中 XID 没传过去，分支事务各自提交，全局事务形同虚设；检查拦截器与 `ThreadLocal` 跨线程传递。

### 十、面试高频问法

1. **分布式事务有哪些方案？** 2PC/XA、TCC、SAGA、本地消息表、事务消息、Seata AT，按一致性和侵入程度取舍。
2. **TCC 的空回滚和悬挂怎么解决？** 用独立事务记录分支状态，Cancel 时判断 Try 是否执行，Try 时判断是否已回滚。
3. **Seata AT 的原理？** 一阶段本地提交 + undo_log 记录前后镜像，二阶段异步删日志或按镜像反向补偿。
4. **为什么最终一致更常用？** 强一致需要长时间锁资源和同步阻塞，吞吐和可用性都差；大多数业务可以接受短暂中间态。
