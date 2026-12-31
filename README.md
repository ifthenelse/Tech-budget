# Tech Budget

![Tech Budget logo](docs/assets/icon.png)

Track monthly spending for GitHub, OpenAI, Mistral and Claude, with a default of zero extra spend. The skill reads available month-to-date billing totals, reports cap status and records the budget in `AGENTS.md`.

## Install

```sh
npx skills add ifthenelse/Tech-budget --skill tech-budget -a codex
```

See the [installation guide](docs/install.md) for Claude Code, Continue, Cursor, Goose, Hermes Agent, Aider and Ollama.

## Use

In your project, ask your agent: “Use Tech Budget to report this month’s extra spend and record the budget in this project.”

If you omit the budget, the skill uses the project’s existing budget or defaults to zero extra spend. A billing lookup without access yields **unknown**. A spending cap can be changed only after explicit approval.

[Skill instructions](SKILL.md) · [Changelog](CHANGELOG.md) · [Project site](https://ifthenelse.github.io/Tech-budget/)
