# Claude-Code-and-Codex

## 项目说明

本仓库用于测试 Claude Code 与 Codex 在 GitHub Pull Request 中的协作闭环，围绕以下综述选题开展第一轮结构化准备工作：

- 中文题目：《营养调控淫羊藿黄酮醇苷积累的研究进展：栽培管理、代谢通路与多组学解析》
- English title: *Nutrient Regulation of Flavonol Glycoside Accumulation in Epimedium: Cultivation Practices, Metabolic Pathways, and Multi-Omics Evidence*

本仓库的首轮任务只建立检索、纳排、写作骨架和图表规划文件，不生成完整综述正文，不预置任何具体文献、DOI 或研究结论。

## 协作流程

1. 维护者在 GitHub Issue 中指派 `TASKS/` 下的一项任务，并在 issue 内容或评论中写入 `@claude`。
2. Claude Code 读取 `CLAUDE.md` 和对应任务文件，创建任务指定产物，并在 `reports/` 下生成本轮执行报告后提交 Pull Request。
3. Pull Request 创建或更新时，`.github/workflows/codex-pr-review.yml` 自动运行 Codex；Codex 按 `AGENTS.md` 和 `.github/codex/prompts/review.md` 审查 PR。
4. Codex 审查结果会作为 PR 评论发布。若结论为 `NEEDS REVISION` 或 `FAIL`，评论中的 `@claude` 会触发 Claude Code 根据 Required Fixes 返工并更新 PR。
5. 新提交再次触发 Codex review；审查结论为 `PASS` 时，不再自动发起返工，由维护者决定是否合并。

## 创建 Issue

1. 打开仓库的 **Issues** 页面并创建新 issue。
2. 在标题中写明任务编号，例如 `TASK_001: 初始化综述检索与写作骨架`。
3. 在正文中明确要求执行的任务文件、禁止事项和验收文件清单。
4. 在正文末尾加入 `@claude 请执行 TASKS/TASK_001.md，并提交 Pull Request。` 以立即触发 Claude Code。

首个 issue 的可直接使用模板见本 README 末尾的“第一个 Issue 模板”。

## 触发 Claude Code

- Issue 触发：在 issue 正文或评论中提及 `@claude`。
- PR 返工触发：Codex 在判定需要修改时发布包含 `@claude` 的 Required Fixes 评论，Claude workflow 会自动接收并执行返工。
- Claude 必须遵守 `CLAUDE.md`：仅执行任务定义的范围，且每轮执行生成新的 `reports/CLAUDE_REPORT_xxx.md`。

仓库必须先安装/启用 Anthropic 的 Claude Code GitHub App，并在 GitHub Actions Secrets 中设置 `ANTHROPIC_API_KEY`。

## 触发 Codex Review

- 自动触发：提交新的 Pull Request，或向已有 Pull Request 推送更新。
- 审查依据：`AGENTS.md`、当前任务文件和 `.github/codex/prompts/review.md`。
- 输出位置：PR 评论，状态仅为 `PASS`、`NEEDS REVISION` 或 `FAIL`。
- 自动返工：只有 `NEEDS REVISION` 或 `FAIL` 的评论会要求 `@claude` 继续处理。

Codex workflow 需要在 GitHub Actions Secrets 中设置 `OPENAI_API_KEY`。该 workflow 允许受信任的 `claude[bot]` 所创建的 PR 进入审查流程。

## 目录约定

| 路径 | 用途 |
| --- | --- |
| `TASKS/` | 可执行任务说明与验收标准 |
| `literature/` | 检索方案、文献矩阵和纳排记录 |
| `manuscript/` | 综述主线和提纲，不在初始化阶段放置正文 |
| `tables/` | 后续表格设计与可追溯数据产物 |
| `figures/` | 图件规划与后续绘图资产 |
| `reports/` | Claude Code 每轮执行报告 |
| `.github/codex/prompts/` | Codex 的 PR 审查提示词 |

## 内容完整性边界

- 不虚构文献、DOI、期刊、实验结果或证据链。
- 不将选题扩展为普通淫羊藿药理综述或泛化的植物营养综述。
- 不在第一轮任务中生成完整综述正文。
- 若后续写入具体文献，必须记录可验证来源并保持纳排过程可追溯。

## 第一个 Issue 模板

```markdown
Title: TASK_001: 初始化综述检索与写作骨架

请执行 `TASKS/TASK_001.md`，为以下综述主题建立第一轮工作文件：

《营养调控淫羊藿黄酮醇苷积累的研究进展：栽培管理、代谢通路与多组学解析》

验收文件：
- literature/search_strategy.md
- literature/literature_matrix_template.csv
- literature/excluded_records_template.csv
- manuscript/review_spine.md
- manuscript/detailed_outline_CN.md
- figures/figure_plan.md
- reports/CLAUDE_REPORT_001.md

约束：
- 不生成完整综述正文。
- 不虚构文献、DOI、期刊或研究结果。
- 所有内容必须保持“营养调控-淫羊藿黄酮醇苷-多组学证据”的主线。

@claude 请执行 `TASKS/TASK_001.md`，创建以上文件并提交 Pull Request。
```
