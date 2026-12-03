## Netty

Netty 是一个**异步事件驱动的网络应用框架**，封装了 JDK NIO 的复杂度，提供高性能、可扩展的 TCP/UDP 服务器与客户端实现。Dubbo、RocketMQ、Kafka 客户端、Elasticsearch、Zookeeper、各类 IM/网关都在用它。

### 一、I/O 模型演进

| 模型 | 线程模型 | 特点 |
| --- | --- | --- |
| BIO | 一连接一线程 | 简单，并发高时线程爆炸 |
| NIO | 一个 Selector 轮询多个 Channel | 同步非阻塞，一个线程管理多连接 |
| AIO | 系统完成后回调 | 真正的异步 IO，Linux 支持有限，Netty 未采用 |

NIO 三大件：

- **Channel**：类似传统 socket，支持非阻塞读写；
- **Buffer**：字节缓冲区（Netty 用 ByteBuf 替代 ByteBuffer）；
- **Selector**：多路复用器，一个线程监听多个 Channel 的就绪事件。

### 二、Reactor 线程模型

```
单线程 Reactor：    1 个线程 负责 accept + 读写 + 业务处理
多线程 Reactor：    1 个 accept 线程 + N 个 IO 线程（读写在 IO 线程，业务可丢业务线程池）
主从 Reactor：      1 个 boss 线程组 accept + N 个 worker 线程组处理读写 + 业务线程池
```

Netty 推荐**主从多线程模型**：

```java
EventLoopGroup bossGroup = new NioEventLoopGroup(1);     // 接受连接
EventLoopGroup workerGroup = new NioEventLoopGroup();    // 默认 2 × CPU 核数线程

ServerBootstrap bootstrap = new ServerBootstrap();
bootstrap.group(bossGroup, workerGroup)
         .channel(NioServerSocketChannel.class)
         .option(ChannelOption.SO_BACKLOG, 1024)          // 全连接队列
         .childOption(ChannelOption.TCP_NODELAY, true)    // 关闭 Nagle，降低延迟
         .childOption(ChannelOption.SO_KEEPALIVE, true)
         .childOption(ChannelOption.ALLOCATOR, PooledByteBufAllocator.DEFAULT)
         .childHandler(new ChannelInitializer<SocketChannel>() {
             @Override
             protected void initChannel(SocketChannel ch) {
                 ChannelPipeline p = ch.pipeline();
                 p.addLast(new IdleStateHandler(60, 30, 0, TimeUnit.SECONDS));
                 p.addLast(new LengthFieldBasedFrameDecoder(1024 * 1024, 0, 4, 0, 4));
                 p.addLast(new StringDecoder(CharsetUtil.UTF_8));
                 p.addLast(new StringEncoder(CharsetUtil.UTF_8));
                 p.addLast(new ServerHandler());
             }
         });

ChannelFuture future = bootstrap.bind(8080).sync();
future.channel().closeFuture().sync();   // 优雅关闭时 finally 中 shutdownGracefully()
```

`EventLoop` 是单线程执行器，一个 Channel 注册后**始终由同一个 EventLoop 处理**，因此 ChannelHandler 中的普通状态不需要额外同步（除非 `@Sharable` 被多个 Channel 共享）。

### 三、ChannelPipeline 与 Handler

```
入站 Inbound：  head → decoder → decoder → businessHandler → tail
出站 Outbound： tail → encoder → encoder → head（方向相反）
```

- `ChannelInboundHandlerAdapter`：处理读事件、连接激活、异常；
- `ChannelOutboundHandlerAdapter`：处理写、flush、bind 等出站动作；
- `ChannelHandlerContext`：Handler 之间的上下文，可 `ctx.fireChannelRead(msg)` 传给下一个入站 Handler；
- `@Sharable`：无状态 Handler 可加此注解被多个 Channel 共享，**有状态的一定不能加**。

自定义 Handler：

```java
public class ServerHandler extends ChannelInboundHandlerAdapter {
    @Override
    public void channelRead(ChannelHandlerContext ctx, Object msg) {
        String request = (String) msg;
        ctx.writeAndFlush("ACK:" + request);     // 走出站编码器
    }

    @Override
    public void exceptionCaught(ChannelHandlerContext ctx, Throwable cause) {
        log.error("channel exception", cause);
        ctx.close();                              // 异常必须关闭连接，避免资源泄漏
    }
}
```

**Handler 里绝不能做阻塞操作**（查 DB、同步 RPC、Thread.sleep），会卡住整个 EventLoop，导致该线程上所有连接全部停顿。耗时任务要提交到业务线程池：

```java
private static final ExecutorService BIZ_POOL =
        new ThreadPoolExecutor(16, 32, 60, TimeUnit.SECONDS,
                new LinkedBlockingQueue<>(1000));

@Override
public void channelRead(ChannelHandlerContext ctx, Object msg) {
    BIZ_POOL.execute(() -> {
        Object result = heavyBusiness(msg);
        ctx.writeAndFlush(result);       // 跨线程写回，Netty 会调度回 EventLoop
    });
}
```

### 四、ByteBuf 与零拷贝

ByteBuf 维护两个索引：

```
+-----------+-------------------+-----------+
| discardable |   readable        | writable |
+-----------+-------------------+-----------+
            readerIndex        writerIndex       capacity
```

