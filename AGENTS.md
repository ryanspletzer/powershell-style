# powershell-style

A plugin and single-plugin marketplace that ships the `powershell-style` skill,
based on the PoshCode PowerShell Practice and Style guide.
It targets Claude Code and the Antigravity CLI.

## Layout

- `skills/powershell-style/SKILL.md` — the skill entry point with the quick reference.
- `skills/powershell-style/references/` — detailed topic guides
  (naming, functions, error handling, output, documentation, performance, security).
- `.claude-plugin/` — Claude Code `plugin.json` and `marketplace.json`.
- `.antigravity-plugin/plugin.json` — Antigravity CLI manifest.
- `.github/workflows/ci.yml` — markdownlint and actionlint checks.

## Conventions

- All Markdown must pass `markdownlint-cli2` (config in `.markdownlint.yaml`):
  `npx --yes markdownlint-cli2@0.24.2 "**/*.md" "#node_modules"`.
- Use semantic line breaks (one sentence per line).
- Keep the plugin manifests consistent with each other when changing the name or version.
- `AGENTS.md` is the only agent-instruction file; do not add a `CLAUDE.md`.
