## 熔断

熔断借鉴电网保险丝：当某个下游服务错误率过高时，**主动切断调用**，让请求快速失败或走兜底，避免调用方线程被长时间阻塞而耗尽——这是防止服务雪崩的核心手段。

### 一、三个概念先分清

| 概念 | 触发原因 | 作用位置 | 典型手段 |
| --- | --- | --- | --- |
| 限流 | 流量超过容量 | 自身入口 | 令牌桶、滑动窗口 |
| 熔断 | 下游持续失败/超时 | 调用下游的位置 | 状态机 + 快速失败 |
| 降级 | 整体资源紧张/依赖故障 | 功能或链路层面 | 关功能、返回兜底值 |

一句话：**限流管"进来多少"，熔断管"要不要调出去"，降级管"调不通时给什么"**。详见[限流](Interview/rate-limit.md)与[降级](Interview/degradation.md)。

### 二、熔断状态机

```
        ┌────────── 失败率达标 ──────────┐
        ▼                                │
  CLOSED（正常调用） ──────> OPEN（断开，直接走 fallback）
        ▲                                │
        └──── 探测失败 ────── HALF_OPEN（放行少量请求探测）
                                  │
                                  └── 探测成功 → CLOSED
```

- **CLOSED**：正常调用，滑动窗口统计成功/失败/慢调用；
- **OPEN**：达到阈值后断开，所有调用立即失败（或走 fallback），持续一段 `waitDuration`；
- **HALF_OPEN**：等待时间过后放行少量请求；成功则恢复 CLOSED，失败则重新 OPEN 并延长等待时间。

**触发策略**（Resilience4j / Sentinel 都支持）：

| 策略 | 判据 | 适用 |
| --- | --- | --- |
| 慢调用比例 | 响应时间 > 阈值的请求占比 | 下游变慢比报错更常见 |
| 异常比例 | 异常数 / 总请求数 | 业务异常明确的场景 |
| 异常数 | 窗口内异常绝对数量 | 低流量接口 |

必须配置**最小请求数**（如 20），否则低流量下 1 次失败就熔断（100% 错误率），会造成误熔断。

### 三、Resilience4j 实践

```java
// 1. 定义熔断器和舱壁
CircuitBreakerConfig cbConfig = CircuitBreakerConfig.custom()
        .failureRateThreshold(50)                       // 失败率 50% 熔断
        .slowCallRateThreshold(50)
        .slowCallDurationThreshold(Duration.ofSeconds(2))
        .minimumNumberOfCalls(20)                       // 最少 20 次调用才统计
        .waitDurationInOpenState(Duration.ofSeconds(10))
        .permittedNumberOfCallsInHalfOpenState(5)
        .slidingWindowType(SlidingWindowType.COUNT_BASED)
        .slidingWindowSize(100)
        .build();

CircuitBreakerRegistry registry = CircuitBreakerRegistry.of(cbConfig);
CircuitBreaker cb = registry.circuitBreaker("inventory-service");

// 2. 舱壁隔离：限制并发调用数，避免下游拖垮自己
Bulkhead bulkhead = Bulkhead.of("inventory", BulkheadConfig.custom()
        .maxConcurrentCalls(20)
        .maxWaitDuration(Duration.ofMillis(500))
        .build());

// 3. 超时
TimeLimiter timeLimiter = TimeLimiter.of(Duration.ofSeconds(3));

// 4. 组合使用
Supplier<Result<InventoryVO>> supplier = CircuitBreaker.decorateSupplier(cb,
        () -> inventoryClient.getInventory(skuId));

Result<InventoryVO> result = Try.ofSupplier(SupplierUtils.decorateSupplier(
                supplier, bulkhead, timeLimiter))
        .recover(Throwables -> Result.fail("库存服务暂不可用"))
        .get();
```

Spring Boot 项目可以用 `resilience4j-spring-boot2` 的注解 `@CircuitBreaker`、`@Bulkhead`、`@TimeLimiter`、`@Retry`，注意注解顺序：**Retry 在最外层，CircuitBreaker 在 Retry 内层，TimeLimiter/Bulkhead 在最内层**，否则重试会绕过熔断统计。

