## 前言

缓存在日常开发中举足轻重，如果你的应用对某类数据有着较高的读取频次，并且改动较小时那就非常适合利用缓存来提高性能。
缓存之所以可以提高性能是因为它的读取效率很高，就像是 CPU 的 L1、L2、L3 缓存一样，级别越高相应的读取速度也会越快。
但也不是什么好处都占，读取速度快了但是它的内存更小资源更宝贵，所以我们应当缓存真正需要的数据。

> 其实也就是典型的空间换时间。

## 为什么要使用缓存
1. 提高应用程序的性能：

    当应用程序需要访问数据库或其他外部资源时，如果这些资源的数据经常变化，那么每次请求都需要重新获取数据，这会导致应用程序的响应时间变慢。使用缓存可以将常用的数据存储在高速缓存中，这样下一次请求相同的数据时就可以直接从缓存中获取，而不需要再次查询数据库或其他外部资源，从而提高了应用程序的性能。
2. 减少数据库负载：

    当应用程序频繁地访问数据库时，会给数据库带来很大的压力，导致数据库响应变慢或者崩溃。使用缓存可以将一些常用的数据存储在高速缓存中，这样下一次请求相同的数据时就可以直接从缓存中获取，而不需要再次查询数据库，从而减少了对数据库的负载。 
3. 提高用户体验：
   
    当应用程序的响应速度变快时，用户的体验也会得到提升。使用缓存可以避免用户等待过长时间才能看到页面的变化，从而提高了用户的满意度。 
4. 支持高并发访问：
  
    当多个用户同时访问应用程序时，如果每个用户都需要访问数据库或其他外部资源，那么会对系统造成很大的负担。使用缓存可以将一些常用的数据存储在高速缓存中，这样多个用户同时访问时就可以共享缓存中的数据，从而减轻了系统的负担。
 
总之，使用缓存可以提高应用程序的性能、减少数据库负载、提高用户体验和支持高并发访问。因此，缓存是高并发系统必须考虑的一个重要因素。

对于应用系统来讲，我们经常将缓存划分为本地缓存和分布式缓存。

- 本地缓存 ：应用中的缓存组件，缓存组件和应用在同一进程中，缓存的读写非常快，没有网络开销。但各应用或集群的各节点都需要维护自己的单独缓存，无法共享缓存。
- 分布式缓存：和应用分离的缓存组件或服务，与本地应用隔离，多个应用可直接共享缓存。

## 本地缓存
虽然使用 JDK Map 能快捷构建缓存，但缓存的功能还是比较孱弱的。
因为现实场景里，我们可能需要给缓存添加缓存统计、过期失效、淘汰策略等功能.

特性	  | ConcurrentHashMap | Ehcache                            | Guava Cache      | Caffeine                    |
-------- |-------------------|------------------------------------|--------------------------|-----------------------------|
访问性能 | 最高                | 一般                                 | 良好               | 优秀<br> 接近于ConcurrentHashMap |
淘汰策略 | 无                 | 支持多种淘汰策略<br/>FIFO、LRU、LFU          | LRU              | W-TinyLFU<br/>（结合LRU和LFU算法的优缺点）  |
扩展功能 | 只能提供基础的访问接口       | 并发级别控制<br/>失效策略<br/>事件通知<br/>统计信息等 | 大致同左             | 大致同左                        |

```java
    private Cache<String,UserVo> userCache = Caffeine.newBuilder()
            .maximumSize(1000).expireAfterWrite(10, TimeUnit.MINUTES)
            .build();
    @Override
    public UserVo selectUserByLoginName(String userName) {
        UserVo userVo = userCache.getIfPresent(userName);
        if(Objects.nonNull(userVo)){
            return userVo;
        }
       userVo = mpUserService.lambdaQuery().eq(SysUser::getLoginName, userName)
                .eq(SysUser::getDelFlag, Married.NO.getValue())
                .list().stream().findFirst()
                .map(userConverter::entityToVo).orElse(null);
        Optional.ofNullable(userVo).ifPresent(item->userCache.put(userName,item));
        return userVo;
    }
```

虽然本地缓存框架的功能很强大，但是本地缓存的缺陷依然明显。

