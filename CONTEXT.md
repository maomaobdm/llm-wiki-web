# LLM Wiki 项目术语表

本项目（FF-LLM-Wiki）面向企业资料的 LLM Wiki 工业知识库演示项目。本文件只收录
**本项目语境独有** 的领域概念；通用编程术语不收录。

### 词汇分层

本仓库在两套命名上并行：

- **领域词**（CONTEXT.md / README / UI 文案）：用人类可读、语义单一的名字（如
  "源资料"、"知识页"）。
- **代码词**（API 路径、数据库表名、类型名、URL）：保持 `documents` /
  `DocumentRecord` / `/api/documents*` 等实现命名不动，避免无意义 churn。

CONTEXT.md 统一用领域词；当两套词对应同一概念时，以本文件为准。

## Language

### 导入方式

源资料按导入方式分两类（`OriginType = "demo" | "upload"`），两类的口径与含义不同：

**演示资料（Demo Source）**:
通过 `POST /api/documents/demo-seed` 接口、`DemoSeedResult` 接口批量写入的源资料；
底层种子是 `content/raw/` 下由规则层维护的源真相。`origin = "demo"`。
演示资料在 SQLite 里被多次 seed 会按 sha256 去重（`seeded / skipped / total`）。
_Avoid_: 演示数据（保留给前端 API 兜底用的演示数据，不是源资料的子类）

**上传资料（Uploaded Source）**:
用户通过 multipart 上传端点导入的源资料；`origin = "upload"`。
_Avoid_: 用户文档、新增文档

**两口径数字**（必须明确区分，避免 README / 首页混淆）：
- **"文档数 128"** —— `documents` 表的 `COUNT(*)`，含演示 + 上传，含 failed / queued。
  由 `OverviewStat` 的 `documents` 字段返回。
- **"源资料 18"** —— `content/raw/` 目录下的种子文件数，也是 manifest 中
  `WikiStats.sourceCitations` 的去重底数；与 SQLite 行数不一定相等。

### 知识资产

**知识页（Wiki Page）**:
一份由编译器从源层 `content/raw/` 的多份源资料综合生成的、可独立访问的知识单元，
落地在 `content/wiki/<slug>.md`。一页聚合多份源、跨源重组、不与源文件 1:1 对应。
有四种类型：`concept` / `system` / `playbook` / `policy`。
_Avoid_: 知识条目、Entry、条目、文档片段

**源资料（Source Document）**:
一份进入知识流水线的原始资料（PDF / DOCX / MD / TXT / XLSX / HTML），由
`apps/api/src/data/repository.ts`（代码层：`DocumentRepository`）持久化，并由上游
解析器分段建索引。源资料只读、不可变；`content/raw/` 是其源真相。编译器从源资料
抽取证据点写入知识页的 `sourceEvidence`。
代码层用 `DocumentRecord` / `documents` 表 / `/api/documents*` 路径实现，但**领域词
统一为"源资料"**（参见文首"词汇分层"）；不要在 README / UI 文案里再写"文档"指
这一概念。
_Avoid_: 文档、原始资料、文件、输入文件

**互链（Interlink / Wikilink）**:
知识页之间通过 `[[wiki/<slug>]]` 或 `[[wiki/<slug>|<显示名>]]` 建立的页面间引用；
是图谱中 `LINKS_TO` 语义边的数据来源。
_Avoid_: 超链接、外链、链接

**来源引用（Source Citation）**:
知识页 `frontmatter.sources` 回指源资料文件路径的列表；是图谱中 `HAS_SOURCE` 语义边
的数据来源。一条来源引用对应一个回指关系，与"互链"是两种不同维度的连接。
_Avoid_: 来源（与"源资料"重名时优先用"源资料"）、引用（保留给问答的引用角标）

### 内容层

**规则层（Schema Layer）**:
`content/CLAUDE.md`，人类撰写的编译 schema（页面类型、命名约定、wikilink 语法红线、
三层结构、产物形态标准）。编译器每次 Ingest 必须先读本文件。
_Avoid_: 配置、配置层

