## 分布式锁

单机用 `synchronized` / ReentrantLock 即可，跨进程竞争共享资源（扣库存、防重复提交、定时任务只跑一个节点、缓存重建）时需要分布式锁。

### 一、一把合格的锁要满足什么

| 特性 | 说明 |
| --- | --- |
| 互斥 | 同一时刻只有一个客户端持有 |
| 防死锁 | 异常/宕机时锁能自动释放（过期时间） |
| 可重入 | 同一线程/客户端可再次获取 |
| 高可用 | 锁服务部分节点故障仍可用 |
| 性能 | 加锁/释放延迟可接受 |
| 公平性（可选） | 按申请顺序获得 |

### 二、方案对比

| 方案 | 实现 | 优点 | 缺点 |
| --- | --- | --- | --- |
| DB 唯一索引 | 插入唯一键，删除释放 | 简单，无需新组件 | 无自动过期，死锁需清理；性能差 |
| DB 行锁 | `SELECT ... FOR UPDATE` | 强一致，事务语义 | 连接占用；锁释放依赖事务 |
| DB 乐观锁 | `version` 字段 CAS 更新 | 无锁等待，性能好 | 冲突高时重试多；不适合长事务 |
| Redis SETNX | `SET key value NX EX` | 简单、高性能 | 过期时间与业务执行时间难匹配；主从切换丢锁 |
| Redisson | SETNX + 看门狗 + 可重入 | 工程化最完整 | 依赖 Redis 可用性 |
| Redlock | 多个独立 Redis 节点多数派 | 抗单点故障 | 争议大，依赖时钟，性能低 |
| ZooKeeper | 临时顺序节点 + Watch | 强一致，自动释放 | 写性能低，羊群效应需处理 |
| etcd | Lease + Revision + CAS | 强一致（Raft），带事务 | 运维复杂度，Java 生态一般 |

### 三、Redis 分布式锁的正确姿势

#### 演进过程

```redis
# 1. 错误示例：SETNX + EXPIRE 两条命令，中间崩溃导致锁永不过期
SETNX lock:order:1001 1
EXPIRE lock:order:1001 30

# 2. 正确：单条原子命令，value 必须唯一（用于校验持有者）
SET lock:order:1001 <uuid> NX EX 30

# 3. 释放：先比对 value 再删，必须 Lua 原子执行
if redis.call('GET', KEYS[1]) == ARGV[1] then
    return redis.call('DEL', KEYS[1])
else
    return 0
end
```

value 用 UUID 的原因：**防止误删别人的锁**。线程 A 持锁超时（30s）后锁被自动释放，线程 B 拿到锁；此时 A 执行完直接 `DEL`，删掉的是 B 的锁。

#### Java 实现骨架

```java
public boolean tryLock(String key, String requestId, int expireSeconds) {
    String result = redisTemplate.execute((RedisCallback<String>) conn ->
            conn.set(key.getBytes(StandardCharsets.UTF_8),
                    requestId.getBytes(StandardCharsets.UTF_8),
                    Expiration.from(expireSeconds, TimeUnit.SECONDS),
                    RedisStringCommands.SetOption.SET_IF_ABSENT));
    return "OK".equals(result);
}

public boolean unLock(String key, String requestId) {
    String script =
        "if redis.call('get', KEYS[1]) == ARGV[1] then " +
        "  return redis.call('del', KEYS[1]) " +
        "else return 0 end";
    Long result = redisTemplate.execute(new DefaultRedisScript<>(script, Long.class),
            Collections.singletonList(key), requestId);
    return Long.valueOf(1L).equals(result);
}
```

#### 超时怎么办：看门狗

固定过期时间无法适配不确定的业务耗时。Redisson 的 `RLock` 默认 30 秒租约，并启动后台定时任务每 10 秒续期到 30 秒（看门狗）， JVM 宕机后无人续期，锁自动过期。

```java
RLock lock = redissonClient.getLock("lock:order:" + orderId);
try {
    // waitTime=5s 获取锁等待；leaseTime=-1 启用看门狗自动续期
    boolean locked = lock.tryLock(5, -1, TimeUnit.SECONDS);
    if (!locked) {
        throw new BusinessException("重复提交");
    }
    doBusiness();
} finally {
    if (lock.isHeldByCurrentThread()) {   // 必须判断，避免误释放
        lock.unlock();
    }
}
```

指定 `leaseTime` 后看门狗**不会**生效，锁到期自动释放——业务耗时必须小于 leaseTime。

### 四、Redlock 争议

Redlock 思路：向 N（通常 5）个**互相独立**的 Redis 主节点依次申请锁，超过半数（3 个）成功且总耗时小于锁有效期才算获取成功。

争议点（Martin Kleppmann vs Redis 作者 antirez）：

- GC 停顿或网络延迟可能导致客户端认为持锁时锁已过期，另一个客户端已获取锁；
- 依赖多个节点的时钟基本一致，时钟跳变会破坏安全性；
- 故障恢复后节点重启但锁状态丢失。

**工程建议**：能用单 Redis 主节点 + 从节点 + 看门狗满足的场景，不必上 Redlock；对一致性要求极高的资源，用 ZooKeeper/etcd 等 CP 系统，或在业务层加 fencing token。

### 五、Fencing Token（栅栏令牌）

即使锁因过期被别人拿到，也要阻止旧持有者继续写入：

1. 获取锁时同时拿到一个**单调递增的 token**（如 Redis INCR 或数据库自增）；
2. 访问共享资源（DB）时带上 token；
3. 资源端拒绝 token 小于已接受最大 token 的请求。

```sql
UPDATE inventory SET stock = stock - 1, last_token = 42
WHERE sku_id = 1001 AND last_token < 42;
```

这是解决"锁过期但业务还在跑"的终极方案，代价是资源端要能校验 token。

### 六、ZooKeeper 实现要点

- 在锁节点下创建**临时顺序节点**；
- 序号最小的获得锁，其余监听前一个节点删除事件（避免惊群）；
- 客户端会话断开后临时节点自动删除，锁释放；
- 优点：强一致、不会因业务超时被别人抢锁；缺点：写性能低、要处理连接抖动导致的会话过期。

### 七、常见踩坑

- **过期时间拍脑袋**：业务耗时超过租约导致并发执行；要么用看门狗，要么必须做 fencing。
- **`DEL` 前不校验 value**：误删他人锁，比不加锁更危险。
- **锁粒度太粗**：整个商品维度一把锁，不同 SKU 互相阻塞；按业务主键加锁。
- **加锁失败不释放已占资源**：tryLock 部分成功后异常退出，要用 try-finally 完整释放。
- **Redis 主从切换丢锁**：主节点写锁成功后未同步给从库就宕机，从库升主后锁消失；强一致场景用 CP 方案。
- **锁内长事务**：持锁期间做 RPC/大事务，放大故障面；锁内只做最小关键操作。
- **不可重入导致自死锁**：同一线程递归调用加锁方法；用 Redisson 或自己维护 `value = requestId + threadId` 的重入计数。

### 八、面试高频问法

1. **Redis 分布式锁怎么实现？** `SET key uuid NX EX` 加锁，Lua 校验 uuid 后删除释放，配合看门狗续期，重要资源加 fencing token。
2. **为什么不能 SETNX + EXPIRE 两条命令？** 非原子，中间崩溃导致锁无过期时间，死锁。
3. **Redlock 可靠吗？** 有争议，依赖时钟和节点独立性；多数生产场景单节点 + 看门狗足够，强一致用 ZK/etcd。
4. **业务执行时间超过锁过期时间怎么办？** 看门狗续期 + fencing token + 业务幂等三重保障。
