## 向量数据库：ElasticSearch 与 Milvus

向量库负责"按语义找相似内容"，是 RAG 的召回层。选型时最容易踩的坑是把它当普通数据库用：只看能不能存向量，忽略过滤、混合检索、索引参数和一致性，结果上线后召回率不达标。

### 一、基本原理

- **向量**：Embedding 模型输出的定长浮点数组（常见 768/1024/1536/3072 维）；
- **距离**：余弦相似度（需归一化）、内积（IP）、欧氏距离（L2）；
- **ANN 索引**：近似最近邻，牺牲极小召回率换取数量级的性能提升。

| 索引 | 原理 | 特点 |
| --- | --- | --- |
| FLAT | 暴力计算 | 100% 准确，数据量大时慢 |
| IVF / IVF-PQ | 聚类倒排 + 乘积量化 | 内存省，需调 `nlist`/`nprobe`，有量化损失 |
| HNSW | 分层可导航小世界图 | 召回高、查询快，内存占用大，需调 `M`/`efConstruction`/`efSearch` |
| DiskANN | 图索引 + 磁盘 | 超大向量集，SSD 友好 |

经验：**百万级以内优先 HNSW**，参数从 `M=16`、`efConstruction=200`、`efSearch=64~128` 起步，用评测集调召回/延迟平衡。

### 二、ES 与 Milvus 对比

| 维度 | ElasticSearch | Milvus |
| --- | --- | --- |
| 定位 | 搜索引擎，向量是增强能力 | 专用向量数据库 |
| 向量索引 | HNSW、INT8/4 量化、BBQ | HNSW、IVF、DiskANN、PQ 等，选择更多 |
| 标量过滤 | 极强（倒排 + 过滤缓存） | 支持，但复杂过滤能力弱于 ES |
| 混合检索 | 原生 BM25 + kNN + RRF，一站式 | 需外接稀疏检索或自建融合 |
| 多向量/稀疏向量 | 支持有限 | 支持稀疏向量、多向量、多模态 |
| 分片与扩展 | 成熟，运维体系完善 | 存算分离，组件较多（query/node/data 等） |
| 适用 | 已有 ES 栈、需要关键词 + 语义混合、复杂过滤 | 千万/亿级纯向量、需要多种索引和多模态 |

**选型结论**：

- 已有 ES、查询以"关键词 + 语义"混合为主 → 用 ES 的 `dense_vector` + kNN，少一个组件；
- 纯向量规模大、需要多向量/稀疏向量、想细调索引 → Milvus；
- 小规模原型（几万条）直接用 PGVector / SQLite 扩展即可，别一上来就上集群。

### 三、ES 示例（Java）

ES 8.x 推荐使用官方 **Java API Client**（`co.elastic.clients:elasticsearch-java`）。ES 7.x 项目用 `RestHighLevelClient` 或 Spring Data Elasticsearch，思路相同。

```xml
<dependency>
    <groupId>co.elastic.clients</groupId>
    <artifactId>elasticsearch-java</artifactId>
    <version>${elasticsearch.version}</version>
</dependency>
<dependency>
    <groupId>com.fasterxml.jackson.core</groupId>
    <artifactId>jackson-databind</artifactId>
</dependency>
```

#### 1. 客户端初始化（单例）

```java
@Configuration
public class EsClientConfig {
    @Bean(destroyMethod = "close")
    public ElasticsearchClient elasticsearchClient() {
        RestClient restClient = RestClient.builder(
                new HttpHost("192.168.56.200", 9200, "http")).build();
        ElasticsearchTransport transport = new RestClientTransport(
                restClient, new JacksonJsonpMapper());
        return new ElasticsearchClient(transport);
    }
}
```

#### 2. 创建索引（dense_vector + HNSW）

```java
public void createIndex(ElasticsearchClient esClient) throws IOException {
    esClient.indices().create(c -> c
        .index("knowledge-index")
        .mappings(m -> m
            .properties("text", p -> p.text(t -> t))
            .properties("embedding", p -> p.denseVector(d -> d
                .dims(1024)
                .index(true)
                .similarity(Similarity.Cosine)
                .indexOptions(io -> io.hnsw(h -> h.m(16).efConstruction(200)))))
            .properties("tenantId", p -> p.keyword(k -> k))
            .properties("source", p -> p.keyword(k -> k))
            .properties("updatedAt", p -> p.date(d -> d))
        )
    );
}
```

> 高层 builder 的方法名在各小版本间可能微调；如果版本不匹配，用低层 `RestClient` 直接发等价 JSON（`PUT /knowledge-index`，body 中 `dense_vector` 的 `dims/similarity/index_options` 与上面一一对应），接口稳定不会变。

#### 3. kNN 检索（带租户过滤）

