## 限流

限流的目的是**保护自己不被流量打死**：超出系统承载能力的请求，直接拒绝、排队或降级，而不是让所有请求一起变慢甚至雪崩。限流通常放在网关或服务的入口处，配合[熔断](Interview/circuit-breaker.md)和[降级](Interview/degradation.md)构成完整的防护体系。

### 一、常见指标

| 指标 | 含义 | 适用 |
| --- | --- | --- |
| QPS | 每秒查询数 | 读接口 |
| TPS | 每秒事务数 | 写接口 |
| 并发数 | 同时处理的请求数 | 慢接口、线程池保护 |
| 连接数 | 数据库连接池等资源 | 保护下游资源 |

### 二、四种基础算法

#### 1. 固定窗口计数

每分钟/每秒一个计数器，超过阈值拒绝，窗口边界清零。

- 优点：实现最简单，内存占用小；
- 缺点：临界点问题——在窗口末尾和下一个窗口开头各涌入一倍流量，实际 2 倍阈值。

#### 2. 滑动窗口计数

把窗口切细（如 1 分钟切成 60 个 1 秒小格），统计最近 N 个小格总和。

- 优点：解决临界点突刺，精度可控；
- 缺点：格子越细内存越大；仍是"计数"，无法平滑突发。

#### 3. 漏桶（Leaky Bucket）

请求像水一样注入桶，桶以固定速率漏水，桶满则拒绝。

- 优点：**输出速率绝对恒定**，保护下游；
- 缺点：无法应对合理的短时突发（比如用户批量操作）。

#### 4. 令牌桶（Token Bucket）

桶以固定速率生成令牌，请求消耗一个令牌才能通过；桶有容量上限，允许一定程度的突发。

- 优点：兼顾平均速率和突发；是工程中最常用的算法（Guava RateLimiter、Redis 限流、Sentinel 都基于此思想）；
- 缺点：实现比固定窗口复杂。

| 算法 | 突发处理 | 实现难度 | 典型场景 |
| --- | --- | --- | --- |
| 固定窗口 | 差（临界 2 倍） | 低 | 粗粒度 IP 限流 |
| 滑动窗口 | 一般 | 中 | API 网关分钟级限流 |
| 漏桶 | 不允许 | 中 | 严格恒定速率调用第三方 |
| 令牌桶 | 允许有上限突发 | 中 | 通用业务接口限流 |

### 三、单机限流

```java
// Guava：平滑突发限流，每秒 10 个 permit
RateLimiter limiter = RateLimiter.create(10.0);

public void handleRequest() {
    if (!limiter.tryAcquire(1, 500, TimeUnit.MILLISECONDS)) {
        throw new TooManyRequestsException();
    }
    doBusiness();
}
```

`RateLimiter.create(double permitsPerSecond)` 是平滑突发模式；`create(double, Duration warmupPeriod)` 支持预热，适合冷启动流量（避免刚启动就被打满）。

单机限流只保护当前 JVM 实例：集群有 10 个实例，配置时要把阈值除以实例数，且扩缩容时要动态调整——这是单机限流最大的痛点。

### 四、分布式限流（Redis + Lua）

核心是把"读计数 + 判断 + 写计数"做成**原子操作**：

```lua
-- rate_limit.lua：滑动窗口限流
-- KEYS[1]=key, ARGV[1]=窗口毫秒, ARGV[2]=阈值, ARGV[3]=当前时间戳(ms)
local key = KEYS[1]
local window = tonumber(ARGV[1])
local limit = tonumber(ARGV[2])
local now = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)
local count = redis.call('ZCARD', key)
if count >= limit then
    return 0
end
redis.call('ZADD', key, now, now .. '-' .. math.random(1000000))
redis.call('PEXPIRE', key, window)
return 1
```

```java
public boolean tryAcquire(String key, int windowMs, int limit) {
    Long allowed = redisTemplate.execute(
        new DefaultRedisScript<>(LUA_SCRIPT, Long.class),
        Collections.singletonList("rate:" + key),
        String.valueOf(windowMs), String.valueOf(limit),
        String.valueOf(System.currentTimeMillis()));
    return Long.valueOf(1L).equals(allowed);
}
```

要点：

