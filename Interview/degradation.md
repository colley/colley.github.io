## 降级

降级是**主动放弃一部分能力，保住核心链路**：大促时关闭商品评价展示、库存不准时改为"有货"、推荐服务挂了返回默认列表。它的前提是先分清核心与非核心，并提前准备好开关和兜底数据——临时改代码来不及。

### 一、和限流、熔断的关系

| 手段 | 触发 | 目标 | 用户感知 |
| --- | --- | --- | --- |
| 限流 | 流量超过阈值 | 保护自身容量 | 部分请求被拒 |
| 熔断 | 下游持续失败 | 防止调用链雪崩 | 依赖功能不可用 |
| 降级 | 资源紧张或预案触发 | 保核心、弃非核心 | 功能简化或数据稍旧 |

三者常常联动：限流触发后走降级返回；熔断打开后走降级兜底；大促预案直接主动降级。**熔断是自动保护，降级更多是策略选择。**

### 二、降级分类

| 类型 | 例子 | 说明 |
| --- | --- | --- |
| 页面降级 | 关闭排行榜、评论区 | 前端/Nginx 层按开关隐藏模块 |
| 功能降级 | 关闭退款申请入口 | 后端开关控制，前端灰显 |
| 读降级 | 缓存挂了返回静态兜底数据 | 返回"默认值"而非报错 |
| 写降级 | 下单先落 MQ，异步落库 | 牺牲实时性，保住写入 |
| 依赖降级 | 推荐服务不可用返回热门商品 | 兜底数据要提前准备 |
| 计算降级 | 复杂推荐改为简单规则 | 减少 CPU/DB 消耗 |

### 三、实现方式

#### 1. 配置开关（Nacos / Apollo）

```java
@Component
@RefreshScope
public class DegradeSwitch {
    @Value("${degrade.comment.enabled:true}")
    private boolean commentEnabled;

    public boolean isCommentEnabled() {
        return commentEnabled;
    }
}

@Service
public class ProductDetailService {
    @Resource
    private DegradeSwitch degradeSwitch;

    public ProductDetailVO detail(Long skuId) {
        ProductDetailVO vo = productMapper.selectDetail(skuId);
        if (degradeSwitch.isCommentEnabled()) {
            vo.setComments(commentClient.list(skuId));    // 非核心依赖
        } else {
            vo.setComments(Collections.emptyList());      // 兜底
        }
        return vo;
    }
}
```

开关要有**默认值且默认安全**（核心功能默认开，非核心默认关或可容忍关闭），配置中心挂掉时不能让开关全部反转。

#### 2. Sentinel 降级规则

Sentinel 的"降级"实际上是熔断规则（慢调用比例/异常比例/异常数），触发后走 `fallback`：

```java
@SentinelResource(value = "getUserProfile",
        fallback = "profileFallback")
public UserProfileVO getProfile(Long userId) {
    return userClient.getProfile(userId);
}

public UserProfileVO profileFallback(Long userId, Throwable e) {
    return UserProfileVO.defaultProfile(userId);   // 返回兜底对象
}
```

#### 3. Feign FallbackFactory

见[熔断](Interview/circuit-breaker.md)中的 `FallbackFactory` 示例；Feign 层的 fallback 是最常用的依赖降级手段。

#### 4. 静态兜底与缓存快照

- 首页、配置类数据提前生成静态页面/JSON，放 CDN 或本地缓存；
- 关键接口维护一份"最近成功结果"的内存快照，下游故障直接返回（数据稍旧但可用）。

### 四、预案设计清单

以大促为例，按流量阶段逐级降级：

| 级别 | 触发条件 | 动作 |
| --- | --- | --- |
| L0 | 日常 | 全功能 |
| L1 | QPS > 日常 3 倍 | 关闭个性化推荐，返回热门列表；评论异步加载 |
| L2 | QPS > 日常 5 倍 | 关闭评论/排行榜；列表只返回核心字段；缓存 TTL 缩短 |
| L3 | DB CPU > 80% | 非核心写转 MQ 异步；详情走静态快照；只保下单和支付 |
| L4 | 核心链路异常 | 限流 + 排队页，暂停新活动入口 |

设计原则：

1. **核心链路清单先定下来**：哪些必须保、哪些可以牺牲，由业务方确认，不是开发自己拍板。
2. **开关集中管理**：一个降级控制台能看到所有开关状态，避免散落在各应用配置里。
3. **可恢复**：开关要能一键恢复，且恢复前检查依赖已健康（否则恢复瞬间又被打挂）。
4. **演练**：大促前做全链路压测和降级演练，验证开关真的生效、兜底数据真的存在。
5. **告知用户**：明示"服务繁忙，展示简化信息"，比悄悄返回错误数据更可信。

### 五、常见踩坑

- **降级开关本身是单点**：开关放数据库里，DB 挂了就降不下去；放配置中心要保证高可用，并支持本地缓存兜底。
- **兜底数据不存在**：降级返回空列表/null，前端 NPE；兜底数据必须提前生成并验证。
- **忘记恢复**：活动结束开关没关，功能悄悄下线几周；加定时任务检查与到期自动恢复。
- **降级掩盖故障**：一直返回兜底数据，下游已经挂了却无人知晓；降级要有告警并计入 SLO。
- **写降级导致数据丢失**：异步写没有可靠 MQ 或补偿，消息丢了数据就丢了，见[消息队列](Interview/mq.md)。
- **粒度太粗**：一刀切关闭整个模块，误伤核心功能；按接口/用户群逐步降级。

### 六、面试高频问法

1. **什么是降级？和熔断的区别？** 降级是主动牺牲非核心功能保核心，通常是人工预案或开关；熔断是下游故障时自动切断调用，属于保护机制。
2. **降级返回什么合适？** 默认值、缓存快照、简化数据、空结果 + 明确提示；不能返回 null 让调用方崩溃。
3. **如何设计一个降级开关？** 配置中心托管、客户端缓存、默认值安全、支持快速回滚、有状态监控和告警。
4. **大促前怎么做降级预案？** 梳理核心链路 → 分级策略 → 开关和兜底数据 → 压测演练 → 监控告警 → 事后复盘。
