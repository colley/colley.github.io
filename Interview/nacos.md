## Nacos

Nacos（Dynamic Naming and Configuration Service）同时提供**服务注册发现**和**动态配置管理**，是 Spring Cloud Alibaba 体系的核心组件，也可以独立使用（Dubbo、K8s、Go 客户端都有 SDK）。

### 一、核心能力

| 能力 | 说明 |
| --- | --- |
| 服务注册发现 | 临时/持久化实例、健康检查、权重、集群、元数据、AP/CP 切换 |
| 动态配置 | dataId/group/namespace 三维隔离、长轮询推送、灰度发布、回滚、监听 |
| 动态 DNS | 权重路由、域名解析（较少使用） |
| 服务治理 | 实例权重、保护阈值、健康保护、优雅下线 |

### 二、数据模型

```
namespace（环境/租户隔离）
 └── group（业务分组，默认 DEFAULT_GROUP）
      └── dataId（配置文件，如 order-service.yaml）
```

- **namespace**：用 **namespace ID**（UUID）引用，不是名字；常用于 dev/test/prod 隔离；
- **group**：区分业务域或应用簇；
- **dataId**：完整配置集，命名规则 `${spring.application.name}-${profile}.${file-extension}`。

配置优先级（Nacos 侧，官方规则）：

- **主配置**（`${application.name}-${profile}.${ext}` / `${application.name}.${ext}`） > **`extension-configs`** > **`shared-configs`**；
- 多个 shared/extension 配置时，**数组中下标越大优先级越高**；
- 启动参数 / JVM 系统属性 / 环境变量优先级最高，可覆盖远端配置；`bootstrap.yml` 主要放连接 Nacos 的必要参数。

> 实际调试时经常发现"改了配置不生效"，多半是高优先级源覆盖了低优先级源：先查启动参数和主配置，再看扩展/共享配置。

### 三、服务注册发现

```yaml
# bootstrap.yml
spring:
  application:
    name: order-service
  cloud:
    nacos:
      discovery:
        server-addr: 192.168.56.200:8848
        namespace: 8a1c3f2e-...          # 必须是 namespace ID
        group: DEFAULT_GROUP
        ip: 10.74.170.100                # 容器环境显式指定注册 IP
        port: 8080
        ephemeral: true                  # true=临时实例(AP)，false=持久化实例(CP)
        cluster-name: SZ
        metadata:
          version: v1
          gray: false
        health-check-type: http          # 或 tcp / none
        heart-beat-interval: 5000
```

```java
@SpringBootApplication
@EnableDiscoveryClient
public class OrderApplication {
    public static void main(String[] args) {
        SpringApplication.run(OrderApplication.class, args);
    }
}

@RestController
@RequiredArgsConstructor
public class InstanceController {
    private final DiscoveryClient discoveryClient;

    @GetMapping("/instances")
    public List<String> instances() {
        return discoveryClient.getInstances("inventory-service").stream()
                .map(i -> i.getUri() + " metadata=" + i.getMetadata())
                .collect(Collectors.toList());
    }
}
```

工作机制：

1. 客户端启动向 Nacos 注册实例，临时实例用**心跳**（默认 5s）续约；
2. 客户端**订阅**服务变更，服务端推送 + 客户端定时拉取（2.x 客户端与服务端通信改为 gRPC 长连接）；
3. 超过 15s 未收到心跳标记不健康，超过 30s 剔除临时实例；
4. 持久化实例由服务端主动探测（TCP/HTTP），不会自动剔除。

**AP 与 CP 的取舍**：

| 实例类型 | 一致性协议 | 特点 |
| --- | --- | --- |
| 临时实例（ephemeral=true，默认） | Distro（AP） | 心跳上报，故障自动摘除，可用性优先 |
| 持久化实例（ephemeral=false） | Raft（CP） | 服务端探活，需手动摘除，一致性优先 |

注册表**AP**、配置数据**CP**（Raft 保证多数派写入）——理解这一点就能解释为什么注册中心短暂分区时服务仍能调用，而配置必须多数派在线才能发布。

### 四、动态配置

```java
@RefreshScope
@RestController
public class ConfigController {
    @Value("${order.max-count:100}")
    private Integer maxCount;

    @NacosValue(value = "${order.discount:0.9}", autoRefreshed = true)
    private Double discount;

    @GetMapping("/config")
    public String config() {
        return maxCount + "/" + discount;
    }
}
```

服务端 OpenAPI 常用操作：

