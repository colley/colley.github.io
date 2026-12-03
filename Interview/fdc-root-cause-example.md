## FDC 告警根因分析：端到端示例

前面的[本体建模与知识图谱](Interview/ai-ontology.md)讲了模式层怎么设计，这篇把它落到一次具体的告警分析上：从告警事件出发，结合图谱、时序数据、历史 Case 和向量检索，产出可解释的根因结论。

> 文中的设备号、SVID、阈值、Case 编号均为**示例**，用于说明推理链路；字段口径请按实际数据库和业务需求确认。

### 一、场景与输入

- 产线：`CMP300`
- 设备：`12CMP8Q01`，腔体 `CH01`
- 制程类型：`VDR_CMP_M`
- 告警：`ALARM-20261201-001`，`2026-12-01 10:00:05`，`HIGH`
- 触发原因：`SVID=1` 压力值连续 3 点超阈值 `3.0`

采样数据（示意）：

| 时间 | toolId | chamberId | processType | svid | value | threshold |
| --- | --- | --- | --- | --- | --- | --- |
| 10:00:00 | 12CMP8Q01 | CH01 | VDR_CMP_M | 1 | 2.91 | 3.0 |
| 10:00:01 | 12CMP8Q01 | CH01 | VDR_CMP_M | 1 | 3.05 | 3.0 |
| 10:00:02 | 12CMP8Q01 | CH01 | VDR_CMP_M | 1 | 3.12 | 3.0 |
| 10:00:03 | 12CMP8Q01 | CH01 | VDR_CMP_M | 1 | 3.20 | 3.0 |

历史 Case（MySQL 中，示意）：

| caseId | 现象 | rootCause | remediation |
| --- | --- | --- | --- |
| CASE-20261120-007 | 同腔体 SVID1 压力漂移 | 压力传感器校准偏差 | 校准传感器并复测趋势 |
| CASE-20261105-012 | 多腔体 SVID1 同时偏高 | 供气压力波动 | 检查供气管路 |
| CASE-20261018-003 | SVID7 研磨速率异常 | 研磨垫磨损 | 更换研磨垫 |

目标是产出：**根因结论 + 证据路径 + 置信度 + 处置建议**，而不是只给一句“参数异常”。

### 二、整体链路

```text
告警事件
  → 实体识别与对齐（设备 / 腔体 / 制程 / SVID）
  → 图谱上下文查询（同腔体、同参数、同制程的历史关联）
  → 向量检索相似 Case（语义召回，带租户和制程过滤）
  → 证据融合与打分（时间、空间、跨设备对比、案例命中）
  → LLM 生成结构化报告
  → 人工确认后沉淀为 Case（MySQL + Milvus）
```

每一步都要能单独验证：图谱查出来的是**确定的关系**，向量召回的是**相似现象**，打分负责把两者变成可比较的证据。

### 三、第一步：图谱查上下文

沿用本体设计里的类和关系，属性图中用大写命名（如 `BELONGS_TO_LINE`、`HAS_CHAMBER`）。查询 1：拉取告警的实体上下文与采样序列。

```cypher
MATCH (a:Alarm {alarmId: $alarmId})-[:RAISED_FOR]->(run:ProcessRun)
MATCH (run)-[:ON_TOOL]->(t:Tool)-[:BELONGS_TO_LINE]->(line:ProductionLine)
MATCH (run)-[:OF_PROCESS_TYPE]->(pt:ProcessType)
MATCH (t)-[:HAS_CHAMBER]->(c:Chamber)
MATCH (a)-[:SUSPECTED_CAUSE]->(p:TraceParam)
MATCH (s:TraceSample)-[:OBSERVED_ON]->(run)
MATCH (s)-[:EMITS]->(p)
WHERE s.ts >= datetime($windowStart) AND s.ts <= datetime($windowEnd)
RETURN t.toolId, c.chamberId, line.code, pt.name, p.svid,
       collect({ts: s.ts, value: s.value}) AS samples;
```

查询 2：同腔体、同参数、同制程的历史告警与关联 Case。

```cypher
MATCH (a:Alarm {alarmId: $alarmId})-[:SUSPECTED_CAUSE]->(p:TraceParam)
MATCH (a)-[:RAISED_FOR]->(:ProcessRun)-[:ON_TOOL]->(:Tool)-[:HAS_CHAMBER]->(c:Chamber)
MATCH (hist:Alarm)-[:SUSPECTED_CAUSE]->(p)
MATCH (hist)-[:RAISED_FOR]->(:ProcessRun)-[:ON_TOOL]->(:Tool)-[:HAS_CHAMBER]->(c)
MATCH (kase:Case)-[:ABOUT_ALARM]->(hist)
MATCH (kase)-[:RECORDS_ROOT_CAUSE]->(rc:RootCause)
WHERE hist.occurredAt >= datetime($since)
RETURN kase.caseId, kase.title, rc.name AS rootCause, count(*) AS hits
ORDER BY hits DESC LIMIT 5;
```

