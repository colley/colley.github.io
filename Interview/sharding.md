## 分库分表

单表数据量上千万后，B+ 树索引变深、DDL 耗时、锁竞争加剧、连接数吃紧，靠加索引和读缓存已无法解决**写压力和数据容量**问题。分库分表是把数据按规则分散到多个库/表中，让每个库表维持可控规模。它带来的复杂度也很高：**跨库 join、排序分页、分布式事务、全局唯一 ID、扩容迁移**，一个都不能回避。

### 一、拆分方式

| 方式 | 做法 | 适用 |
| --- | --- | --- |
| 垂直分表 | 把宽表按列拆成主表 + 扩展表 | 字段多、冷热字段分离 |
| 垂直分库 | 按业务域拆库（订单库、用户库） | 业务边界清晰，解耦优先 |
| 水平分表 | 同一库内按规则拆多张表 | 单库连接够用、单表过大 |
| 水平分库分表 | 分散到多个库的多个表 | 数据量和写入压力都大 |

优先顺序：**业务垂直拆分 → 读写分离 → 水平拆分**。能不水平拆就不拆，水平拆分之后很多 SQL 能力会受限。

### 二、分片键与分片算法

**分片键（sharding key）**决定了数据落在哪个分片，是最关键的设计决策：

- 选**查询最频繁**的字段（订单表用 `user_id` 或 `order_id`）；
- 尽量保证数据均匀分布，避免热点；
- 尽量让高频查询都带上分片键，否则会**全库路由**（广播查询），性能反而更差。

| 算法 | 例子 | 优点 | 缺点 |
| --- | --- | --- | --- |
| 取模 | `user_id % 16` | 分布均匀 | 扩容要迁移大量数据 |
| 范围 | 按日期/ID 区间 | 扩容简单，范围查询友好 | 容易热点（新数据集中） |
| 一致性 Hash | 虚拟节点 + Hash 环 | 扩容只迁移少量数据 | 实现复杂，分布不如取模均匀 |
| 基因法 | 订单号末尾嵌入用户分片基因 | 按订单号和按用户都能路由 | 需要提前设计 ID 生成规则 |

订单系统常用"**用户 ID 取模分片 + 订单号携带用户基因**"：生成订单号时把 `user_id % 16` 的低 4 位写进订单号，这样两个查询维度都能直接定位分片。

### 三、ShardingSphere 实践

ShardingSphere 有两种形态：

- **JDBC（ShardingSphere-JDBC）**：客户端嵌入式，应用直连多个数据库，性能高、无额外网络跳转，适合 Java 应用；
- **Proxy**：独立代理服务，对应用透明，支持多语言，但有网络开销和单点风险。

```yaml
# shardingsphere-jdbc 5.x 配置示例
spring:
  shardingsphere:
    datasource:
      names: ds0,ds1
      ds0:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.56.200:3306/order_db_0
      ds1:
        type: com.zaxxer.hikari.HikariDataSource
        driver-class-name: com.mysql.cj.jdbc.Driver
        jdbc-url: jdbc:mysql://192.168.56.201:3306/order_db_1
    rules:
      sharding:
        tables:
          t_order:
            actual-data-nodes: ds$->{0..1}.t_order_$->{0..7}
            database-strategy:
              standard:
                sharding-column: user_id
                sharding-algorithm-name: db-inline
            table-strategy:
              standard:
                sharding-column: order_id
                sharding-algorithm-name: table-inline
        sharding-algorithms:
          db-inline:
            type: INLINE
            props:
              algorithm-expression: ds$->{user_id % 2}
          table-inline:
            type: INLINE
            props:
              algorithm-expression: t_order_$->{order_id % 8}
    props:
      sql-show: true
```

SQL 必须带上分片键才能命中单分片：

```sql
-- 走单分片
SELECT * FROM t_order WHERE user_id = 1001 AND order_id = 90001;
-- 全路由：广播到 16 个表，再归并结果
SELECT * FROM t_order WHERE status = 'PAID';
```

