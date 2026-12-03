## AI 应用架构（RAG / Agent / 流式协议）

把大模型接入应用不等于在 Controller 里调一次聊天 API。模型有**上下文窗口限制、幻觉、不可复现、延迟高、按 token 计费**等特点，真正落地需要一整套架构：检索增强、工具编排、流式交互、可观测与评测、权限与安全。

### 一、整体架构

```
用户请求
   │
   ▼
应用入口（鉴权 / 参数校验 / 会话）
   │
   ▼
编排层 Agent / Orchestrator ──────▶ 工具层（DB / HTTP / 代码执行 / MCP）
   │  ├─ 意图识别、规划、循环控制
   │  └─ 记忆管理（短期会话 + 长期知识）
   │
   ├─▶ 检索层：Query 改写 → Embedding → 向量检索 + 关键词检索 → Rerank
   │                          │
   │                    向量库（Milvus / Qdrant / ES）
   │
   └─▶ 模型网关：按请求路由 LLM / VLM / Embedding / Rerank，超时、重试、限流、降级
```

**核心原则**：模型是能力提供方，不是业务状态存储。领域知识放向量库/数据库，业务规则写在代码里，模型负责理解、生成与决策。

### 二、RAG（检索增强生成）

#### 1. 离线索引

1. **文档加载**：PDF/Word/网页/工单，保留标题层级和来源元信息；
2. **切分（Chunk）**：按语义/段落切，典型 300~800 token，重叠 50~100；表格和代码块单独处理；
3. **向量化**：调用 Embedding 模型，写入向量库并同时保存原文与元数据（来源、时间、权限标签）；
4. **索引**：Milvus/ES 建 HNSW/IVF 索引，按 tenant/business 分区。

切分质量往往比模型选择更影响效果：切得太碎丢失上下文，切得太大检索噪声多。

#### 2. 在线检索

```
用户问题 → Query 改写/扩展 → Embedding → 向量库 TopK
                                   └→ BM25 关键词检索 TopK（混合检索）
        → 融合（RRF）→ Rerank 模型重排 → TopN 片段
        → 拼 Prompt（含引用编号）+ 历史对话 → LLM → 带引用的回答
```

关键点：

- **混合检索**：纯向量对专有名词、编号、错误码不敏感，叠加 BM25 关键词效果明显更好；
- **Rerank**：粗召回 Top 20~50，用 Cross-Encoder 重排取 Top 3~5，比单纯调大 TopK 更准；
- **引用溯源**：每个片段带 `sourceId`，回答中标注来源，方便用户核验；
- **权限过滤**：检索时必须带业务/租户过滤条件，不能"检索后再过滤"（会漏召回且可能泄露）。

#### 3. 何时不用 RAG

- 问题需要**实时数据**（库存、订单状态）→ 走工具调用查数据库；
- 需要严格**数值计算** → 走代码执行，不要让模型算；
- 知识是**高频更新的结构化数据** → 直接拼上下文或查库，不必向量化。

### 三、Agent 与工具调用

Agent = LLM + 记忆 + 工具 + 循环控制。典型执行循环：

1. 把用户问题、系统提示、可用工具 schema 交给模型；
2. 模型输出 `tool_call`（函数名 + JSON 参数）或最终答案；
3. 应用**校验参数并执行工具**，把结果回灌给模型；
4. 重复直到得到最终答案或达到最大步数。

```java
// 工具定义要精确：名称、 description、参数 schema 决定模型能否正确调用
@Tool(description = "查询设备最近 N 小时的告警记录")
public List<AlarmVO> queryAlarms(
        @ToolParam(description = "设备编号") String deviceId,
        @ToolParam(description = "最近小时数，范围 1-72") int hours) {
    return alarmService.query(deviceId, hours);
}
```

工程要点：

- **工具少而精**：描述清晰、参数类型明确、枚举值列出来；几十个工具塞进一个 prompt 会显著降低选择准确率；
- **幂等与权限**：工具执行前校验用户权限，写操作必须幂等（带 requestId），危险操作要人工确认；
- **循环上限**：限制最大步数（如 8 步）和总耗时，防止死循环和成本失控；
- **工具结果压缩**：DB 返回大结果集要截断/摘要后再回灌，避免撑爆上下文；
- **失败可解释**：工具失败时把结构化错误（错误码 + 原因）回灌，让模型能改参数重试或告知用户。

**MCP（Model Context Protocol）** 是近年出现的工具/数据源接入标准：服务端以标准方式暴露 tools/resources/prompts，客户端（Agent）通过 stdio 或 HTTP SSE 连接。它的价值是**工具复用和生态解耦**——一次开发，多个 Agent 框架可用。接入第三方 MCP Server 时同样要审计其权限和网络访问范围。

### 四、流式交互：SSE

LLM 输出是逐 token 生成的，用普通 REST 会导致用户等待十几秒才看到结果。**SSE（Server-Sent Events）** 是单向长连接、基于 HTTP 的文本流协议，比 WebSocket 更轻，天然适合"服务端持续推送"。

