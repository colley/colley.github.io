## 本体建模与知识图谱

向量检索擅长"语义相似"，但不擅长"精确关系"：某设备属于哪条产线、某个报警由哪个参数引起、某物料被哪些工艺使用——这些结构化关系靠 Embedding 模糊匹配不可靠。本体（Ontology）定义领域的**概念、属性和关系约束**，知识图谱按本体把事实组织成图，两者结合能让 Agent 做可解释的多跳推理。

### 一、基本概念

| 概念 | 说明 | 例子 |
| --- | --- | --- |
| 类（Class） | 概念/类型 | 设备、工艺、报警、参数、工单 |
| 个体（Individual） | 具体实例 | 12CMP8Q01、VDR_CMP_M |
| 属性（Property） | 对象属性（实体→实体） / 数据属性（实体→值） | `属于产线`、`告警时间` |
| 关系约束 | 定义域、值域、基数、传递性、互斥 | `属于产线` 的域是设备、值域是产线 |
| 三元组 | (主体, 谓词, 客体) | (12CMP8Q01, 属于产线, CMP300) |
| 推理 | 根据规则推导出隐含事实 | A 属于 B、B 属于 C → A 属于 C |

**RDF / OWL / SPARQL**：

- RDF：用三元组表达事实的标准模型；
- OWL：在 RDF 上定义类、属性的形式化约束（本体语言）；
- SPARQL：图查询语言，支持多跳模式匹配。

```sparql
PREFIX ex: <http://example.com/fdc#>
SELECT ?device ?alarm WHERE {
  ?device ex:belongsToLine ex:CMP300 ;
          ex:hasAlarm ?alarm .
  ?alarm ex:severity "HIGH" ;
         ex:occurredAt ?t .
  FILTER(?t >= "2026-12-01T00:00:00"^^xsd:dateTime)
}
```

### 二、本体建模流程

1. **确定范围**：这个本体要回答哪些问题？列出 20~50 个典型查询作为需求；
2. **识别核心类**：从名词里提炼类，区分"实体"和"事件"（设备 vs 报警）；
3. **定义关系**：明确每个谓词的 domain/range、是否可逆、是否传递；
4. **定义约束**：必填属性、取值范围、互斥类、唯一性；
5. **实例化**：从数据库/文档抽取实体和关系入图；
6. **验证**：用 SPARQL 查询和规则推理验证一致性，检查孤立节点和矛盾；
7. **迭代**：本体是活的定义，随业务演进而扩展，要版本化管理。

示例（TTL 片段）：

```turtle
@prefix ex: <http://example.com/fdc#> .

ex:Device a owl:Class .
ex:Alarm  a owl:Class .

ex:belongsToLine a owl:ObjectProperty ;
    rdfs:domain ex:Device ;
    rdfs:range  ex:ProductionLine .

ex:hasCause a owl:ObjectProperty ;
    rdfs:domain ex:Alarm ;
    rdfs:range  ex:TraceParam .

ex:12CMP8Q01 a ex:Device ;
    ex:belongsToLine ex:CMP300 ;
    ex:hasAlarm ex:ALARM-20261201-001 .
```

### 三、本体到底建出什么东西

"建本体"不是往数据库里写数据，而是产出**三份可检查的东西**：

| 产物 | 形态 | 作用 |
| --- | --- | --- |
| 模式层文件 | `fdc.ttl` / `fdc.owl` | 声明类、属性、约束；机器可读 |
| 映射表 | `tool.id → ex:toolId` 等 | 把库表字段翻译成本体谓词 |
| 校验规则 | SHACL 或应用层规则 | 入图前拦住不合规事实 |

模式层文件的最小例子：

```turtle
@prefix ex:   <http://example.com/fdc#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

ex:Tool a owl:Class .
ex:ProductionLine a owl:Class .
ex:belongsToLine a owl:ObjectProperty ;
    rdfs:domain ex:Tool ;
    rdfs:range  ex:ProductionLine .
ex:toolId a owl:DatatypeProperty ;
    rdfs:domain ex:Tool ;
    rdfs:range  xsd:string .
```

