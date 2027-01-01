# Tech Budget

<img src="docs/assets/icon.png" width="300" height="300" alt="Tech Budget logo">

Agent skill for tracking monthly GitHub, OpenAI, Mistral and Claude spending and recording project budget rules in AGENTS.md.

## Installation

[Find Tech Budget on Skills.sh](https://skills.sh/ifthenelse/tech-budget/tech-budget).

Run one command from your project directory with Node.js 22.20 or later and npm. The Skills.sh command prompts you to select an agent. The other commands target a specific client.

| Install via | Command |
| --- | --- |
| Skills.sh | `npx skills add ifthenelse/Tech-budget --skill tech-budget` |
| Claude Code | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a claude-code` |
| Cursor | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a cursor` |
| Codex | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a codex` |
| GitHub Copilot | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a github-copilot` |
| Windsurf | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a windsurf` |
| Gemini CLI | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a gemini-cli` |
| Cline | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a cline` |
| Amp | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a amp` |
| Antigravity | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a antigravity` |
| OpenClaw | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a openclaw` |
| Hermes Agent | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a hermes-agent --global` |
| Continue | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a continue` |
| Goose | `npx skills add ifthenelse/Tech-budget --skill tech-budget -a goose` |

Hermes Agent uses a global install in its active profile. Open or reload your agent in the target project and ask it to use `tech-budget`. In Codex, you can invoke `$tech-budget`. For GitHub Copilot, use an [Agent Skills-compatible client](https://docs.github.com/en/copilot/concepts/agents/about-agent-skills).

The client list includes the ten featured on the [Skills.sh homepage](https://skills.sh), plus Hermes Agent, Continue and Goose.

[Aider, manual installation and prerequisites](docs/install.md)

## Use

In your project, ask your agent: “Use Tech Budget to report this month’s extra spend and record the budget in this project.”

If you omit the budget, the skill uses the project’s existing budget or defaults to zero extra spend. A billing lookup without access yields **unknown**. A spending cap can be changed only after explicit approval.

[Skill instructions](SKILL.md) · [Changelog](CHANGELOG.md) · [Project site](https://ifthenelse.github.io/Tech-budget/)