这两条查询给出三个关键事实：告警定位到 `CH01`、参数是 `SVID=1`、历史上同腔体同参数出现过已知根因。注意过滤条件（租户、产线、时间窗）必须在查询里下发，不能等结果回来再在应用里筛。

### 四、第二步：向量召回相似 Case

把当前告警的现象描述（设备、腔体、制程、参数、超阈趋势）做 Embedding，Milvus 检索时把结构化条件作为标量过滤前置：

```java
SearchResp similar = milvusClient.search(SearchReq.builder()
    .collectionName("fdc_case")
    .data(List.of(queryVector))
    .annsField("embedding")
    .filter("tenant_id == 'fdc' and process_type == 'VDR_CMP_M' and svid == 1")
    .limit(5)
    .outputFields(List.of("case_id", "title", "root_cause", "remediation"))
    .searchParams(Map.of("ef", 128))
    .build());
```

客户端初始化和建集合见[向量数据库（ES / Milvus）](Interview/ai-vector-db.md)。字段名为示例，实际集合按你的 Embedding 模型和元数据设计。

图谱结果和向量结果要按 `caseId` 合并：图谱给出**确定的历史关联**，向量给出**语义相似但未必同实体**的候选，不能把两者混成一个排序列表。

### 五、第三步：证据融合与打分

给每类证据一个权重，权重来自评测集校准，不是拍脑袋：

| 证据 | 权重 | 当前命中情况 | 归一化得分 |
| --- | --- | --- | --- |
| 同腔体、同参数近期重复出现 | 0.35 | 近 7 天同腔体同 SVID 出现 2 次 | 0.90 |
| 时间相关性 | 0.25 | 超阈起点早于告警 5 秒，连续 3 点 | 1.00 |
| 跨设备对比 | 0.15 | 同制程其他 9 台设备无明显漂移 | 0.80 |
| 历史 Case 命中且根因一致 | 0.25 | CASE-20261120-007 根因一致 | 0.85 |

综合得分：`0.35×0.90 + 0.25×1.00 + 0.15×0.80 + 0.25×0.85 ≈ 0.90`。

这里的“置信度”是**证据覆盖度**，不是 LLM 的自我感觉；它只表示当前证据支持该根因的程度，不能替代人工确认。阈值建议通过历史标注集回归确定，比如 `>=0.8` 才进入自动报告，低于阈值走人工排查。

### 六、第四步：生成结构化报告

给 LLM 的输入只包含已核验的证据，不让模型自己编造关系。输出用 JSON Schema 约束：

```json
{
  "rootCause": "CH01 压力控制回路漂移，疑似压力传感器校准偏差",
  "confidence": 0.9,
  "evidence": [
    { "type": "graph", "path": "12CMP8Q01 → CH01 → VDR_CMP_M → SVID1" },
    { "type": "trace", "desc": "10:00:01~10:00:03 SVID1 连续 3 点超阈值 3.0" },
    { "type": "case", "id": "CASE-20261120-007", "similarity": 0.86,
      "rootCause": "压力传感器校准偏差" }
  ],
  "remediation": ["检查 CH01 压力传感器校准记录", "复测 SVID1 趋势"],
  "needConfirm": ["是否近期更换过腔体密封件"]
}
```

报告通过既有的 SSE / detail 协议增量返回；新增的 `confidence`、`evidence` 字段设为可空，老客户端忽略即可，避免协议破坏性变更。

### 七、第五步：Case 沉淀

不是每条告警都写进知识库。建议同时满足：

1. 综合得分达到阈值（如 `>=0.8`）；
2. 人工确认根因或处置有效；
3. 用 `alarmId` 做幂等键，重复分析不产生重复 Case。

一条 Case 不是整体写进某一个库，而是拆三份：

| 存储 | 存什么 | 用途 |
| --- | --- | --- |
| **MySQL** | Case 正文、根因、处置、人工确认状态、审计信息 | **权威数据源**，正文只在这里 |
| **Neo4j** | Case 节点（`caseId` + 少量标签）及与 Alarm / Device / Chamber / TraceParam / RootCause 的关系 | 多跳查询：同腔体历史、同参数影响面、可解释路径 |
| **Milvus** | 现象描述的 Embedding + `caseId` + 过滤字段 | 语义召回相似 Case |

三者用 `caseId` 对齐，以 MySQL 为主写，Neo4j 和 Milvus 是投影/索引。通过事务后事件或 CDC 同步，删除时一起清理。查询时通常：**Milvus 召回 caseId → Neo4j 补关系证据 → MySQL 取正文**；也可以反过来先由图谱过滤出候选范围，再做向量召回。