**源层（Raw Layer）**:
`content/raw/`，源真相；只读、不可变，编译与查询绝不修改或新增文件。
_Avoid_: 输入、原始数据

**产物层（Product Layer）**:
`content/wiki/`，编译产物。包含三类文件：知识页 `<slug>.md`、`index.md`（导航）、
`log.md`（变更日志）、`manifest.json`（机器可读）。可由规则层 + 源层完全再生。
_Avoid_: 输出、生成结果

### 图谱

**本地规则抽取演示模式（Local Rule Extraction Mode）**:
知识图谱的当前实现模式：`GraphExtractionMode = "local-rule-extraction"`。从
编译产物（`manifest.json` + 知识页 frontmatter / 正文标题 / 来源证据 / `[[wiki/..]]`
内链）出发，用本地确定性规则抽取节点与边，不调用大模型、不联网。
_Avoid_: 图谱模式（与 `mode` 字段同名冲突）

**语义边（Semantic Edge）**:
图谱边上的可选扩展字段 `semantic`，比基础字段 `relation`（恒为 `CO_OCCURS_IN` 以
兼容 Skill 检查器）更具体。当前四类：`LINKS_TO` / `HAS_SOURCE` / `HAS_TOPIC` /
`HAS_TYPE`。
_Avoid_: 关系边、边类型

### 问答

**溯源粒度（Source Granularity）**:
问答回答中"每条引用能回指到的最细可信单元"。从粗到细四级：

1. **文档级**：回指一份源资料（`raw/<file>.md`）。回答"这条信息来自哪份资料"。
2. **页面级**：回指一个 Wiki 知识页（`wiki/<slug>`）。回答"这条信息在哪一页"。
3. **片段级**（本项目当前承诺）：回指一段具体文本片段——要么是知识页的结论正文段
   （`origin = "conclusion"`），要么是某条来源证据点（`origin = "evidence"`，并带
   `sourcePath` 回指 `raw/...`）。回答"这条信息在哪一段"。
4. **概念级**：经 `[[wiki/..]]` 互链追踪"这条信息也在哪些相邻概念里出现过"。
   当前**未做**。

产品承诺 = 片段级。低于此粒度（页面级命中但无 snippet）按"无充分证据"透明降级为
`QaStatus = "no_evidence"`，不假装"已答"。

**可溯源问答（Traceable QA）**:
`/ask` 页的能力形态：先用 SQLite 字段加权检索从知识页 + 证据片段里找到证据，
再交由 DeepSeek 受约束生成（SSE Token 流）。模型只能消费本次命中的证据；
故障时透明降级到本地结果，不伪装。
本项目的"可溯源"承诺 = 片段级（见上）。
_Avoid_: RAG、智能问答（保留为产品层用户语）

**引用（Citation）**:
问答回答中的一段结论回指的一个具体证据片段（`QaCitation`），粒度 = 片段级
（见"溯源粒度"）。带全局递增编号、所属知识页、来源路径（`origin=evidence` 时
回指 `raw/...`）、检索得分与置信等级。
_Avoid_: 来源引用（保留给知识页层）、参考文献

**降级（Fallback）**:
问答当 DeepSeek 不可用时，返回的可追溯本地答案（`QaResponse.mode =
local-fallback` 或 `local-weighted-retrieval`），并附带 `generation.fallbackReason`。
模型故障不能伪装成有引用的生成。
_Avoid_: 兜底（保留给 API 不可用时的前端兜底数据）

### 评估

**证据匹配（Evidence Match）**:
问答评估中的一条新指标（参见 ADR-0001）：候选证据集合是否包含与 `expectAnswerCovers`
关键词对应的那个 evidence point 或结论段。粒度 = 片段级（与"溯源粒度"承诺对齐）。
与现有页面级 `retrieval_hit` 并存；后者保留为兼容基线（如已知锚点 `93.4`）。

**回归自由（Regression Free）**:
`EvalComparison.regressionFree = true` 的语义：本次评估在所有**已有**指标上
未发生下降。新增指标（如 `evidence_match`）不参与回归判定，避免新指标上线时
导致 baseline 永远是"零分 → 涨分"假象。
