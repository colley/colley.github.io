## 可观测性（日志 / 指标 / 链路追踪）

微服务出问题后，"看哪台机器、哪个接口、哪一行 SQL"比单体难得多。可观测性通过三类数据回答这个问题：

| 支柱 | 回答的问题 | 典型工具 |
| --- | --- | --- |
| Metrics（指标） | 系统是否异常、趋势如何 | Prometheus + Grafana、Micrometer |
| Tracing（链路） | 一次请求在哪个服务/哪一步慢或失败 | SkyWalking、Jaeger、OpenTelemetry |
| Logging（日志） | 具体上下文和错误堆栈是什么 | ELK、Loki、日志平台 |

三者用同一个 **TraceId** 关联，才能从告警一路钻取到具体日志行。

### 一、指标（Metrics）

#### 1. 四种类型

| 类型 | 含义 | 例子 |
| --- | --- | --- |
| Counter | 单调递增计数 | 请求总数、错误数 |
| Gauge | 可增可减的瞬时值 | 队列长度、线程数、内存使用 |
| Histogram | 分桶统计分布 | 接口耗时 P50/P95/P99 |
| Summary | 客户端计算分位数 | 较少用，聚合不如 Histogram 灵活 |

#### 2. 黄金信号（Google SRE）

- **延迟**：成功和失败请求的耗时分别统计；
- **流量**：QPS/TPS；
- **错误**：错误率、异常类型；
- **饱和度**：CPU、内存、连接池、线程池队列等资源水位。

#### 3. Spring Boot 接入

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
  metrics:
    tags:
      application: ${spring.application.name}
```

Prometheus 抓取配置：

```yaml
scrape_configs:
  - job_name: 'order-service'
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
    consul_sd_configs:            # 或 nacos_sd / kubernetes_sd
      - server: '192.168.56.200:8500'
```

告警规则示例：

```yaml
- alert: HighErrorRate
  expr: |
    sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
    / sum(rate(http_server_requests_seconds_count[5m])) > 0.05
  for: 3m
  labels: { severity: warning }
  annotations:
    summary: "{{ $labels.application }} 5xx 错误率超过 5%"
```

**指标基数爆炸**是最常见的坑：把 userId、orderId、完整 URL 当 label，会产生几十万时间序列，直接压垮 Prometheus。label 值必须是有限枚举（接口模板 `/api/order/{id}` 而不是真实路径）。

### 二、链路追踪（Tracing）

一次请求经过网关 → 订单服务 → 库存服务 → DB，链路追踪把它们串成一棵 Span 树：

```
TraceId: 4bf92f3577b34da6a3ce929d0e0e4736
└─ Span: GET /api/order/create        (120ms)
   ├─ Span: Feign inventory/deduct    (85ms)
   │  └─ Span: SQL UPDATE inventory   (72ms)
   └─ Span: Redis SET order:xxx       (3ms)
```

标准：

- **W3C TraceContext**：`traceparent` 头携带 trace-id / span-id / flags；
- **B3**：Zipkin 系（SkyWalking 有自己的 v3 头），多语言互通要注意统一。

接入方式：

| 方式 | 说明 | 优点 | 缺点 |
| --- | --- | --- | --- |
| SDK 埋点 | 代码里手动创建 Span | 精细控制 | 侵入代码 |
| Java Agent | `-javaagent:opentelemetry-javaagent.jar` | 零代码，自动插桩 Spring/JDBC/Feign/Redis | 版本兼容要验证 |
| 框架集成 | SkyWalking Agent / Spring Cloud Sleuth | 与生态集成好 | Sleuth 已进入维护模式 |

```bash
java -javaagent:/opt/otel/opentelemetry-javaagent.jar \
     -Dotel.service.name=order-service \
     -Dotel.exporter.otlp.endpoint=http://192.168.56.200:4317 \
     -jar order-service.jar