注意：这个文件里**没有任何设备数据**，只声明"允许说什么"。手写 TTL 只是方式之一；用 Protégé 建 Class、建 Object property、设 domain/range，保存出来的就是这份文本。

映射表示例：

| 数据库列 | 本体谓词 | 转换 |
| --- | --- | --- |
| `tool.id` | `ex:toolId` | 直接作为字符串 |
| `tool.line_id` | `ex:belongsToLine` | ID 加命名空间拼成 `ex:LINE_CMP300` |
| `trace.svid` | `ex:svid` | int → `xsd:integer` |

按映射生成的数据（存进图库，**不写回本体文件**）：

```turtle
ex:TOOL_12CMP8Q01 a ex:Tool ;
    ex:toolId "12CMP8Q01" ;
    ex:belongsToLine ex:LINE_CMP300 .
```

之后用 SPARQL 查询：

```sparql
SELECT ?line WHERE {
  ex:TOOL_12CMP8Q01 ex:belongsToLine ?line .
}
```

所以完整动作是：**写模式层文件 → 写映射 → ETL 把库表转成三元组入图 → 用 SPARQL / Cypher 查询**。如果只用 SQL JOIN 就能查到同样答案，前两步可以省掉——这就是后面「什么时候需要 / 不需要本体」要讲的决定条件。

**这份文件放哪里？**（重点：**不要放进向量知识库**）

| 位置 | 建议 | 原因 |
| --- | --- | --- |
| Git 仓库 | 必须 | 本体是模式层代码，要版本管理、评审和 CI 校验（如 `riot --validate`、`shacl validate`） |
| 图库的 named graph | 可选 | 让 SPARQL 能同时查"有哪些谓词"和实际事实；RDF 库原生支持 |
| 向量库 / Milvus | 不建议放 TTL 原文 | 向量库按片段做模糊相似检索，会把类、属性、约束切碎，既不能执行校验，也可能漏掉约束；本体不是用来"召回"的 |
| Prompt / 词汇表 | 可放摘要 | 把类名和谓词含义写成一小段自然语言，作为 Agent 的查询词汇表或 system prompt 上下文 |

一句话：**权威定义在 Git，运行期可加载到图库做 schema；向量知识库存的是文档和 Case，不存本体规则本身。**

### 四、本体设计实战：以 FDC 告警根因分析为例

> 下面完整走一遍「从问题到模式层」的设计过程。类名、谓词和字段仅作示例，落地时要按实际库表与业务口径确认，不要照抄。

**1. 先写能力问题（Competency Questions）**

本体不是先把所有名词收集起来，而是先定义它要回答什么问题。每个问题都会反推出必须存在的类和关系。

| 编号 | 要回答的问题 | 必须能表达的关系 |
| --- | --- | --- |
| CQ1 | 某台设备在 VDR_CMP_M 制程下，哪些 trace 参数超阈值？ | Tool → ProcessRun → TraceSample → TraceParam |
| CQ2 | 这条告警的可能根因和历史相似 Case 是什么？ | Alarm → ProcessRun / TraceParam，Case → RootCause |
| CQ3 | 改某个 chamber 的参数会影响哪些设备和制程？ | Chamber → Tool → ProcessType，TraceParam → ProcessType |

验收标准：**每个 CQ 都能写成一个查询**。写不出来的，就是本体缺了类或缺了关系。

**2. 从问题反推类层次**

```text
Thing
├─ Asset（资产）
│  ├─ ProductionLine   产线，如 CMP300
│  ├─ Tool             设备，如 12CMP8Q01
│  └─ Chamber          腔体，如 chamberId
├─ Process（过程）
│  ├─ ProcessType      制程类型，如 VDR_CMP_M
│  ├─ ProcessRun       一次制程运行（事件）
│  └─ TraceParam       参数定义，如 SVID
├─ Observation（观测）
│  ├─ TraceSample      带时间戳的采样点（事件）
│  └─ Alarm            告警（事件）
└─ Knowledge（知识）
   ├─ Case             历史案例
   ├─ RootCause        根因结论
   └─ Remediation      处置建议
```

