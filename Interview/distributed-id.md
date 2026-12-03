## 分布式 ID

分库分表之后数据库自增主键不再全局唯一；订单号、支付流水号、消息 ID、链路 TraceId 也都要求全局唯一。分布式 ID 生成器要满足：

- **全局唯一**（最基本，冲突即数据错误）；
- **趋势递增**（MySQL InnoDB 聚簇索引友好，避免随机 UUID 造成页分裂）；
- **高可用、低延迟**（不能成为系统瓶颈）；
- 最好携带**时间、业务、机器**等信息便于排查。

### 一、方案对比

| 方案 | 唯一性 | 有序性 | 性能 | 依赖 | 适用 |
| --- | --- | --- | --- | --- | --- |
| UUID | 极高概率唯一 | 完全无序 | 本地生成极快 | 无 | 日志/临时标识；不适合做聚簇索引 |
| DB 自增 | 单库唯一 | 严格递增 | 低（DB 压力） | 数据库 | 单机或分库时用不同步长 |
| 数据库号段（Leaf-segment） | 唯一 | 趋势递增 | 高（批量取号） | 数据库 | 订单、流水号主流方案 |
| Snowflake | 唯一（需管理 workerId） | 趋势递增 | 高（本地生成） | 无（或 ZK/Nacos 分配 workerId） | 大规模分布式系统 |
| Redis INCR | 唯一 | 递增 | 高 | Redis | 简单场景，注意持久化 |
| MongoDB ObjectId | 唯一 | 大致递增 | 高 | 无 | 文档数据库场景 |

### 二、Snowflake

64 位 long 结构（以 Twitter Snowflake 为例）：

```
 0 | 0000000000 0000000000 0000000000 0000000000 0 | 00000 | 00000 | 000000000000
符号位(1) |          时间戳(41)                    | 数据中心(5) | 机器(5) | 序列号(12)
```

- 41 位毫秒时间戳：可用约 69 年（以自定义 epoch 起点计算）；
- 10 位机器号：最多 1024 个节点；
- 12 位序列号：每毫秒每节点 4096 个 ID；
- 最高位固定 0，保证生成的是正数。

```java
public class Snowflake {
    private final long epoch = 1704067200000L;   // 自定义起始时间
    private final long workerIdBits = 5L;
    private final long sequenceBits = 12L;
    private final long maxWorkerId = -1L ^ (-1L << workerIdBits);
    private final long sequenceMask = -1L ^ (-1L << sequenceBits);

    private final long workerId;
    private long lastTimestamp = -1L;
    private long sequence = 0L;

    public synchronized long nextId() {
        long timestamp = System.currentTimeMillis();
        if (timestamp < lastTimestamp) {
            throw new IllegalStateException("时钟回拨，拒绝生成 ID");
        }
        if (timestamp == lastTimestamp) {
            sequence = (sequence + 1) & sequenceMask;
            if (sequence == 0) {
                timestamp = waitUntilNextMillis(lastTimestamp);  // 阻塞到下一毫秒
            }
        } else {
            sequence = 0L;
        }
        lastTimestamp = timestamp;
        return ((timestamp - epoch) << (workerIdBits + 5 + sequenceBits))
                | (workerId << (5 + sequenceBits))
                | sequence;
    }
}
```

关键问题：

- **workerId 必须全局唯一**：容器化扩容、IP 变化时容易冲突；用 Nacos/ZK/K8s StatefulSet 序号分配，或在数据库建一张机器表注册；
- **时钟回拨**：NTP 校时、虚拟机恢复可能导致时间倒退；轻微回拨可等待，严重回拨应拒绝服务并告警；
- **JS 精度丢失**：ID 是 64 位 long，前端 JavaScript 的安全整数只有 53 位；返回前端必须转**字符串**。

### 三、Leaf 号段模式

美团 Leaf 的号段模式：数据库表每次取出一段 ID（`max_id` 到 `max_id + step`），本地内存发号，用完再取。

```sql
CREATE TABLE leaf_alloc (
  biz_tag VARCHAR(128) PRIMARY KEY,
  max_id BIGINT NOT NULL,
  step INT NOT NULL,
  update_time TIMESTAMP NOT NULL
);
```

```sql
UPDATE leaf_alloc
   SET max_id = max_id + step, update_time = NOW()
 WHERE biz_tag = 'order' AND max_id <= #{currentMax};
```

- **双 Buffer 优化**：当前号段用到 10% 时就异步加载下一段，避免 DB 抖动时等业务；
- 优点：趋势递增、DB 压力极小（每 step 次才访问一次）、扩容方便；
- 缺点：服务重启会浪费当前号段剩余 ID（可接受）；ID 连续可推测，敏感场景要加混淆。

### 四、业务编号设计示例

订单号不一定要用纯 Snowflake，常见做法是**结构化拼接**：

```
[时间戳 14 位][用户分片基因 2 位][机器 2 位][序列号 6 位]
20261202151857 03 01 000123
```

- 时间前缀便于按时间分区/排序；
- 用户分片基因（见[分库分表](Interview/sharding.md)）让按订单号查询也能定位分片；
- 序列号保证同毫秒唯一；
- 对外展示可加业务前缀（`DD`），并对总长度做限制以便人工口述。

只要保证唯一，业务号可以**牺牲递增性**换取更多信息；数据库内部主键仍建议用趋势递增的 long。

### 五、常见踩坑

- **UUID 直接做主键**：InnoDB 聚簇索引随机插入，页分裂严重，写入性能随数据量急剧下降；用 UUID 时改为 `UUID_TO_BIN(uuid, true)` 或自定义有序 UUID。
- **Redis INCR 未开启持久化**：Redis 重启后计数从 0 开始，产生重复 ID；必须开启 AOF 且注意恢复后的水位。
- **Snowflake workerId 冲突**：两台机器同一毫秒生成相同 ID；分配机制必须可靠。
- **序列号溢出处理不当**：一毫秒内超过 4096 个 ID 时简单取模会从 0 重新开始，造成重复；必须阻塞到下一毫秒。
- **把 ID 当连续序号**：号段ID中间有空洞（服务重启、事务回滚），业务不能假设连续。
- **前端精度丢失**：JSON 序列化大 long 时为 number，超过 53 位自动截断；全局配置 Jackson 把 long 转 String 或单独字段标注 `@JsonSerialize(using = ToStringSerializer.class)`。

### 六、面试高频问法

1. **分布式 ID 有哪些生成方案？** UUID、DB 自增/号段、Snowflake、Redis INCR，各自在唯一性、有序性、性能和依赖上的取舍。
2. **Snowflake 的原理和问题？** 时间戳 + workerId + 序列号拼接；问题是 workerId 分配、时钟回拨、前端精度。
3. **为什么分布式 ID 要趋势递增？** MySQL InnoDB 聚簇索引按主键顺序写，随机主键会造成页分裂和随机 IO。
4. **Leaf 号段模式如何避免 DB 压力？** 一次取一段本地发号，双 buffer 提前异步加载下一段。
