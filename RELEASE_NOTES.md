# Release Notes / 发布说明

## v1.0.0 - Initial Public Release / 首次公开发布

中文

本次版本为该技能仓库的首次公开发布，整理并发布了两项面向中文科研写作与 Word 审阅流程的 Codex skills。

本版本包含：

- `chinese-proposal-polish`
  - 面向中文科研项目书、基金申请书和研究计划书的术语核查、逐句润色、语病检查与可回溯修订建议
- `docx-review-bridge`
  - 面向 `.docx` 文档的批注式审阅桥接技能，强调评论优先、逐句审阅与可回溯修订
- 双语 `README.md`
- `agents/openai.yaml` 元数据
- `MIT` 许可证

当前技能特性包括：

- 逐句审阅中文科研文本
- 检查术语、标点、语病、错别字与“的、地、得”
- 对含 Word 数学对象的句子跳过语言核查
- 优先生成简短、可执行、可回溯的批注

English

This is the initial public release of the repository, publishing two Codex skills for Chinese academic proposal writing and Word-based review workflows.

This release includes:

- `chinese-proposal-polish`
  - terminology checks, sentence-level polishing, grammar review, and traceable revision suggestions for Chinese academic proposal writing
- `docx-review-bridge`
  - a comment-first review bridge for `.docx` workflows with sentence-level, traceable review guidance
- bilingual `README.md`
- `agents/openai.yaml` metadata
- an `MIT` license

Current capabilities include:

- sentence-level review for Chinese academic writing
- checks for terminology, punctuation, grammar, typos, and `的 / 地 / 得`
- skipping language review for sentences that contain Word math objects
- short, actionable, traceable review comments