关键取舍：

- **TraceParam 建成类，不是 Tool 的一个字段**：参数跨设备复用、阈值随制程/版本变化、还要被 Case 和 Alarm 引用；
- **Alarm / TraceSample 建成事件类**：保留发生时间和上下文，才能做时序切片与多版本分析；
- **Chamber 单独成类**：同一台设备多个腔体，告警往往定位到 chamber 级别；
- **Case / RootCause 独立**：知识要能沉淀和复用，不能塞进 Alarm 的备注字段里。

**3. 定义关系、数据属性与约束**

| 对象属性 | domain → range | 约束 / 特性 |
| --- | --- | --- |
| `belongsToLine` | Tool → ProductionLine | 多对一，与 `hasTool` 互逆 |
| `hasChamber` | Tool → Chamber | 一对多 |
| `runsProcessType` | Tool → ProcessType | 多对多 |
| `onTool` / `ofProcessType` | ProcessRun → Tool / ProcessType | 各多对一 |
| `observedOn` / `emits` | TraceSample → ProcessRun / TraceParam | 各多对一 |
| `raisedFor` / `suspectedCause` | Alarm → ProcessRun / TraceParam | 必须有时序上下文，根因可多条 |
| `recordsRootCause` / `resolvedBy` | Case → RootCause / Remediation | 至少一条根因、一条处置 |

| 数据属性 | 类型 | 约束 |
| --- | --- | --- |
| `toolId` / `chamberId` / `processName` | string | 唯一 ID，用于实体对齐 |
| `svid` | integer | 同一 ProcessType 内唯一；允许编号缺口 |
| `timestamp` / `occurredAt` | dateTime | 采样与告警时间，必须写入 |
| `value` | double | 与 `TraceParam` 的单位、阈值域绑定 |
| `severity` | string（枚举） | 取值受控，如 HIGH / MID / LOW |

约束分两层写：模式层用 OWL 的 domain/range、互逆和函数属性表达；业务强约束（必填、枚举、唯一、基数）生产环境建议用 **SHACL** 校验，入图前不合规直接拒绝。

**4. 模式层（TTL 片段）**

```turtle
@prefix ex:   <http://example.com/fdc#> .
@prefix owl:  <http://www.w3.org/2002/07/owl#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .

# 类
ex:Asset a owl:Class .
ex:Tool a owl:Class ; rdfs:subClassOf ex:Asset .
ex:ProductionLine a owl:Class ; rdfs:subClassOf ex:Asset .
ex:Chamber a owl:Class ; rdfs:subClassOf ex:Asset .
ex:ProcessType a owl:Class .
ex:ProcessRun a owl:Class .
ex:TraceParam a owl:Class .
ex:TraceSample a owl:Class .
ex:Alarm a owl:Class .
ex:Case a owl:Class .
ex:RootCause a owl:Class .

# 对象属性：定义域、值域、互逆
ex:belongsToLine a owl:ObjectProperty ;
    rdfs:domain ex:Tool ; rdfs:range ex:ProductionLine ;
    owl:inverseOf ex:hasTool .
ex:hasTool a owl:ObjectProperty .
ex:hasChamber a owl:ObjectProperty ;
    rdfs:domain ex:Tool ; rdfs:range ex:Chamber .
ex:usedByProcess a owl:ObjectProperty ;
    rdfs:domain ex:TraceParam ; rdfs:range ex:ProcessType .
ex:onTool a owl:ObjectProperty ;
    rdfs:domain ex:ProcessRun ; rdfs:range ex:Tool .
ex:ofProcessType a owl:ObjectProperty ;
    rdfs:domain ex:ProcessRun ; rdfs:range ex:ProcessType .
ex:observedOn a owl:ObjectProperty ;
    rdfs:domain ex:TraceSample ; rdfs:range ex:ProcessRun .
ex:emits a owl:ObjectProperty ;
    rdfs:domain ex:TraceSample ; rdfs:range ex:TraceParam .
ex:raisedFor a owl:ObjectProperty ;
    rdfs:domain ex:Alarm ; rdfs:range ex:ProcessRun .
ex:suspectedCause a owl:ObjectProperty ;
    rdfs:domain ex:Alarm ; rdfs:range ex:TraceParam .
ex:recordsRootCause a owl:ObjectProperty ;
    rdfs:domain ex:Case ; rdfs:range ex:RootCause .
ex:aboutAlarm a owl:ObjectProperty ;
    rdfs:domain ex:Case ; rdfs:range ex:Alarm .

# 数据属性
ex:toolId a owl:DatatypeProperty ;
    rdfs:domain ex:Tool ; rdfs:range xsd:string .
ex:processName a owl:DatatypeProperty ;
    rdfs:domain ex:ProcessType ; rdfs:range xsd:string .
ex:svid a owl:DatatypeProperty ;
    rdfs:domain ex:TraceParam ; rdfs:range xsd:integer .
ex:timestamp a owl:DatatypeProperty ;
    rdfs:domain ex:TraceSample ; rdfs:range xsd:dateTime .
ex:value a owl:DatatypeProperty ;
    rdfs:domain ex:TraceSample ; rdfs:range xsd:double .
ex:severity a owl:DatatypeProperty ;
    rdfs:domain ex:Alarm ; rdfs:range xsd:string .
ex:occurredAt a owl:DatatypeProperty ;
    rdfs:domain ex:Alarm ; rdfs:range xsd:dateTime .
```

