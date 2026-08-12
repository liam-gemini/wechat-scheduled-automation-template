# Repository Guidelines

## Project Structure & Module Organization

This is a documentation-only repository containing reusable prompt templates for scheduled WeChat web automation.

- `README.md` introduces the project and links to both templates.
- `微信定时自动化任务模板.md` is the Chinese template.
- `wechat-scheduled-automation-prompt-template.md` is the English, model-oriented template.
- `AGENTS.md` defines contribution expectations.

There are no source, test, build, or generated-asset directories. Keep new documentation at the repository root unless the number of files grows enough to justify a dedicated `docs/` directory.

## Validation and Development Commands

No build system or package installation is required. Validate changes with standard Git and search tools:

```powershell
git diff --check
git diff --stat
rg -n "\{\{.*\}\}" *.md
git status -sb
```

`git diff --check` detects whitespace errors. `rg` helps review template placeholders, and `git status -sb` confirms that only intended files changed. Also preview Markdown in GitHub or a compatible renderer to verify headings, lists, tables, links, and fenced YAML.

## Writing Style & Naming Conventions

Use UTF-8 Markdown, short paragraphs, descriptive headings, and CommonMark-compatible formatting. Add a blank line before and after lists and fenced blocks. Use backticks for filenames, commands, configuration keys, and placeholders.

Write placeholders as `{{DESCRIPTIVE_NAME}}` in English and `{{清晰名称}}` in Chinese. Prefer lowercase kebab-case for new English filenames, for example `task-safety-checklist.md`. Keep the Chinese and English templates conceptually aligned, but optimize each for its audience instead of translating mechanically.

## Testing Guidelines

There is no automated test framework or coverage target. Every documentation change must pass `git diff --check`, render correctly, preserve valid relative links, and avoid contradictory safety instructions. When modifying YAML examples, verify indentation manually and ensure all referenced placeholders are explained.

## Commit & Pull Request Guidelines

Existing commits use short, imperative Chinese summaries such as `添加使用说明`. Follow that concise style, or use an equally clear imperative English message. Keep each commit focused on one documentation change.

Pull requests should explain what changed, why it improves the templates, and how the Markdown was validated. Link related issues when available. Include screenshots only when a rendering change cannot be reviewed clearly from the diff.

## Security & Safety

Never commit passwords, cookies, tokens, personal data, screenshots containing credentials, or real business records. Preserve safeguards against bypassing verification, access controls, rate limits, and duplicate side-effecting actions.
