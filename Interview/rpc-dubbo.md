## 分布式服务框架：RPC 与 Dubbo

### 一、什么是 RPC

RPC（Remote Procedure Call）的目标是**让调用远程方法像调用本地方法一样**。一次典型 RPC 调用：

1. 客户端从注册中心查找服务提供者地址（服务发现）；
2. 按负载均衡策略选一个实例；
3. 把方法名、参数按协议序列化成二进制；
4. 通过网络发送（TCP/HTTP2），服务端反序列化后执行；
5. 结果序列化返回，客户端反序列化得到对象。

关键组件：**服务注册中心、序列化协议、传输协议、负载均衡、容错策略、服务治理（超时/重试/限流/熔断）**。

RPC vs HTTP REST：

| 维度 | RPC（Dubbo/gRPC） | HTTP REST |
| --- | --- | --- |
| 传输 | TCP 或 HTTP/2 二进制 | 通常 HTTP/1.1 + JSON |
| 性能 | 更高（紧凑二进制 + 长连接） | 较低（文本解析、短连接开销） |
| 契约 | IDL/接口强约束 | OpenAPI 文档约定 |
| 调试 | 需要工具（grpcurl、telnet） | 浏览器/curl 直接看 |
| 跨语言 | Triple/gRPC 很好，Hessian2 一般 | 天然跨语言 |

> Spring Cloud OpenFeign 本质也是"声明式 HTTP 客户端"，属于广义 RPC；只是协议是 HTTP + JSON，治理组件更完整。

### 二、Dubbo 架构

```
     ┌──────────┐        注册/订阅        ┌──────────┐
     │ Consumer │ ───────────────────▶   │ Registry │
     └────┬─────┘                        │ (Nacos)  │
          │  直连调用 (TCP/HTTP2)          └────▲─────┘
          ▼                                     │ 注册
     ┌──────────┐                         ┌──────┴─────┐
     │ Provider │ ────── 统计 ─────────▶  │  Monitor   │
     └──────────┘                         └────────────┘
```

角色：

- **Provider**：暴露服务的一方；
- **Consumer**：调用服务的一方；
- **Registry**：注册中心，Dubbo 推荐 Nacos，也支持 ZooKeeper、Redis（不推荐）；
- **Monitor**：调用统计与监控（生产多接 Prometheus/SkyWalking）。

Dubbo 3 的重要演进：

| 特性 | 说明 |
| --- | --- |
| Triple 协议 | 基于 HTTP/2，兼容 gRPC，支持流式调用和浏览器访问 |
| 应用级服务发现 | 注册粒度从"接口"改为"应用"，大幅减少注册中心数据量，适合大规模集群 |
| 自适应负载均衡 | 根据Provider实时负载动态调权 |
| 服务网格友好 | 支持与 Istio/Envoy 互通 |
| 多语言 | Java/Go/Node.js/Rust 等 SDK |

> JDK 8 项目请使用 Dubbo 3.1/3.2 系列；Dubbo 3.3+ 基线提升到 JDK 17。

### 三、Spring Boot 集成示例（Dubbo 3.2 + Nacos）

```xml
<dependency>
    <groupId>org.apache.dubbo</groupId>
    <artifactId>dubbo-spring-boot-starter</artifactId>
    <version>3.2.0</version>
</dependency>
<dependency>
    <groupId>org.apache.dubbo</groupId>
    <artifactId>dubbo-registry-nacos</artifactId>
    <version>3.2.0</version>
</dependency>
```

```yaml
dubbo:
  application:
    name: order-service
    qos-port: 22222
  registry:
    address: nacos://192.168.56.200:8848?namespace=dev
  protocol:
    name: triple          # 或 dubbo（Hessian2，私有 TCP 协议）
    port: 20880
  provider:
    timeout: 3000
    retries: 0            # 非幂等接口必须关掉重试
  consumer:
    check: false          # 启动时不强制检查依赖，避免循环依赖起不来
    timeout: 3000
```