- `readBytes()` 移动 readerIndex，`writeBytes()` 移动 writerIndex；
- `discardReadBytes()` 回收已读空间（会移动内存）；`clear()` 只复位索引；
- 池化分配器 `PooledByteBufAllocator.DEFAULT` 减少 GC 与内存分配开销。

零拷贝在 Netty 中有几层含义：

1. `CompositeByteBuf` 把多个 Buffer 逻辑组合，不实际拷贝合并；
2. `slice()` / `duplicate()` 共享底层内存，只创建视图；
3. `FileRegion` 通过 `transferTo`（底层 sendfile）直接把文件发到 Socket，避免内核态/用户态拷贝。

ByteBuf 是**引用计数**对象：责任链中传递时由最后一环负责 `ReferenceCountUtil.release(msg)`；`SimpleChannelInboundHandler` 会自动释放。`-Dio.netty.leakDetection.level=paranoid` 可开启泄漏检测（性能有损耗，仅测试环境）。

### 五、粘包拆包

TCP 是字节流协议，不保留消息边界。多次 write 可能被合并成一个包（粘包），一个大包可能被拆成多次读取（拆包）。

| 解码器 | 做法 |
| --- | --- |
| `FixedLengthFrameDecoder` | 固定长度消息 |
| `LineBasedFrameDecoder` | 以 `\n` 或 `\r\n` 分隔 |
| `DelimiterBasedFrameDecoder` | 自定义分隔符 |
| `LengthFieldBasedFrameDecoder` | 消息头带长度字段（最通用） |

自定义协议常用结构：

```
+--------+--------+--------+--------+------------------+
| 魔数4B | 版本1B | 类型1B | 长度4B |  body (length B) |
+--------+--------+--------+--------+------------------+
```

`LengthFieldBasedFrameDecoder(maxFrameLength, lengthFieldOffset, lengthFieldLength, lengthAdjustment, initialBytesToStrip)` 中：

- `lengthFieldOffset=6`、`lengthFieldLength=4`（长度字段从第 6 字节开始，占 4 字节）；
- `initialBytesToStrip=10`（去掉整个头，只把 body 传给后续 Handler）；
- `lengthAdjustment` 用于长度字段只表示 body 长度时补偿头部字节数。

如果不在协议中带长度，就必须在业务层自己攒包，但很容易出错——**协议设计阶段就要定义长度字段**。

### 六、心跳与空闲检测

```java
pipeline.addLast(new IdleStateHandler(60, 30, 0, TimeUnit.SECONDS));
pipeline.addLast(new HeartbeatHandler());
```

```java
public class HeartbeatHandler extends IdleStateEventReader {
    @Override
    public void userEventTriggered(ChannelHandlerContext ctx, Object evt) {
        if (evt instanceof IdleStateEvent) {
            IdleState state = ((IdleStateEvent) evt).state();
            if (state == IdleState.READER_IDLE) {
                ctx.close();                      // 长时间没有读到数据，判定对端失联
            } else if (state == IdleState.WRITER_IDLE) {
                ctx.writeAndFlush(PING);          // 写空闲时发心跳包
            }
        }
    }
}
```

应用层心跳比 TCP KeepAlive 更可靠（KeepAlive 默认 2 小时且受系统配置影响）。分布式场景还要考虑：心跳间隔 × 重试次数 < 注册中心的服务摘除时间，否则会出现"连接还在但服务已被摘除"的窗口。

### 七、常见踩坑

- **Handler 里阻塞 EventLoop**：一个慢请求拖垮同 EventLoop 上的所有连接。
- **ByteBuf 泄漏**：自定义 Handler 读了 msg 但不 release；测试环境开启泄漏检测。
- **解码器状态非线程安全**：`@Sharable` 加在有内部状态的解码器上，多 Channel 共享后数据错乱。
- **半包处理错误**：直接强转 msg 为业务对象，没先用解码器；大包超过 `maxFrameLength` 抛 `TooLongFrameException` 要关闭连接。
- **写缓冲区无限增长**：对端消费慢导致 Outbound 缓冲堆积；设置 `WRITE_BUFFER_WATER_MARK` 高/低水位，在 `channelWritabilityChanged` 中暂停读取。
- **优雅关闭缺失**：直接 `System.exit` 导致在途消息丢失；调用 `shutdownGracefully()` 并等待。
- **ChannelFuture 不处理异常**：`sync()` 抛异常未捕获，主线程退出；生产用回调 `addListener` 统一处理。

### 八、面试高频问法

1. **Netty 的线程模型？** 主从 Reactor：boss 线程组 accept，worker 线程组处理 Channel 读写，业务耗时任务丢业务线程池；一个 Channel 绑定固定 EventLoop。
2. **Netty 零拷贝体现在哪？** CompositeByteBuf 合并视图、slice 共享内存、FileRegion + sendfile 直接从文件传到 Socket。
3. **TCP 粘包拆包怎么处理？** 协议中带长度字段，用 `LengthFieldBasedFrameDecoder` 解码；或固定长度/分隔符。
4. **Netty 为什么高性能？** NIO 多路复用 + Reactor 线程模型、池化 ByteBuf、零拷贝、串行化设计减少锁竞争、高效编解码。