```java
public List<Hit<KnowledgeDoc>> knnSearch(ElasticsearchClient esClient,
                                         List<Float> queryVector,
                                         String tenantId) throws IOException {
    SearchResponse<KnowledgeDoc> response = esClient.search(s -> s
        .index("knowledge-index")
        .knn(k -> k
            .field("embedding")
            .queryVector(queryVector)
            .k(50)                     // 每个分片返回 50 个
            .numCandidates(200)        // 每个分片考察 200 个候选，越大越准也越慢
            .filter(f -> f.term(t -> t.field("tenantId").value(tenantId))))
        .size(10),
        KnowledgeDoc.class);

    return response.hits().hits();
}
```

要点：`queryVector` 的维度必须与索引 `dims` 一致、`filter` 在 knn 内部（检索阶段生效，不是查完再过滤）。

#### 4. 混合检索（kNN + BM25 后用应用侧 RRF 融合）

```java
public List<KnowledgeDoc> hybridSearch(ElasticsearchClient esClient,
                                       String keyword,
                                       List<Float> queryVector,
                                       String tenantId) throws IOException {
    // 1) 向量召回
    SearchResponse<KnowledgeDoc> knn = esClient.search(s -> s
        .index("knowledge-index")
        .knn(k -> k.field("embedding").queryVector(queryVector)
                   .k(50).numCandidates(200)
                   .filter(f -> f.term(t -> t.field("tenantId").value(tenantId))))
        .size(50), KnowledgeDoc.class);

    // 2) 关键词召回
    SearchResponse<KnowledgeDoc> bm25 = esClient.search(s -> s
        .index("knowledge-index")
        .query(q -> q.bool(b -> b
            .must(m -> m.match(mm -> mm.field("text").query(keyword)))
            .filter(f -> f.term(t -> t.field("tenantId").value(tenantId)))))
        .size(50), KnowledgeDoc.class);

    // 3) RRF 融合（k=60）
    Map<String, Double> scores = new HashMap<>();
    mergeRrf(scores, knn.hits().hits(), 60);
    mergeRrf(scores, bm25.hits().hits(), 60);

    return scores.entrySet().stream()
        .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
        .limit(10)
        .map(e -> hitById(knn, bm25, e.getKey()))
        .filter(Objects::nonNull)
        .collect(Collectors.toList());
}

private void mergeRrf(Map<String, Double> scores, List<Hit<KnowledgeDoc>> hits, int k) {
    for (int i = 0; i < hits.size(); i++) {
        String id = hits.get(i).id();
        scores.merge(id, 1.0 / (k + i + 1), Double::sum);
    }
}
```

`KnowledgeDoc` 是业务 POJO（含 `text`、`tenantId`、`source`、`updatedAt` 字段）；生产环境建议在 RRF 后再接 Rerank 模型精排，见[向量模型与重排模型](Interview/ai-embedding-rerank.md)。

### 四、Milvus 示例（Java）

使用官方 `MilvusClientV2`（`io.milvus:milvus-sdk-java` v2）：

```xml
<dependency>
    <groupId>io.milvus</groupId>
    <artifactId>milvus-sdk-java</artifactId>
    <version>${milvus.sdk.version}</version>
</dependency>
```

```java
import io.milvus.v2.client.ConnectConfig;
import io.milvus.v2.client.MilvusClientV2;
import io.milvus.v2.common.DataType;
import io.milvus.v2.common.IndexParam;
import io.milvus.v2.service.collection.request.AddFieldReq;
import io.milvus.v2.service.collection.request.CreateCollectionReq;
import io.milvus.v2.service.collection.request.LoadCollectionReq;
import io.milvus.v2.service.vector.request.SearchReq;
import io.milvus.v2.service.vector.response.SearchResp;

@Bean(destroyMethod = "close")
public MilvusClientV2 milvusClient() {
    ConnectConfig config = ConnectConfig.builder()
        .uri("http://192.168.56.200:19530")
        .token("root:your-password")          // 生产用密钥管理，别硬编码
        .build();
    return new MilvusClientV2(config);
}

public void createCollection(MilvusClientV2 client) {
    CreateCollectionReq.CollectionSchema schema = MilvusClientV2.CreateSchema();
    schema.addField(AddFieldReq.builder()
        .fieldName("id").dataType(DataType.VarChar)
        .maxLength(64).isPrimaryKey(true).autoID(false).build());
    schema.addField(AddFieldReq.builder()
        .fieldName("tenant_id").dataType(DataType.VarChar).maxLength(64).build());
    schema.addField(AddFieldReq.builder()
        .fieldName("text").dataType(DataType.VarChar).maxLength(8192).build());
    schema.addField(AddFieldReq.builder()
        .fieldName("embedding").dataType(DataType.FloatVector).dimension(1024).build());

    client.createCollection(CreateCollectionReq.builder()
        .collectionName("knowledge")
        .collectionSchema(schema)
        .indexParams(Collections.singletonList(IndexParam.builder()
            .fieldName("embedding")
            .indexType(IndexParam.IndexType.HNSW)
            .metricType(IndexParam.MetricType.COSINE)
            .extraParams(Map.of("M", 16, "efConstruction", 200))
            .build()))
        .build());

    client.loadCollection(LoadCollectionReq.builder()
        .collectionName("knowledge").build());   // 不 load 无法检索
}

public SearchResp search(MilvusClientV2 client, List<Float> queryVector, String tenantId) {
    return client.search(SearchReq.builder()
        .collectionName("knowledge")
        .data(List.of(queryVector))              // 注意是 List<List<Float>>
        .annsField("embedding")
        .filter("tenant_id == '" + tenantId + "'")  // 标量过滤随检索一起下发
        .limit(10)                               // 旧版 SDK 用 topK(10)
        .outputFields(List.of("text", "tenant_id"))
        .searchParams(Map.of("ef", 128))         // 检索时探索的图节点数
        .build());
}
```