```bash
# 发布配置
curl -X POST 'http://192.168.56.200:8848/nacos/v1/cs/configs' \
  -d dataId=order-service.yaml -d group=DEFAULT_GROUP \
  -d tenant=dev -d content='order:
  max-count: 200'

# 读取配置
curl 'http://192.168.56.200:8848/nacos/v1/cs/configs?dataId=order-service.yaml&group=DEFAULT_GROUP&tenant=dev'

# 注册实例
curl -X POST 'http://192.168.56.200:8848/nacos/v1/ns/instance' \
  -d serviceName=order-service -d ip=10.74.170.100 -d port=8080 -d namespaceId=dev
```

配置变更推送原理：客户端发起**长轮询**（Long Polling，超时 30s），服务端挂起请求直到配置变更或超时，变更后立即返回变更的 dataId，客户端再拉取内容。相比短轮询大幅减少无效请求，且配置变更感知通常在秒级。

企业级能力：

- **灰度发布**：按 IP/标签 Beta 发布配置，验证后再全量；
- **配置回滚**：历史版本一键回滚；
- **加密**：敏感配置加密插件（如 Nacos 支持 AES 加密或对接 KMS），不要明文存数据库密码；
- **权限**：namespace/role 级别的读写权限控制。

### 五、集群部署要点

```properties
# conf/application.properties
nacos.core.auth.enabled=true
nacos.core.auth.server.identity.key=your-identity-key
nacos.core.auth.server.identity.value=your-identity-value
nacos.core.auth.plugin.nacos.token.secret.key=<base64 至少 32 字节>

spring.datasource.platform=mysql
db.num=1
db.url.0=jdbc:mysql://192.168.56.200:3306/nacos_config?characterEncoding=utf8
db.user=nacos
db.password=******

nacos.core.member.list=192.168.56.200:8848,192.168.56.201:8848,192.168.56.202:8848
```

- 集群至少 3 节点（Raft 多数派），用 MySQL 持久化配置与服务元数据；
- 前面挂 Nginx/SLB 做负载均衡，客户端配置 `server-addr` 指向 VIP；
- **必须修改默认 token.secret.key 并开启鉴权**，否则任何人都可发布配置、注册服务（历史上有公开漏洞）；
- Nacos 2.x 客户端额外需要 gRPC 端口（默认 HTTP 端口 +1000、+1001），容器/SLB 要放行；
- 监控 `nacos_server_` 系列指标 + 集群健康接口 `/nacos/v1/console/health/readiness`。

### 六、与同类组件对比

| 组件 | 注册发现 | 配置中心 | 一致性 | 特点 |
| --- | --- | --- | --- | --- |
| Nacos | ✓ | ✓ | 注册 AP / 配置 CP | 一体化和 Spring Cloud Alibaba 生态好 |
| Eureka | ✓ | ✗ | AP | 已停止演进，Spring Cloud 2020+ 移除 |
| Consul | ✓ | ✓ | CP（Raft） | 多数据中心、健康检查丰富 |
| ZooKeeper | ✓（Dubbo 常用） | 可作配置 | CP | 临时节点适合服务发现，写性能低 |
| Apollo | ✗ | ✓ | CP | 配置管理功能最细粒度 |

### 七、常见踩坑

- **namespace 填了名字**：客户端必须用 namespace ID（UUID），填名字会导致配置读不到且注册到 public 命名空间。
- **容器注册 IP 是容器内网 IP**：其他节点调不通；显式配置 `spring.cloud.nacos.discovery.ip` 或 `network-interface`。
- **`@RefreshScope` 加错位置**：加在 Controller 上但值是 `@ConfigurationProperties` Bean 里的字段，刷新行为不确定；配置类保持简单或监听 `RefreshScopeRefreshedEvent`。
- **gRPC 端口未放行**：Nacos 2.x 客户端连不上，报 `connection reset` 或反复重连；放行 `9848/9849` 等偏移端口。
- **鉴权未开 / 默认密钥**：生产环境的安全事故高发点。
- **保护阈值误配**：阈值过高时，不健康实例仍被大量路由，故障放大；结合业务容量设置。
- **优雅停机**：先调用 Nacos OpenAPI 注销实例，再关闭应用，否则注册中心要等心跳超时才摘除。

### 八、面试高频问法

1. **Nacos 是 AP 还是 CP？** 分场景：临时实例注册用 Distro（AP），配置管理和持久化实例用 Raft（CP）；可以按需切换。
2. **配置变更如何推送到客户端？** 长轮询挂起请求 + 变更通知 + 客户端拉取，2.x 客户端与服务端用 gRPC 长连接。
3. **Nacos 和 Eureka 的区别？** Nacos 同时支持配置中心、支持 CP/AP 切换、健康检查方式更丰富；Eureka 纯 AP 注册中心且已停止演进。
4. **如何保证配置安全？** 开启鉴权、修改默认密钥、namespace 隔离、敏感字段加密、配置变更审计和回滚。