1. 高并发的场景，应用重启之后，本地缓存就失效了，系统的负载就比较大，需要花较长的时间才能恢复； 
2. 每个应用节点都会维护自己的单独缓存，缓存同步比较头疼。

## 分布式缓存
分布式缓存是指将缓存数据分布在多台机器上，以提高缓存容量和并发读写能力的缓存系统。分布式缓存通常由多台机器组成一个集群，每台机器上都运行着相同的缓存服务进程，缓存数据被均匀地分布在集群中的各个节点上。

Redis 是分布式缓存的首选。下图是Redis的集群架构样例 。
将Redis集群拆分成四个分片，每个分片包含一主一从，主从可以切换。
应用A根据不同的缓存 key 访问不同的分片。

 ![redis.png](images/redis.png)

与本地缓存相比，分布式缓存具有以下优点： 
- 容量和性能可扩展
 
  通过增加集群中的机器数量，可以扩展缓存的容量和并发读写能力。同时，缓存数据对于应用来讲都是共享的。

- 高可用性

    由于数据被分布在多台机器上，即使其中一台机器故障，缓存服务也能继续提供服务。

 但是分布式缓存的缺点同样不容忽视。

- 网络延迟

    分布式缓存通常需要通过网络通信来进行数据读写，可能会出现网络延迟等问题，相对于本地缓存而言，响应时间更长。

- 复杂性

    分布式缓存需要考虑序列化、数据分片、缓存大小等问题，相对于本地缓存而言更加复杂。

## 缓存雪崩、缓存穿透、缓存击穿

### 缓存击穿

从字面意思看，缓存起初时起作用的。发生的场景是某些热点key的缓存失效导致大量热点请求打到数据库，导致数据库压力陡增，甚至宕机。

不同场景下的解决方式可如下： 

1. 若缓存的数据是基本不会发生更新的，则可尝试将该热点数据设置为永不过期。 
2. 若缓存的数据更新不频繁，且缓存刷新的整个流程耗时较少的情况下，则可以采用基于 Redis、zookeeper 等分布式中间件的分布式互斥锁，或者本地互斥锁以保证仅少量的请求能请求数据库并重新构建缓存，其余线程则在锁释放后能访问到新缓存。
3. 若缓存的数据更新频繁或者在缓存刷新的流程耗时较长的情况下，可以利用定时线程在缓存过期前主动地重新构建缓存或者延后缓存的过期时间，以保证所有的请求能一直访问到对应的缓存。

### 缓存雪崩
 
鉴于缓存的作用，一般在数据存入时，会设置一个失效时间，如果插入操作是和用户操作同步进行，则该问题出现的可能性不大，因为用户的操作天然就是散列均匀的。
而另一些例如缓存预热的情况，依赖离线任务，定时批量的进行数据更新或存储，过期时间问题则要特别关注。
因为离线任务会在短时间内将大批数据操作完成，如果过期时间设置的一样，会在同一时间过期失效，后果则是上游请求会在同一时间将大量失效请求打到下游数据库，从而造成底层存储压力。同样的情况还发生在缓存宕机的时候。

解决方案：

- 本地缓存+ 熔断和限流机制&降级，避免数据库被打死。
- 是让过期时间离散化，如，在固定的过期时间上额外增加一个随机数，这样会让缓存失效的时间分散在不同时间点，底层存储不至于瞬间飙升。
- 是用集群主从的方式，保障缓存服务的高可用。防止全面崩溃。

### 缓存穿透
 