```

链路数据要能覆盖：HTTP 入口、Feign/RPC、SQL、Redis、MQ 生产/消费、线程池异步任务。MQ 和线程池是 TraceId 丢失的高发点——要在消息头里透传 trace context，在线程池提交时用 `TaskDecorator` / `ContextTaskDecorator` 复制 MDC 与上下文。

### 三、日志（Logging）

结构化日志（JSON）便于检索与聚合：

```java
log.info("order created, orderId={}, userId={}, cost={}ms", orderId, userId, cost);
```

配合 Logback MDC 注入 traceId：

```xml
<pattern>%d{yyyy-MM-dd HH:mm:ss.SSS} [%thread] [%X{traceId:-}] %-5level %logger{36} - %msg%n</pattern>
```

实践要点：

- **级别规范**：ERROR 只用于需要人工介入的异常，业务分支用 WARN/INFO；全库 INFO 日志会拖慢系统；
- **采样**：高并发接口全量打印 DEBUG/INFO 会造成 IO 瓶颈；对成功请求采样，错误请求全量；
- **脱敏**：手机号、身份证、token、银行卡号必须脱敏后再打印；
- **异步 Appender**：避免日志 IO 阻塞业务线程，但要设置队列满时的丢弃策略；
- **保留期**：按合规要求设置，日志平台冷存归档。

### 四、从告警到根因的排障路径

1. **告警**：Prometheus 发现 P99 延迟升高 / 错误率超阈值；
2. **指标定位**：按服务、接口、实例维度下钻，确认是单点还是全局、是延迟还是错误；
3. **链路定位**：找耗时最长的 Span 和失败 Span，确认瓶颈在 DB、下游还是本地计算；
4. **日志确认**：用 TraceId 查全链路日志，看具体异常堆栈、参数和 SQL；
5. **修复验证**：修复后观察同指标回落，必要时调整告警阈值。

这套路径的前提是三套系统里**同一个 TraceId 都能查到**，且服务名、实例名一致。

### 五、SLO 与告警设计

- **SLI**：衡量服务质量的指标（请求成功率、P99 延迟）；
- **SLO**：目标值（成功率 ≥ 99.9%，P99 ≤ 500ms）；
- **错误预算**：允许不达标的额度，用完则冻结发布、优先稳定性。

告警原则：

- 按**用户影响**告警，而不是按单机 CPU 单点抖动告警；
- 有明确处理动作才告警，"看着玩"的指标放仪表盘；
- 分级：P1 电话、P2 IM、P3 工单；
- 抑制与收敛：同一根因衍生的告警合并，避免告警风暴导致麻木。

### 六、常见踩坑

- **TraceId 跨线程丢失**：`@Async`、自定义线程池、CompletableFuture 中 MDC 不传递；用装饰器统一复制。
- **MQ 消费端链路断裂**：生产者把 trace context 写入消息头，消费者恢复后再创建 Span。
- **高基数指标**：label 用 userId/订单号，Prometheus 内存暴涨；改用有限枚举 + 日志/链路查明细。
- **只监控应用不监控依赖**：DB 连接池、Redis、MQ 积压、线程池队列才是故障的常见源头。
- **没有健康检查分级**：`/actuator/health` 包含太多外部依赖，导致 K8s 因某个非核心依赖抖动反复重启 Pod；区分 liveness 与 readiness。
- **告警阈值固定不变**：业务量翻倍后原阈值全部误报；用相对值（同比/环比）配合绝对值。

### 七、面试高频问法

1. **可观测性三大支柱？** Metrics、Tracing、Logging，通过 TraceId 关联，分别回答"是否异常、哪里慢/失败、具体上下文"。
2. **如何排查微服务接口变慢？** 看指标确定范围 → 链路找慢 Span → 日志看细节 → 结合依赖监控确认根因。
3. **OpenTelemetry 是什么？** 统一的遥测数据采集规范与 SDK/Agent，可把 traces/metrics/logs 导出到不同后端，避免厂商锁定。
4. **如何避免告警风暴？** 按用户影响定义告警、设置 for 持续时间、收敛同源告警、分级通知、定期清理无效规则。