**5. 数据层实例化（事实片段）**

```turtle
ex:TOOL_12CMP8Q01 a ex:Tool ;
    ex:toolId "12CMP8Q01" ;
    ex:belongsToLine ex:LINE_CMP300 ;
    ex:hasChamber ex:CH_01 .

ex:PT_VDR_CMP_M a ex:ProcessType ;
    ex:processName "VDR_CMP_M" .

ex:SVID_1 a ex:TraceParam ;
    ex:svid 1 ;
    ex:usedByProcess ex:PT_VDR_CMP_M .

ex:RUN_20261201_001 a ex:ProcessRun ;
    ex:onTool ex:TOOL_12CMP8Q01 ;
    ex:ofProcessType ex:PT_VDR_CMP_M .

ex:SAMPLE_001 a ex:TraceSample ;
    ex:observedOn ex:RUN_20261201_001 ;
    ex:emits ex:SVID_1 ;
    ex:timestamp "2026-12-01T10:00:03"^^xsd:dateTime ;
    ex:value "3.2"^^xsd:double .

ex:ALARM_001 a ex:Alarm ;
    ex:raisedFor ex:RUN_20261201_001 ;
    ex:severity "HIGH" ;
    ex:occurredAt "2026-12-01T10:00:05"^^xsd:dateTime ;
    ex:suspectedCause ex:SVID_1 .
```

模式层与数据层分离的好处：换设备、换制程只加实例，本体不用改；换业务口径只改模式层，历史事实可以重新校验。

**6. 用 CQ 验收设计**

对应 CQ1 的查询：

```sparql
PREFIX ex: <http://example.com/fdc#>
SELECT ?toolId ?svid ?value ?timestamp WHERE {
  ?tool ex:toolId ?toolId ;
        ex:belongsToLine ex:LINE_CMP300 .
  ?run  ex:onTool ?tool ;
        ex:ofProcessType ex:PT_VDR_CMP_M .
  ?sample ex:observedOn ?run ;
          ex:emits ?param ;
          ex:value ?value ;
          ex:timestamp ?timestamp .
  ?param ex:svid ?svid .
  FILTER(?value > 3.0)
}
```

CQ2、CQ3 同理：把用户问题写成查询，跑不通就回头补类、补关系或补属性。这一步是本体设计是否可用的唯一验收标准。

**7. 落地到属性图（Neo4j）**

| 本体概念 | Neo4j 对应 |
| --- | --- |
| Class / 子类 | Label（可用多 Label 表达继承） |
| ObjectProperty | Relationship 类型 |
| DatatypeProperty | 节点/边上的 property |
| Individual | 节点 |
| 约束 | 唯一索引 + 应用层校验（属性图无 OWL 推理） |