```java
// Provider
@DubboService(version = "1.0.0", group = "order")
public class InventoryServiceImpl implements InventoryService {
    @Override
    public InventoryVO getInventory(Long skuId) {
        return inventoryMapper.selectBySku(skuId);
    }
}

// Consumer
@Service
public class OrderService {
    @DubboReference(version = "1.0.0", group = "order",
            loadbalance = "leastactive", cluster = "failfast")
    private InventoryService inventoryService;
}
```

Triple 协议配合 Protobuf IDL 编译生成 stub，可与其他语言互通；纯 Java 内部调用也可以直接用接口 + DTO（Hessian2 序列化）快速落地。

### 四、集群容错与负载均衡

| 策略 | 行为 | 适用 |
| --- | --- | --- |
| Failover（默认） | 失败自动切换其他实例，默认重试 2 次 | 读操作（幂等） |
| Failfast | 失败立即报错 | 写操作，避免重复提交 |
| Failsafe | 失败忽略，记录日志 | 非关键通知 |
| Forking | 并发调用多个实例，取第一个成功 | 实时性要求极高，浪费资源 |
| Broadcast | 逐个调用所有实例 | 批量通知/刷新缓存 |

负载均衡：`random`（默认加权随机）、`roundrobin`、`leastactive`（最少活跃调用，推荐）、`consistenthash`（同一参数固定打到同一实例，利用本地缓存）。

### 五、Dubbo 与 Spring Cloud 怎么选

| 维度 | Dubbo 3 | Spring Cloud（OpenFeign + Nacos） |
| --- | --- | --- |
| 通信 | 二进制 RPC，性能高 | HTTP/JSON，性能略低但通用 |
| 协议 | Triple 兼容 gRPC，支持流 | HTTP/1.1 为主 |
| 治理 | 服务治理能力强，配置较复杂 | 全套微服务生态，组件丰富 |
| 跨语言 | Triple 好，Dubbo 协议一般 | 天然友好 |
| 调试 | 需专用工具 | curl/浏览器即可 |
| 适用 | 内部高性能核心服务调用 | 需要完整生态、多语言、对外暴露 |

两者并非互斥：可以共用 Nacos 注册中心，对外 HTTP、内部 RPC；也可以用 Dubbo 3 的 Triple 协议统一。

### 六、常见踩坑

- **接口包路径不一致**：Dubbo 基于接口全限定名匹配，Provider 与 Consumer 的 API 包必须放同一个共享模块，不能各自 copy。
- **DTO 未实现 Serializable**：Hessian2 序列化失败；共享 DTO 要有无参构造，字段变更注意版本兼容。
- **重试导致重复写**：默认 Failover 重试 2 次，写接口必须 `retries=0` 或做幂等。
- **超时设置不合理**：Consumer 超时 > Provider 超时，消费者先超时返回但服务端仍在执行；两边要协同配置。
- **服务暴露 IP 错误**：容器环境必须显式配置 `dubbo.protocol.host` 或绑定网卡，否则注册了容器内网 IP，其他节点调不通。
- **注册中心分组混乱**：`group`/`version` 用错会导致找不到服务或调到旧版本，发布时用 group 做灰度。
- **线程池耗尽**：Provider 默认固定线程池，慢调用堆积会拒绝新请求；配合超时 + 舱壁隔离。

### 七、面试高频问法

1. **Dubbo 一次调用完整流程？** 服务注册 → 订阅发现 → 负载均衡选址 → 序列化 → 网络传输 → 服务端反序列化执行 → 结果返回，全程受超时/重试/容错策略约束。
2. **Dubbo 和 Spring Cloud 区别？** 见上表，核心是通信协议与生态定位不同；Dubbo 偏高性能 RPC 治理，Spring Cloud 偏完整微服务生态。
3. **Dubbo 支持哪些负载均衡？** Random、RoundRobin、LeastActive、ConsistentHash，默认加权随机。
4. **如何做灰度发布？** 通过 group/version + 注册中心元数据 + 消费者路由规则，或结合网关 header 路由到灰度实例。
