# Tech Budget

<img src="docs/assets/icon.png" width="300" height="300" alt="Tech Budget logo">

Agent skill for tracking monthly GitHub, OpenAI, Mistral and Claude spending and recording project budget rules in AGENTS.md.

## Installation

### Codex marketplace

```sh
codex plugin marketplace add ifthenelse/Tech-budget
codex plugin add tech-budget@tech-budget
```

### Claude Code marketplace

Inside Claude Code, run:

```text
/plugin marketplace add ifthenelse/Tech-budget
/plugin install tech-budget@tech-budget
```

### Gemini CLI

```sh
gemini skills install https://github.com/ifthenelse/Tech-budget.git --scope workspace
```

### Other agents

In the root of your project, choose the skill directory for your client and clone the repository into it. These are project-level skill directories.

| Agents | Directory |
| --- | --- |
| Cursor, GitHub Copilot, Windsurf, Cline, Amp, Antigravity, OpenClaw and Goose | `.agents/skills/` |
| Continue | `.continue/skills/` |
| Hermes Agent | `.agents/skills/` |

For example, to install in the shared project skill directory:

```sh
mkdir -p .agents/skills
git clone https://github.com/ifthenelse/Tech-budget.git .agents/skills/tech-budget
```

For Continue, replace `.agents/skills` in both commands with `.continue/skills`. Open a new agent session and ask it to use `tech-budget`. See the [installation guide](docs/install.md) for Aider and prerequisites.

### Skills.sh

For a reproducible installation, review the publisher and pin a reviewed Git commit. Apply the same review before updating a marketplace plugin.

```sh
npx skills add ifthenelse/Tech-budget --skill tech-budget
```

## Use

In your project, ask your agent: “Use Tech Budget to report this month’s extra spend and record the budget in this project.”

If you omit the budget, the skill uses the project’s existing budget or defaults to zero extra spend. A billing lookup without access yields **unknown**. A spending cap can be changed only after explicit approval.

[Skill instructions](SKILL.md) · [Changelog](CHANGELOG.md) · [Project site](https://ifthenelse.github.io/Tech-budget/)