- Lua 在 Redis 中原子执行，避免 `INCR` + `EXPIRE` 非原子导致的 key 永不过期；
- ZSet 会保存每个请求的时间戳，**高 QPS 下内存开销大**，超大流量场景改用令牌桶 Lua（只存令牌数和上次填充时间）；
- 单 Redis 节点有瓶颈：可按用户 ID 哈希到多个 Redis 分片，或采用本地令牌桶 + 中心下发配额的两级方案。

Redisson 已封装 `RLimiter` / `RRateLimiter`（令牌桶），直接使用更省事：

```java
RRateLimiter limiter = redissonClient.getRateLimiter("api:order:create");
limiter.trySetRate(RateType.OVERALL, 100, 1, RateIntervalUnit.SECONDS);
if (limiter.tryAcquire()) {
    doBusiness();
}
```

### 五、Sentinel 限流

Sentinel 是 Spring Cloud Alibaba 体系的主流选择，支持 QPS/线程数、调用关系限流、热点参数限流、集群限流。

```java
@SentinelResource(value = "createOrder",
        blockHandler = "createOrderBlockHandler",
        fallback = "createOrderFallback")
public Result<Long> createOrder(OrderDTO dto) {
    return orderService.create(dto);
}

// 被限流时走这里（BlockException）
public Result<Long> createOrderBlockHandler(OrderDTO dto, BlockException e) {
    return Result.fail(429, "系统繁忙，请稍后再试");
}

// 业务异常时走这里
public Result<Long> createOrderFallback(OrderDTO dto, Throwable e) {
    return Result.fail(500, "下单失败，请重试");
}
```

```yaml
spring:
  cloud:
    sentinel:
      transport:
        dashboard: 192.168.56.200:8080
      datasource:
        flow:
          nacos:
            server-addr: 192.168.56.200:8848
            data-id: order-sentinel-flow
            group-id: DEFAULT_GROUP
            rule-type: flow
```

规则要持久化到 Nacos/Apollo，否则 Sentinel 控制台重启后规则丢失。`blockHandler` 的方法签名必须与原方法一致并多一个 `BlockException` 参数，否则运行时报找不到方法。

### 六、网关限流

Spring Cloud Gateway 内置 `RequestRateLimiterGatewayFilterFactory`，基于 Redis 令牌桶：

```yaml
spring:
  cloud:
    gateway:
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/order/**
          filters:
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 100   # 每秒补充令牌数
                redis-rate-limiter.burstCapacity: 200   # 桶容量
                key-resolver: "#{@ipKeyResolver}"
```

网关限流的优点是**在流量进入业务系统前拦截**，缺点是粒度较粗，无法感知业务参数。实际做法是网关做粗粒度总限流，服务内再做细粒度/热点参数限流。

### 七、限流后的返回

- HTTP 429 Too Many Requests + `Retry-After` 头；
- 对前端友好的明确文案（"当前排队人数较多"），而不是通用 500；
- 关键接口可返回排队中并异步处理，而不是硬拒绝。

### 八、常见踩坑

- **Redis `INCR` + `EXPIRE` 分两步**：进程在两步之间崩溃导致 key 永不过期，接口被永久限流；用 Lua 或 `SET EX NX`。
- **限流阈值拍脑袋**：用压测得出单机容量，按"日常峰值 × 冗余系数"设置，并留监控持续调整。
- **限流粒度过粗**：全局一个阈值会让大客户挤死小客户；按用户/租户/ip 维度限流。
- **只限流不降级**：被拒绝的请求直接失败，体验差；配合排队、兜底结果。
- **本机时间参与限流**：多机时钟不一致造成配额偏差；以 Redis 服务器时间或 `TIME` 命令为准。

### 九、面试高频问法

1. **限流算法有哪些，区别是什么？** 固定窗口/滑动窗口/漏桶/令牌桶；漏桶恒定输出，令牌桶允许可控突发。
2. **分布式限流怎么保证原子性？** Redis Lua 脚本，或 Redisson 封装的令牌桶，避免多命令竞态。
3. **限流和熔断的区别？** 限流控制**入口流量**保护自身；熔断是下游故障时**切断调用**防止雪崩，详见[熔断](Interview/circuit-breaker.md)。
4. **限流阈值如何确定？** 压测得到容量拐点，按峰值流量×安全系数设置，并结合监控动态调优。