### 四、跨库查询的四个难题

**1. 分页排序**

`ORDER BY create_time LIMIT 10000, 10` 会被改写为每个分片各取 10010 条，在内存归并后丢弃前 10000 条——分片越多越慢。

优化：
- 强制带分片键，把排序限定在单分片内；
- 用"上次最大 ID / 时间"游标分页代替深分页：`WHERE id > lastId ORDER BY id LIMIT 10`；
- 复杂搜索交给 Elasticsearch，DB 只存写入和按主键查询。

**2. Join**

- **绑定表**：分片键和分片规则相同的表（如 `t_order` 与 `t_order_item` 都按 `order_id` 分片），配置后可在分片内 join；
- **广播表**：字典、配置等小表在每个分片存一份；
- **字段冗余**：订单表冗余商品名称，避免 join；
- 大表之间 join 尽量在业务层分批组装，或走数仓/ES。

**3. 分布式事务**

跨分片写同一业务操作（下单扣库存）会变成分布式事务。优先通过设计规避（同分片、最终一致消息）；必须强一致时用 Seata，见[分布式事务](Interview/distributed-transaction.md)。

**4. 全局唯一主键**

分库后数据库自增 ID 会冲突，必须用分布式 ID，见[分布式 ID](Interview/distributed-id.md)。ShardingSphere 内置 Snowflake 算法配置：

```yaml
        key-generators:
          snowflake:
            type: SNOWFLAKE
            props:
              worker-id: 1
```

> Snowflake 必须保证每个节点 `worker-id` 唯一，且注意时钟回拨；容器化部署时要通过启动参数或 ZooKeeper/Nacos 分配 workerId。

### 五、扩容迁移

取模分片从 2 库扩到 4 库，`user_id % 4` 会让约一半数据需要搬迁。稳妥流程：

1. **双写**：新库上线，应用同时写新旧两套分片规则（可借 ShardingSphere 的影子库/双写配置或 MQ 订阅）；
2. **存量迁移**：离线任务按分片键范围迁移历史数据，记录进度；
3. **一致性校验**：按分片抽样比对行数与关键字段 checksum；
4. **灰度读**：先小流量读新库，对比结果一致后逐步放量；
5. **停写切换**：低峰期短暂停止写入，追平增量，切换配置，保留旧库一段时间回滚。

范围分片（按时间/ID 区间）扩容只需新增分片，不需要搬迁历史数据，代价是可能出现写入热点——这是"均匀"与"可扩展"之间的取舍。

### 六、常见踩坑

- **分片键没进 SQL**：全路由压垮所有分片；开发阶段打开 `sql-show` 强校验。
- **分片键更新**：`UPDATE user_id = ?` 会导致数据跨分片移动，ShardingSphere 默认禁止或有严格限制；设计上把分片键设为不可变。
- **唯一索引失效**：`UNIQUE(order_no)` 只保证单表内唯一，必须靠全局 ID 或独立的全局唯一索引表。
- **聚合函数结果不准**：`COUNT(DISTINCT)`、`AVG` 在各分片执行后归并可能不准，需要改写算法。
- **深分页**：分片数越多越慢，必须在接口层限制页码或使用游标。
- **事务与连接池放大**：逻辑 SQL 被拆成 N 条物理 SQL，连接池大小要按分片数重新评估。

### 七、面试高频问法

1. **分片键怎么选？** 高频查询字段、分布均匀、值不可变、尽量让主要查询都能带上它。
2. **分库分表后如何处理排序分页？** 带分片键缩小范围、游标分页、ES 兜底复杂查询、避免深分页。
3. **扩容怎么迁移数据？** 双写 + 存量迁移 + 校验 + 灰度读 + 停写切换；范围分片可减少迁移。
4. **分库分表引入了哪些新问题？** 分布式 ID、跨库 join 与分页、分布式事务、扩容迁移、运维复杂度。
