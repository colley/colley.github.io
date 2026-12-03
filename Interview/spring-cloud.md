## Spring Cloud 微服务架构

微服务并不是把系统拆得越碎越好，而是围绕业务能力建立一组**可独立开发、独立部署、独立扩容**的小服务。服务之间通过网络调用，因此必须显式处理注册发现、配置管理、容错、可观测等问题——这些正是 Spring Cloud 要解决的。

### 一、服务拆分的判断标准

| 判断维度 | 适合拆分 | 不适合拆分 |
| --- | --- | --- |
| 业务边界 | 有明确限界上下文（订单、库存、支付） | 只是同一流程的不同步骤 |
| 数据归属 | 各服务独占自己的库表 | 多个"服务"频繁 join 同一批表 |
| 变更节奏 | 发布频率、扩容诉求差异大 | 总是一起发布、一起扩容 |
| 团队结构 | 不同团队负责，可独立交付 | 同一小组维护，沟通成本高于收益 |

经验做法：先按 DDD 限界上下文划出候选边界，再用"数据是否独占"做二次校验。**共享数据库是最常见的伪微服务**，它把数据库变成了新的单体，还引入了网络调用的额外复杂度。

### 二、版本选型（Spring Boot 2.7 环境）

Spring Cloud 与 Spring Boot 有严格的版本对应关系，选错版本会直接启动失败：

| Spring Boot | Spring Cloud | Spring Cloud Alibaba | 说明 |
| --- | --- | --- | --- |
| 2.6.x / 2.7.x | 2021.0.x（Jubilee） | 2021.0.5.0 | 老项目主流组合，Netflix 组件已移除 |
| 3.0.x / 3.2.x | 2022.0.x / 2023.0.x | 2022.0.0.0 / 2023.0.1.0 | 需要 JDK 17 |
| 3.3.x / 3.4.x | 2024.0.x | 2023.0.1.0+ | 新项目起点 |

> Boot 2.7 项目不要用 Spring Cloud 2022+，它要求 Boot 3.x；也不要再用 `spring-cloud-starter-netflix-eureka` 的新版本，Netflix 套件已从 2020.0 起逐步移除。

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.cloud</groupId>
            <artifactId>spring-cloud-dependencies</artifactId>
            <version>2021.0.5</version>
            <type>pom</type><scope>import</scope>
        </dependency>
        <dependency>
            <groupId>com.alibaba.cloud</groupId>
            <artifactId>spring-cloud-alibaba-dependencies</artifactId>
            <version>2021.0.5.0</version>
            <type>pom</type><scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 三、核心能力地图

| 能力 | 组件选型 | 关键点 |
| --- | --- | --- |
| 服务注册发现 | Nacos / Consul / Eureka / K8s Service | AP 还是 CP；实例健康检查方式 |
| 配置中心 | Nacos Config / Apollo / Spring Cloud Config | 配置隔离（namespace/group/dataId）、刷新时机 |
| 服务调用 | OpenFeign / RestTemplate / Dubbo | 超时、重试、Header 传递、连接池 |
| 客户端负载均衡 | Spring Cloud LoadBalancer | Ribbon 已停止维护，默认轮询 |
| 网关 | Spring Cloud Gateway | 断言/过滤器、限流、灰度、鉴权前置 |
| 容错 | Sentinel / Resilience4j | 限流、熔断、降级、舱壁隔离 |
| 分布式事务 | Seata | AT/TCC/SAGA/XA 模式取舍 |
| 链路追踪 | SkyWalking / OpenTelemetry | TraceId 透传，见[可观测性](Interview/observability.md) |

### 四、最小可用工程

#### 1. 注册中心 + 配置中心（Nacos）

```yaml
# bootstrap.yml —— 配置中心必须在 bootstrap 阶段加载
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:
        server-addr: 192.168.56.200:8848
        namespace: dev
        group: DEFAULT_GROUP
      config:
        server-addr: 192.168.56.200:8848
        namespace: dev
        file-extension: yaml
        shared-configs:
          - data-id: common.yaml
            refresh: true
```

```java
@SpringBootApplication
@EnableDiscoveryClient
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}
```

配置变更后需要刷新到 Bean 上时，给配置类加 `@RefreshScope`；注意 `@ConfigurationProperties` + `@RefreshScope` 组合在部分版本有代理问题，配置类尽量保持简单。

#### 2. 声明式调用（OpenFeign）

```java
@FeignClient(name = "inventory-service",
        fallback = InventoryClientFallback.class,
        configuration = FeignConfig.class)
public interface InventoryClient {
    @GetMapping("/api/inventory/{skuId}")
    Result<InventoryVO> getInventory(@PathVariable("skuId") Long skuId);
}
```