缓存中无法命中KEY(恶意的请求），请求每次都“视缓存于无物”，直接查询数据库。这种恶意攻击场景的缓存穿透就会直接把数据库给打死。

解决方案：
-  每次系统 A 从数据库中只要没查到，就写一个空值到缓存里去，比如 set -999 UNKNOWN 。然后设置一个过期时间，这样的话，下次有相同的 key 来访问的时候，在缓存失效之前，都可以直接从缓存中取数据。
- 恶意的请求每次key都不一样，如负数ID请求，写空值的方法可能就不奏效了。更为经常的做法是在缓存之前增加布隆过滤器，将数据库中所有可能的数据哈希映射到布隆过滤器中。
- 然后对每个请求进行如下判断：
  请求数据的 key 不存在于布隆过滤器中，可以确定数据就一定不会存在于数据库中，系统可以立即返回不存在。
  请求数据的 key 存在于布隆过滤器中，则继续再向缓存中查询。
  使用布隆过滤器能够对访问的请求起到了一定的初筛作用，避免了因数据不存在引起的查询压力。


## 多级缓存
每种缓存方案都有其优点和局限性，并无绝对的好坏之分。应根据具体的应用场景，选取最适合的缓存策略。
但是我们可以综合多种缓存方案，以达到相对最优的效果，这就是「多级缓存方案」。
缓存最重要的指标就是命中率，甚至都没有之一。
而「热点数据」会频繁被访问或使用，是最适合被缓存的数据，热点数据其实可以分为：「静态热点数据」 和 「动态热点数据」。
我们还可以通过大数据提前分析，比如我们可以通过Flink或者离线任务去分析用户历史成交记录、 用户的购物车记录，来发现哪些商品可能更热门、更好卖等这些首先放入到缓存中。

## Spring Cache简介
Spring Cache是Spring框架提供的一种缓存抽象，它可以与各种缓存提供者集成，包括内存缓存、分布式缓存等。使用Spring Cache可以简化缓存的使用和管理，提高系统的性能和可扩展性。

### 结合Spring Cache扩展多级缓存
```xml
 <dependency>
    <groupId>io.gitee.mcolley</groupId>
    <artifactId>swak-extspringcache-boot-starter</artifactId>
 </dependency>
```

定义ExtCacheable注解扩展@Cacheable

```java

@Cacheable
@Documented
@Target({ ElementType.METHOD })
@Retention(RetentionPolicy.RUNTIME)
public @interface ExtCacheable {
	
	/** expire-time (-1 represent never expire) */
    int expireTime() default -1;
    
    /** unit for {@link expireTime()} */
    TimeUnit timeUnit() default TimeUnit.SECONDS;
    
	/** caffeine-cache (make sure size &lt;= 1) */
	Caffeine[] caffeine() default {};
	
	/** redis-cache (make sure size &lt;= 1) */
	Redis[] redis() default {};
	
	/** isLocal (true 默认使用ehcache,指定caffeine 使用 caffeine) */
	boolean multiLevel() default false;
    
    ....
```
### 功能特性
- @ExtCacheable支持指定redis操作缓存
- @ExtCacheable支持对具体的key设置过期时间（对比：@Cacheable只支持对命名空间级别设置过期时间）
- @ExtCacheable支持redis缓存、支持caffeine缓存、ehcache，支持多级缓存（对比：@Cacheable不全支持）
- @ExtCacheable对@Cacheable保持兼容

### 使用例子
#### 示例一
默认支持ehcache缓存，需要ehcache.xml中配置对应的cache

```java
	@ExtCacheable(cacheNames = "riskUserCache", key = "'riskUser:'+ #paramRequest.userId")
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例二
multiLevel=true表示使用多级缓存，一级缓存默认ehcache，第二级缓存是redis

```java
	@ExtCacheable(cacheNames = "riskUserCache",multiLevel = true, key = "'riskUser:'+ #paramRequest.userId")
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例三
multiLevel=true表示支持多级缓存，设置了caffeine表示一级缓存是caffeine，二级缓存是redis

```java
	@ExtCacheable(cacheNames = "riskUserCache",multiLevel = true, key = "'riskUser:'+ #paramRequest.userId",
	caffeine = @Caffeine(expireTime = 300, maximumSize = 3, expireStrategy = CaffeineExpireStrategyEnum.EXPIRE_AFTER_ACCESS))
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例四
未设置multiLevel，如果设置了caffeine表示只支持caffeine作为缓存

```java
	@ExtCacheable(cacheNames = "riskUserCache",key = "'riskUser:'+ #paramRequest.userId",
	caffeine = @Caffeine(expireTime = 300, maximumSize = 3, expireStrategy = CaffeineExpireStrategyEnum.EXPIRE_AFTER_ACCESS))
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例五
未设置multiLevel，如果设置了caffeine和redis表示支持多级缓存，第一级缓存是caffeine，第二级缓存是redis

```java
	@ExtCacheable(cacheNames = "riskUserCache",key = "'riskUser:'+ #paramRequest.userId",
	redis = @Redis(expireTime = 100,timeUnit = ChronoUnit.MINUTES),
	caffeine = @Caffeine(expireTime = 300, maximumSize = 3, expireStrategy = CaffeineExpireStrategyEnum.EXPIRE_AFTER_ACCESS))
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例六
未设置multiLevel，只设置redis表示只支持redis作为缓存

```java
	@ExtCacheable(cacheNames = "riskUserCache",key = "'riskUser:'+ #paramRequest.userId",
	redis = @Redis(expireTime = 100,timeUnit = ChronoUnit.MINUTES))
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```
#### 示例七
使用spring的@Cacheable 表示只支持ehcache缓存

```java
	@Cacheable(cacheNames = "riskUserCache",key = "'riskUser:'+ #paramRequest.userId")
	public boolean isRiskUser(SwakRequest paramRequest) {
	  ......
	 }
	 
```

## Redis 核心机制（分布式缓存深入）

### 数据结构与选型

| 结构 | 典型场景 | 注意事项 |
| --- | --- | --- |
| String | 缓存对象（JSON）、计数器、分布式锁 | 单值建议控制在 10KB 以内 |
| Hash | 用户属性、对象部分字段更新 | 字段数少时用 ziplist/listpack 编码省内存 |
| List | 消息队列（LPUSH + BRPOP）、最新列表 | 用 Stream 更合适需要消费组的场景 |
| Set | 标签、共同好友、去重 | 大集合运算会阻塞主线程，放到从库做 |
| ZSet | 排行榜、延迟队列、滑动窗口限流 | score 用时间戳可实现按时间排序 |
| Bitmap | 签到、布尔海量统计 | 1 亿用户只需约 12.5MB |
| HyperLogLog | UV 去重统计 | 有约 0.81% 误差，不能取回原始元素 |
| Stream | 轻量消息流、消费组 | 比 List 多了 ACK、Pending 列表 |
| Geo | 附近的人/门店 | 底层是 ZSet，经纬度转 GeoHash |

### 持久化与恢复

- **RDB**：某一时刻的内存快照，文件紧凑、恢复快；`save 900 1` 这类配置在后台 fork 子进程生成，fork 期间主线程阻塞，数据量大时应避开业务高峰。
- **AOF**：记录写命令，数据安全性高；`appendfsync everysec` 是吞吐与安全的折中（最多丢 1 秒）。
- **混合持久化（RDB + AOF 增量）**：恢复时先加载 RDB 再回放增量 AOF，兼顾速度和安全，生产推荐。
- 关闭持久化只用作纯缓存时，必须接受重启后缓存全空带来的**缓存击穿风暴**，并具备预热/限流手段。

### 过期删除与内存淘汰

过期 key 采用**惰性删除 + 定期抽样删除**，所以过期后不一定立刻释放内存。内存达到上限时按 `maxmemory-policy` 淘汰：

| 策略 | 含义 | 适用 |
| --- | --- | --- |
| `volatile-lru` | 只淘汰设了过期时间的 key 中最近最少使用的 | 热数据都设了 TTL 的缓存场景 |
| `allkeys-lru` | 全库 LRU | 纯缓存，全部可淘汰 |
| `volatile-ttl` | 淘汰剩余寿命最短的 key | 希望尽快回收过期数据 |
| `noeviction` | 不淘汰，写入报错 | 当作存储使用，不能丢数据 |

> 缓存实例建议设置 `maxmemory` 且**不要**用 `noeviction`；否则内存打满后写命令全部失败，业务会连锁报错。

### 缓存与数据库一致性

没有银弹，只有按一致性要求选方案：

| 方案 | 流程 | 问题 |
| --- | --- | --- |
| Cache Aside（推荐） | 读：命中返回，未命中查 DB 回写；写：更新 DB，**删除**缓存 | 极小概率出现"旧值回写"，需要兜底 |
| 先删缓存再更新 DB | 删缓存 → 更新 DB | 并发读写下旧值可能被读线程重新写回缓存 |
| 延迟双删 | 删缓存 → 更新 DB → sleep → 再删缓存 | sleep 时间难估算，仅降低概率 |
| 订阅 binlog | 监听 DB 变更（Canal）异步删/更新缓存 | 有延迟，链路复杂但解耦最好 |

实践要点：

1. **更新时删缓存，不要更新缓存**：多次写 DB 只删一次缓存，避免并发写导致缓存被乱序覆盖；也避免写入没人读的冷数据。
2. **DB 更新成功后删缓存失败** → 把删除动作投递到 MQ 重试，或订阅 binlog 兜底。
3. 对一致性要求极高的场景（金额、库存），**不要靠缓存**，直接读 DB 或用强一致方案。
4. 缓存统一设置过期时间，即使一致性出问题也有自动收敛的兜底。

### 热点 Key 与 Big Key

**热点 Key**

- 发现：`redis-cli --hotkeys`（需要 `maxmemory-policy` 非 noeviction）、Redis 4+ 的 `OBJECT FREQ`、或者代理层采样统计。
- 治理：拆分 key（`product:1:0..9` 分散到不同分片）；在应用内加一层 Caffeine 本地缓存，Redis 只作为二级缓存；热点数据提前预热且设置随机过期时间。
- Redis 6 的 client-side caching（tracking 机制）可让服务端推送失效通知，适合读多写少的场景。

**Big Key**

- 发现：`redis-cli --bigkeys`、分析 RDB。
- 危害：删除大 key 阻塞主线程（Redis 4+ 可用 `UNLINK` 异步删除）；网络传输慢；Cluster 迁移困难。
- 治理：大 List/Hash/Set 按时间或 ID 拆分成多个小 key；大 JSON 拆字段或压缩；坚决不用 `DEL` 删大对象。

### 高可用：主从、哨兵、Cluster

| 模式 | 能力 | 局限 |
| --- | --- | --- |
| 主从复制 | 读写分离、数据冗余 | 故障需人工切换 |
| 哨兵 Sentinel | 自动故障转移、监控 | 只有一个主节点可写，容量无法水平扩展 |
| Cluster | 16384 个哈希槽分片 + 主从 | 跨槽批量操作受限；客户端需支持重定向 |

Cluster 分区键计算：`slot = CRC16(key) % 16384`。要让多个 key 落在同一槽，用 hash tag：`{user1000}.profile` 和 `{user1000}.orders`。跨槽的 `MGET`、`SUNION`、Lua 脚本会报 `CROSSSLOT` 错误。

### 版本演进速记

- Redis 6：多线程网络 IO、RESP3、ACL 权限控制、客户端缓存。
- Redis 7：Function（Lua 脚本升级）、分片 Pub/Sub、listpack 全面替代 ziplist、多部分 AOF。
- 许可证变更后社区出现 Valkey 等分支，选型时关注所用云厂商/发行版的实际支持情况，不要只看版本号。

### 踩坑清单

- 生产禁用 `KEYS`，用 `SCAN` 游标分批遍历。
- Key 命名统一 `业务:实体:ID:属性`，禁用空格和特殊字符，便于统计和迁移。
- 所有 key 设置 TTL；缓存对象带版本号，结构变更时可批量失效。
- 序列化统一（JSON 或 Hessian2），避免不同语言/版本反序列化失败。
- 布隆过滤器有误判率，判断"不存在"才可信；判断"存在"仍要查缓存/DB。
- 多级缓存要处理**二级失效后一级仍然命中**的问题：通过消息广播或极短的一级 TTL 收敛。
- Redis 是单线程执行命令（6.0 仅网络 IO 多线程），复杂 Lua、大范围 `ZRANGE`、模糊匹配都会阻塞全库。

### 面试高频问法

1. **缓存雪崩、击穿、穿透的区别？** 雪崩是大量 key 同时失效或缓存整体宕机；击穿是单个热点 key 失效；穿透是查询根本不存在的数据。对应解法分别是过期时间随机化 + 高可用、互斥锁/逻辑过期、空值缓存 + 布隆过滤器。
2. **为什么删除缓存而不是更新缓存？** 避免并发写乱序覆盖，同时减少未被读取的无效写入；读时自然加载，逻辑更简单。
3. **Redis 为什么快？** 纯内存操作、单线程避免锁竞争和上下文切换、高效数据结构、IO 多路复用、6.0 后网络 IO 多线程。
4. **如何解决缓存与数据库双写不一致？** 先更新 DB 再删缓存 + 失败重试 + binlog 订阅兜底 + 过期时间兜底；强一致场景不使用缓存。