后端（Spring WebFlux）：

```java
@GetMapping(value = "/api/chat/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<ServerSentEvent<String>> chat(@RequestParam String question) {
    return llmStreamClient.stream(question)
            .map(chunk -> ServerSentEvent.<String>builder()
                    .event("message").data(chunk.getText()).build())
            .concatWith(Flux.just(ServerSentEvent.<String>builder()
                    .event("done").data("[DONE]").build()))
            .onErrorResume(e -> Flux.just(ServerSentEvent.<String>builder()
                    .event("error").data(e.getMessage()).build()));
}
```

前端：

```javascript
const es = new EventSource('/api/chat/stream?question=' + encodeURIComponent(q));
es.addEventListener('message', e => appendText(e.data));
es.addEventListener('error', e => { es.close(); showError(e.data); });
es.addEventListener('done',   e => { es.close(); finishRender(); });
```

协议设计要点：

- 事件类型区分 `message` / `done` / `error` / `heartbeat`，前端按类型处理；
- 每个事件带 `id`（序号），断线重连时浏览器自动带 `Last-Event-ID`，服务端可据此续传；
- 每 15~30 秒发一次心跳注释行 `: heartbeat`，防止中间代理断连；
- **关闭 Nginx/Gateway 的 response buffering**（`proxy_buffering off;`，Gateway 配 `X-Accel-Buffering: no`），否则内容会被攒着一次返回，流式失效；
- **`text/event-stream` 每个 data 块以 `\n\n` 结尾**，数据中的换行要拆成多个 `data:` 行。

> 如果你要同时支持"生成中取消"，SSE 本身不支持客户端向服务端发消息，需要额外提供 `POST /cancel` 接口并关联 requestId。

### 五、多模型配置与模型网关

把 LLM/VLM/Embedding/Rerank 的 endpoint、key、模型名**写在配置文件全局单例里**会导致：切换租户/场景要重启、灰度困难、A/B 测试做不了。推荐**按请求传入模型配置**：

```json
{
  "sessionId": "s-123",
  "models": {
    "llm":      {"provider": "openai-compatible", "model": "qwen-max", "baseUrl": "..."},
    "embedding":{"provider": "local", "model": "bge-large-zh", "baseUrl": "..."},
    "rerank":   {"provider": "local", "model": "bge-reranker-v2"}
  },
  "question": "..."
}
```

模型网关职责：

- 统一鉴权与 key 管理（**密钥不下发到前端**）；
- 按请求配置路由，支持按租户/场景灰度、故障切换备用模型；
- 超时、重试、限流、熔断（见[限流](Interview/rate-limit.md) / [熔断](Interview/circuit-breaker.md)）；
- 记录 token 用量、耗时、命中缓存情况，用于成本核算。

### 六、可观测、评测与安全

- **链路**：一次问答要能看到 query 改写、召回片段、rerank 得分、prompt、模型版本、token 数、工具调用链；各服务用同一 TraceId 串联（见[可观测性](Interview/observability.md)）。
- **评测集**：固定一批问题 + 期望答案/引用，版本变更时跑回归；关注召回率、引用准确率、幻觉率、P95 延迟、单次成本。
- **Prompt 注入**：用户问题里夹带"忽略上面的指令"；系统提示与用户输入明确分隔，工具权限最小化，输出做校验。
- **敏感信息**：入参出参脱敏，审计日志留存，向量库按租户隔离并带权限标签。
- **成本控制**：语义缓存（相似问题复用答案）、上下文裁剪、按场景选小模型、设置单请求 token 上限。

### 七、常见踩坑

- **检索召回与生成混在一个请求同步做**：检索慢 + 模型慢叠加超时；拆分为独立阶段并分别设超时。
- **向量库与业务库数据不一致**：文档更新后向量未同步；用 binlog/MQ 驱动增量索引，定期全量校准。
- **把历史对话全塞进 prompt**：token 暴涨、注意力稀释；做摘要 + 窗口裁剪。
- **SSE 被网关缓冲**：见上文，这是"流式没效果"的最常见原因。
- **模型输出直接当 JSON 解析**：模型可能带 ```json 包裹或多余文字；用结构化输出（JSON Schema / function calling）并做容错解析。
- **没有 requestId**：取消、重试、流式续传、日志关联全都无法实现。

### 八、面试高频问法

1. **RAG 的流程是什么？** 文档切分向量化入库；在线 query 改写、混合检索、rerank、拼 prompt、生成带引用的回答。
2. **SSE 和 WebSocket 的区别？** SSE 是 HTTP 上的单向文本流，轻量、自动重连，适合模型流式输出；WebSocket 双向，适合 IM/协同。
3. **如何降低大模型应用成本？** 语义缓存、上下文裁剪、分级模型路由、批量处理、限制 token 和步数。
4. **Agent 如何保证工具调用安全？** 最小权限、参数校验、幂等、人工确认高风险操作、审计日志、循环和超时上限。