```cypher
CREATE (t:Tool {toolId:'12CMP8Q01'})-[:BELONGS_TO_LINE]->(l:ProductionLine {code:'CMP300'}),
       (t)-[:HAS_CHAMBER]->(c:Chamber {chamberId:'CH01'}),
       (t)-[:RUNS_PROCESS_TYPE]->(pt:ProcessType {name:'VDR_CMP_M'}),
       (r:ProcessRun {id:'RUN_20261201_001'})-[:ON_TOOL]->(t),
       (r)-[:OF_PROCESS_TYPE]->(pt),
       (s:TraceSample {ts:datetime('2026-12-01T10:00:03'), value:3.2})-[:OBSERVED_ON]->(r),
       (s)-[:EMITS]->(p:TraceParam {svid:1}),
       (a:Alarm {severity:'HIGH'})-[:RAISED_FOR]->(r),
       (a)-[:SUSPECTED_CAUSE]->(p),
       (k:Case {caseId:'CASE-20261120-007'})-[:ABOUT_ALARM]->(a),
       (k)-[:RECORDS_ROOT_CAUSE]->(rc:RootCause {name:'压力传感器校准偏差'});
```

需要形式化推理（传递、互斥、等价类）时用 RDF/OWL + 推理机；只做路径查询和影响面分析，属性图更省事。两种实现可以共用同一套类/谓词命名，避免语义漂移。

**8. 设计检查清单**

- [ ] 每个能力问题都能写成查询；
- [ ] 类、谓词有统一命名空间和版本号；
- [ ] domain/range、基数、互逆关系明确，强约束用 SHACL 或应用层校验；
- [ ] 事件类带时间戳，时序事实可切片；
- [ ] 唯一 ID 与别名映射完备，避免实体对齐失败；
- [ ] 租户/部门标签随节点和边一起入库，查询时强制注入过滤；
- [ ] 与向量库通过 `docId` / `entityId` 双向关联。

把上面的设计方法落到一次真实告警分析上的完整示例，见 [FDC 告警根因分析：端到端示例](Interview/fdc-root-cause-example.md)。

### 五、与 RAG / Agent 的结合

| 架构 | 做法 | 适用 |
| --- | --- | --- |
| GraphRAG | 先检索图谱社区/实体关系，再检索相关文本片段 | 跨文档主题归纳、多跳问答 |
| 结构化 + 向量混合 | 图谱做实体识别与过滤，向量做语义召回 | 有明确实体和权限约束的企业场景 |
| Text2SPARQL / Text2Cypher | 模型生成图查询，执行后把结果回灌 | 需要精确关系查询 |
| Agent 工具化 | 把图谱查询封装成工具，Agent 按需调用 | 设备溯源、影响面分析 |

典型链路：

```
用户问题 → 实体识别（设备/报警/参数）
        → 图谱查询（关系与过滤条件，确定性）
        → 向量检索（相关文档片段）
        → 融合 → LLM 生成带证据的答案
```

这样做的好处：**过滤条件精确**（租户、产线、时间），**推理可解释**（给出图路径），**减少幻觉**（关系来自结构化数据而非模型臆测）。

### 六、技术选型

| 组件 | 说明 |
| --- | --- |
| 图数据库 | Neo4j（Cypher，生态成熟）、JanusGraph（大规模）、NebulaGraph（国产高性能） |
| RDF 三元组库 | GraphDB、Apache Jena Fuseki（支持 OWL 推理 + SPARQL） |
| 本体编辑 | Protégé（经典）、OWL API（程序化） |
| 抽取 | 规则 + NER/RE 模型 + LLM 抽取，关键关系人工审核 |
| 嵌入 | 图嵌入（Node2Vec）或把子图序列化为文本再做 Embedding |

选择建议：

- 只需要关系查询和路径分析 → Neo4j / NebulaGraph + Cypher，上手快；
- 需要形式化约束和自动推理（传递、互斥、等价于）→ RDF/OWL + 推理机；
- 已有向量库，想做 GraphRAG → 先做轻量实体图，别一上来就上完整 OWL。

