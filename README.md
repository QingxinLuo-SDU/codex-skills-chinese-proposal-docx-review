# Codex Skills for Chinese Proposal Review

中文说明

这是一个面向中文科研项目书与 Word 审阅流程的 Codex skills 仓库，主要用于：

- 中文项目书、基金申请书、研究计划书的学术化润色
- 中文科研文本的逐句批注、语病检查、错别字检查
- `.docx` 文档的可回溯审阅与批注式修订

当前包含两个 skills：

| Skill | 说明 |
| --- | --- |
| `chinese-proposal-polish` | 面向中文科研项目书的术语核查、语言润色、逐句审阅与可回溯修改建议 |
| `docx-review-bridge` | 面向 Word / `.docx` 文档的批注式审阅桥接，强调评论优先、逐句审阅和可回溯修订 |

目录结构

```text
skills/
  chinese-proposal-polish/
    SKILL.md
    agents/openai.yaml
  docx-review-bridge/
    SKILL.md
    agents/openai.yaml
```

使用方式

1. 将本仓库中的 `skills/` 目录复制到你的 Codex skills 目录中。
2. 在需要中文项目书润色时使用 `chinese-proposal-polish`。
3. 在需要处理 Word 审阅、批注或 `.docx` 可回溯修订时配合 `docx-review-bridge` 使用。

设计原则

- 以中文科研写作为中心，而不是通用文案改写
- 优先逐句审阅，而不是只做按段概括
- 批注尽量简短，点明问题即可
- 遇到 Word 数学对象句时跳过语言核查，避免误判公式句

English

This repository contains Codex skills for Chinese academic proposal writing and Word-based review workflows.

It is designed for:

- academic polishing of Chinese grant proposals and research plans
- sentence-level review, typo checking, and grammar-focused comments
- traceable review workflows for `.docx` documents

Included skills

| Skill | Description |
| --- | --- |
| `chinese-proposal-polish` | Polishes Chinese academic proposal text with terminology checks, sentence-level review, and traceable revision suggestions |
| `docx-review-bridge` | Bridges Word / `.docx` review workflows with comment-first, traceable, sentence-level review guidance |

How to use

1. Copy the `skills/` folder into your Codex skills directory.
2. Use `chinese-proposal-polish` for Chinese proposal refinement.
3. Pair it with `docx-review-bridge` when you need comment-style Word review or traceable `.docx` revision workflows.

Principles

- Built for Chinese academic writing, not generic copy editing
- Prioritizes sentence-level review over paragraph-only summaries
- Keeps comments short and actionable
- Skips language review for sentences containing Word math objects to avoid false positives

License / 许可证

- This project is released under the `MIT` License.
- 本项目采用 `MIT` 许可证。

Release Notes / 发布说明

- See [RELEASE_NOTES.md](RELEASE_NOTES.md) for the initial public release notes.
- 初次公开发布说明见 [RELEASE_NOTES.md](RELEASE_NOTES.md)。