```java
@Configuration
public class FeignConfig {
    @Bean
    public RequestInterceptor headerInterceptor() {
        return template -> {
            ServletRequestAttributes attrs =
                    (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
            if (attrs != null) {
                String traceId = attrs.getRequest().getHeader("X-Trace-Id");
                if (StringUtils.hasText(traceId)) {
                    template.header("X-Trace-Id", traceId);
                }
            }
        };
    }
}
```

Feign 默认**不传递**请求头、默认连接池是 `HttpURLConnection`（无池化）。生产环境务必引入 `feign-okhttp` 或 `feign-httpclient`：

```yaml
feign:
  client:
    config:
      default:
        connectTimeout: 2000
        readTimeout: 5000
  okhttp:
    enabled: true
  sentinel:
    enabled: true
```

#### 3. 网关（Spring Cloud Gateway）

```yaml
spring:
  cloud:
    gateway:
      discovery:
        locator:
          enabled: false   # 生产环境关闭自动路由，显式声明更可控
      routes:
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/api/order/**
            - Header=X-Channel, web|app
          filters:
            - StripPrefix=1
            - name: RequestRateLimiter
              args:
                redis-rate-limiter.replenishRate: 20
                redis-rate-limiter.burstCapacity: 40
                key-resolver: "#{@userKeyResolver}"
```

灰度发布常用自定义 `GatewayFilterFactory` 读取请求头/ Cookie 决定路由到 `order-service-gray`，灰度实例用 Nacos metadata 区分，配合 LoadBalancer 的 `ServiceInstanceListSupplier` 做实例筛选。

### 五、生产环境的几个必做项

1. **优雅停机**：`server.shutdown=graceful` + `spring.lifecycle.timeout-per-shutdown-phase=30s`，先在注册中心摘除实例再关闭线程池，避免发布瞬间大量 5xx。
2. **客户端饥饿加载**：Feign 首次调用要创建 Client，容易超时；`spring.cloud.openfeign.lazy-attributes-resolution` 与启动时预热，或配合 Sentinel 冷启动因子。
3. **超时与重试要成对设计**：只有幂等接口才重试；重试次数 × 单次超时必须小于上游超时，否则重试只会把下游打垮。
4. **配置隔离**：namespace 区分环境、group 区分业务域、dataId 区分应用；敏感配置走加密（Nacos 2.x 支持配置加密插件）或外部密钥管理，不要明文入库。
5. **防止雪崩**：每个下游都要有限流/熔断/降级，参见[限流](Interview/rate-limit.md)、[熔断](Interview/circuit-breaker.md)、[降级](Interview/degradation.md)。

### 六、常见踩坑

- **Feign 路径参数 `@PathVariable` 不写 value**：编译后参数名丢失，运行报 `Method has no path variable`；一律显式写 `@PathVariable("skuId")`。
- **Nacos 临时实例与持久化实例**：临时实例（默认，AP）心跳上报，掉线自动摘除；持久化实例（CP）由服务端探活。混用会导致故障切换行为不一致。
- **网关 `StripPrefix` 与 predicate 路径不匹配**：`Path=/api/order/**` + `StripPrefix=1` 实际转发 `/order/**`，不是 `/**`，要按后端真实路径核对。
- **网关全局过滤器里做阻塞 IO**：Gateway 基于 WebFlux，过滤器里调用 JDBC/Feign 阻塞线程会拖垮整个网关；确需阻塞调用要放到 `Mono.fromCallable(...).subscribeOn(Schedulers.boundedElastic())`。
- **配置中心不可用时的启动行为**：`spring.cloud.nacos.config.fail-fast=false` 允许用本地配置启动，但要接受配置可能过期的风险。

### 七、面试高频问法

1. **Spring Cloud 和 Dubbo 有什么区别？** 前者是完整的微服务生态（HTTP + 注册/配置/网关），后者聚焦 RPC 服务治理（默认 TCP + Hessian2/Triple）；Dubbo 3 的 Triple 兼容 gRPC，性能与多语言更好；两者可通过 Nacos 共用注册中心。详见 [RPC 与 Dubbo](Interview/rpc-dubbo.md)。
2. **微服务之间如何保证数据一致性？** 优先避免跨服务事务（聚合查询用冗余字段/数据同步）；必须保证时用事务消息或 Seata，详见[分布式事务](Interview/distributed-transaction.md)。
3. **服务注册中心挂了会怎样？** 客户端有本地缓存/服务列表，已建立调用不受影响；新实例上线、故障实例摘除会滞后，因此注册中心必须集群部署，且客户端要开启缓存目录。
4. **为什么 Netflix 组件不再推荐？** Eureka/Ribbon/Hystrix/Zuul 相继进入维护或停止演进，Spring Cloud 2020 起移除；替代方案是 Nacos/Consul、LoadBalancer、Sentinel/Resilience4j、Gateway。