多租户建议把 `tenant_id` 设为 partition key：在 `AddFieldReq.builder()` 上加 `.partitionKey(true)`（Milvus 2.4+ 支持），让同一租户的数据落在同一分区，过滤时不用全集合扫描。示例中用字符串拼接 filter，生产环境必须做转义/白名单，避免过滤表达式注入。

### 五、设计与运维要点

**1. 维度与模型绑定**

集合/索引的 `dims` 必须与 Embedding 模型输出一致。换模型必须新建集合并全量重灌，不能混写。

**2. 过滤必须前置**

在检索请求里带标量过滤，而不是"先取 TopK 再在应用里过滤"。后者会出现召回 10 条过滤后只剩 1 条的尴尬。ES 的 `filter`、Milvus 的 `expr` 都是在 ANN 阶段生效。

**3. 元数据设计**

每条向量至少带：`source`（来源）、`docId`、`chunkId`、`heading`、`updatedAt`、`permission/tenantId`。元数据用于引用溯源、权限隔离、按时间范围过滤和失效删除。

**4. 容量估算**

```
原始向量 ≈ 向量数 × 维度 × 4 字节
HNSW 图开销 ≈ 原始向量 × 1.5~2 倍
总容量 ≈ (原始向量 + 索引开销) × 副本数 × 1.2（余量）
```

例：100 万条 × 1024 维 × 4B ≈ 4GB 原始，HNSW 后约 10GB，双副本约 20GB，还要预留文本和倒排索引空间。

**5. 删除与更新**

- 按 `docId` 批量删除旧版本再写入新版本，避免同一文档多版本同时被召回；
- 文档更新后必须同步重新计算向量，否则检索命中的是旧文本；
- Milvus 删除是逻辑删除，需要 compact 才能回收空间。

**6. 一致性**

Milvus 提供不同 consistency level（Bounded / Session / Strong），写入后立即可读要选 Strong 但有性能代价；RAG 场景通常 Bounded 足够。ES 默认近实时（refresh 间隔 1s）。

**7. 监控**

- 召回率（用固定评测集定期跑）；
- 查询 P95 延迟、QPS、错误率；
- 索引内存、segment/compact 状态；
- 数据量增长与磁盘水位。

### 六、常见踩坑

- **向量未归一化却用 COSINE/IP**：相似度计算错误；入库前统一归一化并固定距离度量。
- **`efSearch`/`nprobe` 太小**：延迟低但召回差；用评测集调，不要凭感觉。
- **先召回后过滤**：见上文，结果条数不足。
- **索引没 load 就查询（Milvus）**：报 collection not loaded；建索引后必须调用 `loadCollection(...)`。
- **ES `dims` 与模型不一致**：写入直接失败；在配置里把模型名与维度绑定校验。
- **一个文档多版本共存**：检索出重复且矛盾的内容；按 `docId` 删除旧版本。
- **忽略权限过滤**：不同租户/部门能看到彼此的向量内容；过滤必须在服务端强制注入，不能由图模型自行生成。
- **把向量库当主存储**：向量库不适合做权威数据源，原文要存对象存储/DB，向量库只存索引 + 必要元数据。

### 七、面试高频问法

1. **HNSW 的核心参数怎么调？** `M` 影响图连通性和内存，`efConstruction` 影响建索引质量，`efSearch` 影响查询召回与延迟；用评测集找平衡点。
2. **ES 和 Milvus 怎么选？** ES 强在关键词 + 向量混合与复杂过滤，Milvus 强在纯向量规模和索引多样性。
3. **为什么过滤要前置？** 后过滤会让 TopK 结果被大量剔除，实际召回数不足，且浪费计算。
4. **换 Embedding 模型要做什么？** 维度校验、重建索引、全量重新向量化、重新评测召回率。
