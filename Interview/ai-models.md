## LLM / VLM 模型与选型

把模型当成"一个可替换的 API 端点"是 AI 应用架构的前提：业务代码不应该绑定某个具体模型名。但选型时又必须理解模型能力的边界——上下文长度、工具调用、思考模式、结构化输出、成本，这些直接决定 Agent 和 RAG 能不能跑通。

> 本文出现的模型参数来自厂商公开资料（[DeepSeek-V4 官方公告](https://www.deepseek.com/zh/news/v4-preview/)、[Qwen3.8 官方博客](https://qwen.ai/blog?id=qwen3.8)）。模型迭代很快，具体价格、上下文和 API 名称请以官方文档为准；应用侧通过配置注入模型参数，不要硬编码。

### 一、模型家族与分工

| 类型 | 输入 → 输出 | 在系统中的角色 |
| --- | --- | --- |
| LLM（大语言模型） | 文本 → 文本 | 问答、推理、规划、工具调用 |
| 推理模型 | 文本 → 思维链 + 答案 | 复杂推理、代码、Agent 长程任务 |
| VLM（视觉语言模型） | 图像/视频 + 文本 → 文本 | 截图理解、图表解读、界面操作、文档理解 |
| Embedding | 文本/图像 → 向量 | 语义检索、去重、聚类（见[向量模型与重排模型](Interview/ai-embedding-rerank.md)） |
| Rerank | query + 文档 → 相关分数 | 召回后精排 |
| OCR / 文档解析 | 图片/PDF → 结构化文本 | 扫描件、票据、论文入库（见[OCR 与文档解析](Interview/ai-ocr.md)） |
| 语音模型 | 音频 ↔ 文本 | ASR、TTS、实时语音交互 |

**一个应用通常要组合 3~5 个模型**：生成模型 + Embedding + Rerank + OCR/VLM，而不是只用一个"最大的模型"。

### 二、2026 年前沿模型速览

以国内常用、且官方公开信息的两个系列为例：

| 系列 | 代表型号 | 公开信息要点 | 适用 |
| --- | --- | --- | --- |
| DeepSeek-V4 | `deepseek-v4-pro` / `deepseek-v4-flash` | 1M 上下文标配；Pro 为 1.6T 总参 / 49B 激活，Flash 为 284B / 13B；采用 token 维度压缩 + DSA 稀疏注意力；思考/非思考双模式，`reasoning_effort` 支持 high/max；兼容 OpenAI ChatCompletions 与 Anthropic 接口 | Pro 用于复杂 Agent/推理，Flash 用于高并发低成本任务 |
| Qwen3.8 | Qwen3.8-Max / Qwen3.8-27B | Max 为 2.4T 总参 / 95B 激活，1M 上下文，支持视觉理解；官方公布国内 API 定价与开源权重计划 | 编程/Agent/办公长程任务；27B 适合自部署 |

几个实践结论：

- **参数总量不等于使用成本**：MoE 模型只看激活参数估算推理成本，但要按总参数估算显存占用；
- **1M 上下文是"能装下"，不是"能读懂"**：长上下文依然有注意力稀释、检索干扰和 token 成本问题，该切分检索还是要检索，见[Agent 上下文管理](Interview/ai-context-management.md)；
- **思考模式要按需开**：复杂规划、代码、数学开 thinking；简单分类、抽取、格式化关掉，否则延迟和成本翻倍；
- **工具调用是 Agent 的硬门槛**：选型时必须验证 Function Calling 的稳定性，而不是只看榜单分数。

### 三、选型判断表

| 你的约束 | 倾向 |
| --- | --- |
| 数据不能出内网 | 开源权重自部署（Qwen/DeepSeek 开源版）+ 本地 Embedding/Rerank |
| 调用量小、波动大 | API 按量计费，零运维 |
| 调用量大且稳定 | 自部署摊薄成本，或 API + 缓存 + 批量接口 |
| 需要图片/截图理解 | VLM 或带视觉能力的旗舰模型 |
| 高频简单分类/抽取 | 小模型 + 结构化输出，不要上旗舰 |
| 长程 Agent 任务 | 思考模式 + 工具调用稳定 + 长上下文 + 可恢复会话 |
| 中文为主 | 中文语料表现好的模型 + 中文 Embedding（如 BGE-M3） |

### 四、统一调用层：按请求传入模型配置

```json
{
  "conversationId": "conv-123",
  "model": {
    "provider": "openai-compatible",
    "baseUrl": "https://api.example.com/v1",
    "apiKeyRef": "secret://deepseek-prod",
    "name": "deepseek-v4-flash",
    "thinking": false,
    "temperature": 0.2,
    "maxTokens": 2048
  },
  "messages": [{"role": "user", "content": "..."}]
}
```

要点：

- **apiKeyRef 而不是 apiKey**：前端/业务层传密钥引用，由服务端密钥管理解析，密钥不落库、不下发；
- 统一 OpenAI 兼容协议，切换模型只改 `baseUrl` + `name`，失败时可降级到备用模型；
- 记录实际使用的 `model`、`provider`、token 用量到日志和指标，便于成本归因；
- 参数（temperature、top_p、`reasoning_effort`）按场景设默认值，并允许请求覆盖，但要设白名单和上限。

```java
// 网关侧统一路由，避免业务代码散落 new OpenAiClient()
public ChatResponse chat(ChatRequest req) {
    ModelConfig cfg = modelRouter.resolve(req.getModelRef());  // 租户/场景/灰度
    ChatClient client = clientFactory.get(cfg.getProvider());   // 连接池复用
    return client.chat(cfg, req.getMessages());
}
```

### 五、结构化输出与工具调用

```java
public class SkuExtraction {
    private String skuId;
    private Integer quantity;
    private BigDecimal price;
}
```

- **结构化输出**：优先使用模型原生 JSON Schema / Structured Output 能力，而不是"请用 JSON 回复"再正则解析；
- **工具调用**：Function Calling 由模型返回 `tool_calls`，应用执行后回灌结果；工具描述要精确、参数 schema 要完整；
- 即使声明了结构化输出，也要做**容错解析**（去掉 ```json 包裹、校验必填字段）和失败重试。

### 六、部署形态

| 形态 | 说明 | 适用 |
| --- | --- | --- |
| 闭源/开放 API | 注册即用，按 token 计费 | 原型、中小流量、需要旗舰能力 |
| 开源权重自部署 | vLLM / SGLang / TensorRT-LLM 提供 OpenAI 兼容接口 | 数据合规、高频调用、可定制 |
| 本地轻量运行时 | Ollama / llama.cpp，量化后 CPU/Mac 可跑 | 开发调试、端侧、隐私场景 |

自部署注意：

- 显存 ≈ 权重（按精度）+ KV Cache（并发 × 序列长度）+ 框架开销；MoE 按总参数算权重，按激活参数算算力；
- 量化（AWQ/GPTQ/FP8）能显著降低显存，但可能损失精度，要用评测集验证；
- 连续批处理（continuous batching）+ Prefix Cache 是吞吐量关键；服务要做 warmup，避免首个请求冷启动超时；
- 多实例要按 GPU 型号和显存设置 `gpu-memory-utilization`、`max-model-len`，避免 OOM。

### 七、成本与性能

- **Token 成本 = 输入 token × 输入单价 + 输出 token × 输出单价**；长 prompt、长思维链、大上下文都会放大成本；
- **缓存命中**通常有折扣（隐式前缀缓存 / 显式 Cache），把系统提示、固定知识放前面可复用；
- **批量接口**适合离线任务，价格通常更低；
- 监控三个指标：**P95 首 token 延迟（TTFT）**、**每输出 token 延迟（TPOT）**、**单次任务总成本**。

### 八、常见踩坑

- **在前端硬编码模型名和密钥**：密钥泄露、切换模型要发版；统一走服务端网关。
- **把所有请求都打到旗舰模型**：分类、抽取、改写用小模型即可，成本可差一个数量级。
- **把 1M 上下文当"不用 RAG 了"**：检索仍然更便宜、更可控，见[向量数据库](Interview/ai-vector-db.md)。
- **思维链内容直接展示给用户**：可能包含内部推理和不稳定表述；只展示最终答案（除非产品明确要求）。
- **模型升级不做回归**：同一 prompt 在新模型上行为可能变化；用固定评测集对比后再切流量，见[Agent / RAG 评测](Interview/ai-evaluation.md)。
- **忽略限流 429 和长尾超时**：网关必须做重试、退避、熔断和备用模型切换。

### 九、面试高频问法

1. **如何为一个业务选择模型？** 先按任务能力（推理/多模态/工具调用/结构化）筛选，再按数据合规、并发、成本、上下文长度取舍，最后用评测集验证。
2. **MoE 模型的显存和算力怎么估？** 显存看总参数，算力看激活参数；KV Cache 随并发和序列长度增长。
3. **为什么要做统一模型网关？** 解耦业务与具体模型，支持灰度、降级、成本归因、密钥管理和统一限流。
4. **长上下文模型能替代 RAG 吗？** 不能，长上下文成本高且存在注意力稀释；RAG 提供可追溯、可过滤、成本可控的知识注入。