如果目前只有 MySQL + Milvus、也没有多跳或影响面分析需求，可以暂不上 Neo4j：Case 之间的关系先用 MySQL 关联表表达，SQL JOIN 同样能查；等真的需要图遍历时，再把关联表投影成图。别为了"上图谱"先建 Neo4j。文档更新触发重新抽取实体和关系，见[本体建模与知识图谱](Interview/ai-ontology.md)的工程要点。

### 八、完整例子：告警 007 从发生到沉淀

用 `ALARM-20261203-007`（简称告警 007）把上一节的三库分工走一遍。编号与字段仍是示意，按你的实际库表调整。

**告警输入**

| 字段 | 值 |
| --- | --- |
| alarmId | `ALARM-20261203-007` |
| 时间 | 2026-12-03 14:05:10 |
| 设备 / 腔体 / 制程 | 12CMP8Q01 / CH01 / VDR_CMP_M |
| 参数 | SVID=1，阈值 3.0 |
| 采样 | 14:05:04=3.06，:05=3.12，:06=3.21，:07=3.30 |

**分析过程**

- 图谱查到同腔体、同 SVID 的历史告警 2 次，其中 `CASE-20261120-007` 的根因是"压力传感器校准偏差"；
- Milvus 召回 `CASE-20261120-007`，相似度 0.88；
- 证据打分：`0.35×0.90 + 0.25×1.00 + 0.15×0.80 + 0.25×0.85 ≈ 0.90`；
- 人工确认根因有效，生成新 Case `CASE-20261203-007`。

**三库落库**

MySQL（正文与结论，权威源）：

```sql
INSERT INTO fdc_case
  (case_id, alarm_id, tool_id, chamber_id, process_type, svid,
   title, root_cause, remediation, confirm_status)
VALUES
  ('CASE-20261203-007', 'ALARM-20261203-007', '12CMP8Q01', 'CH01',
   'VDR_CMP_M', 1, 'SVID1 压力连续超阈', '压力传感器校准偏差',
   '校准 CH01 压力传感器并复测趋势', 'CONFIRMED');
```

Neo4j（关系与可解释路径，只放 ID 和标签）：

```cypher
MERGE (k:Case {caseId:'CASE-20261203-007'})
  ON CREATE SET k.title='SVID1 压力连续超阈'
MERGE (a:Alarm {alarmId:'ALARM-20261203-007'})
MERGE (t:Tool {toolId:'12CMP8Q01'})
MERGE (c:Chamber {chamberId:'CH01'})
MERGE (p:TraceParam {svid:1})
MERGE (rc:RootCause {name:'压力传感器校准偏差'})
MERGE (a)-[:RAISED_FOR]->(r:ProcessRun {id:'RUN-20261203-014'})
MERGE (r)-[:ON_TOOL]->(t)
MERGE (t)-[:HAS_CHAMBER]->(c)
MERGE (a)-[:SUSPECTED_CAUSE]->(p)
MERGE (k)-[:ABOUT_ALARM]->(a)
MERGE (k)-[:RECORDS_ROOT_CAUSE]->(rc);
```

Milvus（现象 Embedding + 过滤字段）：

```text
case_id      = CASE-20261203-007
text         = 12CMP8Q01 CH01 VDR_CMP_M SVID1 压力连续超阈，疑似压力传感器校准偏差
embedding    = Embedding(text)
tenant_id    = fdc
process_type = VDR_CMP_M
svid         = 1
chamber_id   = CH01
```

写入用 Java SDK 的 `InsertReq`，写法见[向量数据库（ES / Milvus）](Interview/ai-vector-db.md)。

**下次类似告警怎么用到它**

1. Milvus 按 `tenant_id + process_type + svid` 过滤后召回 `CASE-20261203-007`；
2. Neo4j 展开 `ABOUT_ALARM` / `RECORDS_ROOT_CAUSE`，拿到设备、腔体、参数和根因路径；
3. MySQL 取正文与处置建议，生成带证据的报告。

如果人工后来确认结论错误，要把 MySQL 的 `confirm_status` 改为 `REJECTED`，并同步清理 Neo4j 和 Milvus 中的投影；**只改一处会让下一次分析继续引用错误 Case**。

### 九、容易出错的地方

- **只看向量相似度**：同参数不同腔体、不同制程的现象很相似，但根因可能完全不同；结构化过滤必须先做。
- **阈值没有上下文**：`3.0` 是 `VDR_CMP_M` 的阈值，不能套到别的制程；阈值要绑定 `ProcessType` 和版本。
- **数据泄漏**：用告警之后才产生的数据去解释告警，会让评测结果虚高；查询窗口必须截止到告警时间。
- **多租户越权**：图谱多跳查询和向量检索都要注入租户/部门过滤，不能靠 LLM 自己写条件。
- **置信度未校准**：权重和阈值要用标注集回归，不要直接写死在代码里当作“模型准确率”。
- **Case 沉淀污染**：错误结论一旦沉淀，下次检索会继续放大；先人工确认再入库，保留修改历史。