### 四、Sentinel 熔断规则

```java
@SentinelResource(value = "getInventory",
        blockHandler = "getInventoryBlockHandler",
        fallback = "getInventoryFallback")
public Result<InventoryVO> getInventory(Long skuId) {
    return inventoryClient.getInventory(skuId);
}

public Result<InventoryVO> getInventoryBlockHandler(Long skuId, BlockException e) {
    return Result.fail(429, "访问过于频繁或已被熔断");
}
```

规则示例（持久化到 Nacos）：

```json
[{
  "resource": "getInventory",
  "grade": 0,
  "count": 50,
  "timeWindow": 10,
  "minRequestAmount": 20,
  "statIntervalMs": 10000,
  "slowRatioThreshold": 0.5,
  "maxRt": 2000
}]
```

`grade=0` 表示慢调用比例，`grade=1` 异常比例，`grade=2` 异常数。

### 五、Feign 集成熔断

```java
@FeignClient(name = "inventory-service",
        fallbackFactory = InventoryFallbackFactory.class)
public interface InventoryClient {
    @GetMapping("/api/inventory/{skuId}")
    Result<InventoryVO> getInventory(@PathVariable("skuId") Long skuId);
}

@Component
public class InventoryFallbackFactory implements FallbackFactory<InventoryClient> {
    @Override
    public InventoryClient create(Throwable cause) {
        return skuId -> {
            log.warn("inventory fallback, skuId={}", skuId, cause);
            return Result.fail("库存服务暂不可用");
        };
    }
}
```

用 `fallbackFactory` 而不是 `fallback` 的好处是能拿到异常原因，便于区分"下游故障"和"参数错误"。

### 六、设计要点

1. **熔断粒度**：按**下游服务**或**具体接口**熔断，不要整个应用一个熔断器；粒度太粗会导致无关功能一起被切。
2. **哪些异常计入**：业务异常（如"库存不足"）不应计入失败率，需要自定义异常忽略列表；否则正常业务拒绝也会触发熔断。
3. **fallback 必须简单**：不要再次远程调用、不要访问同一个可能故障的下游；最好是返回缓存、默认值或明确错误。
4. **超时先于熔断**：没有超时的调用会一直挂住线程，熔断器来不及统计就已经被拖垮；必须设置连接/读取超时。
5. **半开阶段的恢复风暴**：大量实例同时从 OPEN 转 HALF_OPEN，同时放量可能再次打垮刚恢复的下游；可以引入随机抖动分散探测时间。
6. **可观测**：熔断打开/关闭事件必须打日志、上报指标并告警，长期 OPEN 说明下游真的有问题，不能静默兜底。

### 七、常见踩坑

- **fallback 自己也抛异常**：熔断失效且异常被放大；fallback 内部要 try-catch 兜底。
- **重试放在熔断外层**：重试会重新触发熔断统计，导致故障期间调用量翻倍；Retry 要在 CircuitBreaker 外层但配合熔断快速失败（统计上要理解每一层的作用）。
- **把熔断当错误处理**：熔断应针对"不可控依赖"，本应用的参数校验失败不应触发熔断。
- **没有监控**：用户一直看到兜底文案，开发却不知道熔断已经打开数小时。
- **半开放行过多**：`permittedNumberOfCallsInHalfOpenState` 太大，刚恢复又被打挂。

### 八、面试高频问法

1. **熔断的原理？** 统计窗口内的失败率/慢调用率，达标后 OPEN 快速失败，等待期后 HALF_OPEN 小流量探测，成功恢复、失败重开。
2. **熔断和降级的区别？** 熔断是自动的故障隔离机制；降级是主动或被动关闭非核心功能、返回兜底，范围更广。
3. **如何防止雪崩？** 超时 + 熔断 + 舱壁隔离 + 限流 + 降级，配合监控告警。
4. **熔断器打开后流量怎么处理？** 快速失败返回明确错误或兜底数据，不能继续堆积请求；同时后台探测下游恢复情况。