### 七、工程要点

**1. 实体对齐**

同一个设备在数据库、文档、工单里叫法不同（`12CMP8Q01` / `CMP8Q01` / `12号机`），必须做别名归一和唯一 ID 映射，否则图里出现重复节点、关系断裂。

**2. 关系抽取质量**

从文本抽取关系会有噪声。做法：

- 高价值关系用规则/正则（如设备编号 pattern）保证准确；
- 模糊关系用模型抽取 + 置信度阈值 + 人工抽检；
- 写入图前做约束校验（domain/range 不符直接拒绝）。

**3. 时序事实**

设备归属、参数阈值会随时间变化。三元组要带 `validFrom/validTo` 或事件时间，查询时按时间点切片，否则会用旧关系回答当前问题。

**4. 权限**

图里同样要带租户/部门标签，查询时必须注入过滤条件——否则一次多跳查询就能跨部门遍历敏感关系。

**5. 与向量库同步**

文档更新后，实体和关系也要重新抽取；图谱与向量库通过 `docId`/`entityId` 双向关联，删除时一起清理。

### 八、常见踩坑

- **本体设计过大**：试图一次性建模整个企业，几个月后还在讨论分类；从具体问题出发做最小本体。
- **把本体当数据库表设计**：本体强调语义和推理，不是 ER 图的复刻；不要照搬表结构。
- **不做实体对齐**：同物多名导致图碎片化，多跳查询结果缺失。
- **忽略时序**：用去年的设备归属回答今天的问题。
- **关系抽取噪声入图**：错误关系通过传递规则放大，污染整个子图；设置置信度阈值和人工审核。
- **Text2Query 直接执行模型生成的 SPARQL**：可能越权或全表扫描；做语法校验、白名单、 limit 和超时。
- **图谱与向量库割裂**：两边各自更新，答案互相矛盾；用统一 ID 和变更事件同步。

### 九、什么时候需要 / 不需要本体

数据库里的外键和 JOIN 能告诉你"实体之间有边"，但还缺三样东西：

| 数据库能给的 | 本体额外给的 |
| --- | --- |
| 外键 / 关联表：谁连谁 | 谓词语义：`belongsToLine` 是当前归属还是历史归属，`suspectedCause` 只是疑似而非事实 |
| 表结构约束：非空、唯一 | 领域约束：互逆、传递、互斥、基数、时间有效性 |
| 本库内的固定查询 | 跨源语义统一：E3 / FD / Case / 文档中同一设备用统一的 ID 和命名 |

**不需要建本体**的情况：

- 只有一个库、表结构稳定，查询是固定 SQL 或视图；
- 没有推理、多跳、跨源整合需求；
- 结果给人看报表，不让 Agent 生成查询。

此时 SQL + 视图 + 应用层校验更省事，别为了"上知识图谱"而建本体。

**需要轻量本体**的情况（满足任一）：

- 跨多个数据源要统一"设备 / 制程 / 参数"口径；
- 要做多跳、影响面分析或可解释路径；
- 要让 LLM / Agent 生成查询，需要一份稳定的语义契约和权限边界；
- 关系带时态或概率（历史归属、疑似根因），外键表达不了。

落地建议：权威数据仍留在原库，本体只覆盖推理用得到的类与谓词，承担语义标注、入图校验和查询词汇表三项职责，不要把业务表全量镜像成 RDF 图。

### 十、面试高频问法

1. **本体和知识图谱的关系？** 本体定义概念、属性和约束（模式层），知识图谱是按本体填充的事实集合（数据层）。
2. **GraphRAG 相比普通 RAG 解决什么问题？** 普通 RAG 难处理跨文档多跳和全局归纳；图谱提供显式关系路径，可做结构化过滤和可解释推理。
3. **RDF/OWL 和属性图（Neo4j）怎么选？** 需要形式化推理和标准化用 RDF/OWL；需要工程易用和路径查询性能用属性图。
4. **本体建模从哪开始？** 从要回答的问题清单出发，识别核心类与关系，做最小可用本体，再迭代扩展。
