# 溯源粒度承诺与评估分层

可溯源问答承诺"片段级"溯源（每个 `[n]` 引用必须落到具体证据片段，否则透明降级 `no_evidence`），
但评估侧 `retrieval_hit` 仍是页面级，二者口径不一致。决定走"分层评分"路径：

**承诺层（产品）** = 片段级。答了但 snippet 为空 → `no_evidence`，不假装"已答"。
**评估层（指标）** = 在现有 `retrieval_hit` / `evidence_coverage` 之外，新增
`evidence_match`：候证据集合里是否包含 `expectAnswerCovers` 关键词对应的那个
evidence point / 结论段。`evidence_match` 与 `retrieval_hit` 可同时为真、也可分别
为真；旧锚点 `93.4`（旧跑法）作为兼容基线保留。

## Status

accepted (2026-08-22)

## Considered Options

- **(A) 纯片段级**：评估硬指标全部走片段级；命中页面但 snippet 弱一律 `no_evidence`。
  拒绝：题库需要全量重写（16 题都要加 `expectAnswerCovers`、改 `retrieval_hit` 计算），
  跟 `93.4` 这个交付锚点脱钩，下次交付无可比基线。
- **(C) 双轨不动**：评估层不动，承诺只在产品层收紧；`retrieval_hit` 仍是页面级，
  README 写"片段级溯源"但评估分数证明不了它。拒绝：产品承诺和评估自洽性破裂，
  未来读者看 62% 命中会误以为承诺成立。
- **(B) 分层评分**（本次选）：承诺保留片段级（见 CONTEXT.md "溯源粒度"），
  评估加一条"答了但 snippet 弱"的中间态；旧 `retrieval_hit` 兼容保留。

## Consequences

- 题库 `expectAnswerCovers` 字段从"参考语义"升级为"评估硬口径"，但**仅用于新指标
  `evidence_match`**，旧指标的 `expectPageSlugs` / `expectSourcePaths` 不变。
- 评估报告 schema 新增 `evidence_match` 指标；跑分脚本 `scripts/eval-qa.mjs` 需在
  baseline / after 双侧都加这一指标，避免 `regressionFree` 判定遗漏新指标。
- AI 后续若发现"评估未真实反映承诺"，需要单独走 ADR（不是 doc patch），因为这一层
  一旦改回 `retrieval_hit` 全权，新承诺会失效。
