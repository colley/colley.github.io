## 读写分离

绝大多数互联网应用是**读多写少**（典型 10:1 甚至更高）。主库承担写压力和强一致读，一台或多台从库承担大部分读请求，这是成本最低、见效最快的扩容手段之一。代价是要面对**复制延迟**和**故障切换**。

### 一、主从复制原理

MySQL 主从复制基于 binlog：

1. 主库把事务变更写入 binlog，按 `sync_binlog` 策略刷盘；
2. 从库 IO 线程连接主库，拉取 binlog 写入本地 relay log；
3. 从库 SQL 线程（8.0 支持多线程并行回放）重放 relay log，追上主库。

复制类型：

| 类型 | 数据安全性 | 性能 | 说明 |
| --- | --- | --- | --- |
| 异步复制 | 最低 | 最高 | 主库提交不等从库，宕机可能丢事务 |
| 半同步复制 | 较高 | 略低 | 至少一个从库收到 binlog 才返回（5.7+ 的 `rpl_semi_sync_master`） |
| 组复制 / InnoDB Cluster | 高 | 较低 | 多数派确认，自动选主，强一致场景 |

查看延迟：`SHOW SLAVE STATUS\G` 看 `Seconds_Behind_Master`（ coarse 指标），更可靠的是在主库写时间戳心跳表，从库读差值；GTID 模式下比较 `Executed_Gtid_Set` 更准确。

### 二、延迟从哪来

- 主库大事务（批量更新、DDL）产生巨大 binlog，从库回放慢；
- 从库单线程回放（老版本）或回放线程数少；
- 从库硬件配置低于主库、从库同时跑重型报表查询；
- 网络抖动、从库锁等待。

**应对思路**：

1. **写后读强制走主库**：用户改完资料立刻查看，走主库或会话级一致性读；可用 ThreadLocal 打标，本次请求后续查询都走主库（一个请求内保持"读己之写"）。
2. **关键读走主库，非关键读走从库**：余额、库存读主；列表、详情读从。
3. **延迟监控 + 自动摘除**：延迟超过阈值（如 5s）把该从库从读池摘掉。
4. **并行复制**：MySQL 8.0 开启 `slave_parallel_workers` / `binlog_transaction_dependency_tracking=WRITESET`。
5. 报表、导出类大查询走**专用从库**，与在线读隔离。

### 三、路由实现：动态数据源

最常见的做法是 Spring AOP + `AbstractRoutingDataSource`，在方法/类上用注解指定数据源。

```java
public class DataSourceContextHolder {
    private static final ThreadLocal<String> CONTEXT = new ThreadLocal<>();

    public static void set(String key) { CONTEXT.set(key); }
    public static String get() { return CONTEXT.get(); }
    public static void clear() { CONTEXT.remove(); }   // 必须清理，防止线程池串数据
}

public class RoutingDataSource extends AbstractRoutingDataSource {
    @Override
    protected Object determineCurrentLookupKey() {
        return DataSourceContextHolder.get();
    }
}
```

```java
@Target({ElementType.METHOD, ElementType.TYPE})
@Retention(RetentionPolicy.RUNTIME)
public @interface TargetDataSource {
    String value() default "slave";
}

@Aspect
@Component
public class DataSourceAspect {
    @Around("@annotation(targetDataSource)")
    public Object route(ProceedingJoinPoint pjp, TargetDataSource targetDataSource) throws Throwable {
        String previous = DataSourceContextHolder.get();
        DataSourceContextHolder.set(targetDataSource.value());
        try {
            return pjp.proceed();
        } finally {
            if (previous == null) {
                DataSourceContextHolder.clear();
            } else {
                DataSourceContextHolder.set(previous);
            }
        }
    }
}
```

```yaml
spring:
  datasource:
    dynamic:
      primary: master
      datasource:
        master:
          url: jdbc:mysql://192.168.56.200:3306/order?useUnicode=true
          username: app
          password: ${DB_PWD}
        slave:
          url: jdbc:mysql://192.168.56.201:3306/order?useUnicode=true
          username: app_ro
          password: ${DB_RO_PWD}
```

实际项目可以用 Baomidou 的 `dynamic-datasource-spring-boot-starter`（`@DS("slave")`），或者用 ShardingSphere-JDBC 的读写分离规则——后者还能与分库分表共用一套配置。

### 四、事务内的路由陷阱

**开启事务后，连接被绑定到事务上，后续注解切换数据源通常不生效**。典型错误：

```java
@Transactional
public void createOrder(OrderDTO dto) {
    orderMapper.insert(dto);              // master，正确
    loadLatestOrder(dto.getId());         // 标注了 @DS("slave")，但仍在 master 事务里
}
```

这正是"读己之写"的天然保障，但也意味着注解看起来失效。解决方式：

- 明确需要强制主库时，在事务内只读主库，不要指望切到从库；
- 确实需要读从库的操作，拆到另一个**不处于同一事务**的方法/服务中；
- 用 `Propagation.REQUIRES_NEW` 开启新事务时，注意它仍可能被路由到主库。

### 五、故障切换

| 场景 | 处理 |
| --- | --- |
| 从库宕机 | 健康检查摘除读流量，其余从库承接；读池为空时可临时降级读主库（要评估主库压力） |
| 主库宕机 | 提升从库为新主（MHA / Orchestrator / InnoDB Cluster），修改 DNS/VIP，其余从库重新 change master |
| 连接池仍指向旧主 | 使用支持动态刷新的连接池（Druid/HikariCP 重建），或注册中心下发新地址 |

切换后要检查：自增主键冲突（用不同 `auto_increment_increment/offset` 或分布式 ID）、binlog 位点、残留旧主写入（脑裂）——详见[分布式锁](Interview/distributed-lock.md)中关于 fencing token 的讨论。

### 六、常见踩坑

- **从库账号有写权限**：应用程序误写从库导致数据不一致；从库账号只读。
- **所有读都走从库**：延迟导致用户改完看不到结果，投诉比性能问题更严重。
- **事务里混用多数据源**：检查注解生效时机，必要时打印当前数据源日志排查。
- **ThreadLocal 未清理**：线程池复用导致请求 A 的数据源标记串到请求 B，出现"偶发读到旧数据"。
- **延迟监控缺失**：等用户发现数据不对才排查延迟。

### 七、面试高频问法

1. **主从复制延迟怎么处理？** 关键读走主库、写后读会话打标、监控延迟自动摘从库、减少大事务、开启并行复制。
2. **读写分离和分库分表的区别？** 读写分离是同一份数据的多副本分流，不解决单机容量瓶颈；分库分表是把数据切开存，解决容量和写压力，复杂度高得多。
3. **事务中切数据源为什么不生效？** Spring 事务把 Connection 绑定到线程，AOP 切的是数据源 key，已经拿到的连接不会变；这是设计上的保护，避免事务内部读到不同库的数据。
4. **主库挂了如何保证不丢数据？** 半同步/组复制 + 多副本 + 可靠选主；异步复制无法保证，RPO 不为零。
