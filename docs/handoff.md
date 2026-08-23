---
status: complete
branch: main
product_head: working-tree-final-delivery
created: 2026-08-17T03:40:00.000Z
updated: 2026-08-17T16:55:00+08:00
---

# Handoff: FF - LLM Wiki 最终交付状态

## 1. 目标与结果
企业知识库项目已完成知识工作台、企业文档管理、Wiki 知识库、知识图谱、Agent 智能问答、评估与优化、系统设置七条产品路径。最终版本采用统一响应式深浅主题，问答接入 DeepSeek V4 Flash / Pro，凭证只保留在 API 服务端。
结果：**可交付**。文档解析、Wiki 发布、G6 图谱、SQLite 检索、DeepSeek SSE Token 流、Markdown 渲染、引用联动、质量评估与真实模型验证均已形成可见闭环。

## 2. 证据锚点
- 数据基线：128 份源资料入库（演示 + 上传）、18 份种子进入编译、47 个 Wiki 页、98 条来源引用、99 条互链、75 个图谱节点、291 条图谱边、16 道评估题、质量总分 93.4。
- 运行方式：API `PORT=4400`（`pnpm --filter @llmwiki/api dev`）、Web `NEXT_PUBLIC_API_URL=http://127.0.0.1:4400 pnpm --filter @llmwiki/web dev -p 3300`；前端 API 地址必须与 API 端口对齐。
- DeepSeek：服务端读取 `DEEPSEEK_API_KEY` 或 `DEEPSEEK_CREDENTIALS_PATH`，前端仅显示脱敏状态；设置页可以切换 V4 Flash / Pro，并执行一次真实最小推理验证。
- 验证命令：`pnpm eval:qa`（16 题、总分 93.4、检索命中 38%→62%）、`pnpm test`（49/49 通过）、`pnpm typecheck`、`pnpm build`。
- 截图：`docs/verification/screenshots/final/`（28 张最终系统图 + 1 张 DSH 插件证据）、`docs/verification/screenshots/formal/`（DSH 宿主、插件和阶段过程证据）。

## 3. 关键决策与原因
- 浏览器验收用社区插件 `dsh-builtin-browser@0.1.15`（真实可见浏览器，20 个 browser_* 工具），未用 shell Puppeteer/Playwright 冒充。
- 插件自托管首次报 `cannot locate the Electron binary`。已证实的恢复链：web profile 缺 Electron peer dependency → 安装 Electron 43.4.0 → `browser_reset_session` 重建浏览器会话 → 成功。调查中还发现插件 macOS fallback 路径探测不完整（`electronDistExe()` 只探测 Windows/Linux 的 `dist/electron`，漏了 `dist/Electron.app/...`），但这不是本次失败唯一已证实的根因——因为最终未修改插件源码就恢复了。
- 最终图谱主视图改为 AntV G6 聚类图，保留结构视图承担完整关系阅读；两者共享 75/291 的真实图谱数据和筛选状态。
- Agent 智能问答采用“SQLite 证据检索 + DeepSeek 受约束生成”：先确定证据，再流式生成；模型失败时保留透明、可追溯的本地降级。
- `react-markdown + remark-gfm` 负责最终回答渲染，避免自写 Markdown 解析器遗漏表格、列表、代码与链接语义。

## 4. 踩坑与已知问题
- 社区插件 README 标注「Platform: Windows (verified)」，macOS 上需手动装 electron + reset session 才能自托管；插件 macOS fallback 路径探测不完整属于调查发现，但未改动插件源码、非本阶段唯一根因（恢复链见第 3 节）。
- 深浅主题由全局 App Shell 统一切换并持久化；默认深色。
- `output/` 下 eval/kg 产物每次运行会刷新时间戳，属正常生成产物，勿当 bug。
- 未接入 Embedding 向量库；检索仍为可复现的 SQLite 字段加权与重排。知识图谱抽取仍为本地确定性规则，不冒充模型实体抽取。
- 未实现生产级多租户、鉴权、审计、容灾与高可用。

## 5. 下一步的第一个动作
接续开发时先复制 `.env.example`，配置服务端 DeepSeek 凭证，然后运行 `PORT=4400 pnpm --filter @llmwiki/api dev` 与 `cd apps/web && NEXT_PUBLIC_API_URL=http://127.0.0.1:4400 pnpm dev -p 3300`，浏览器打开 `http://127.0.0.1:3300`。换端口时务必同步 `NEXT_PUBLIC_API_URL` 与 API 的 `PORT`。
