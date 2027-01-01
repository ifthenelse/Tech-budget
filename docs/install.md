# Install Tech Budget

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

For Continue, replace `.agents/skills` in both commands with `.continue/skills`. Open a new agent session and ask it to use `tech-budget`. See the [installation guide](install.md) for Aider and prerequisites.

### Skills.sh

```sh
npx skills add ifthenelse/Tech-budget --skill tech-budget
```

### Aider

Clone the skill next to your target working tree. Open Aider from that target project with the skill entry point as read-only context:

```sh
git clone https://github.com/ifthenelse/Tech-budget.git ../tech-budget-skill
aider --read ../tech-budget-skill/SKILL.md
```

Then ask: “Use Tech Budget to report this month’s extra spend and record the budget in this project.” If Aider needs a bundled file, add it with `/read-only`, using its path in the skill checkout. Keep assets/AGENTS.md accessible. Run any required shell steps in the target project's terminal or with Aider's `/run`.

Follow the skill-specific prerequisites even when your agent can load the instructions. For an agent without native skill discovery, open the skill's `SKILL.md` and provide its companion files from the same checkout.

### Billing access

Provide any available provider billing credentials through the environment of the process executing the checks. The skill uses `gh`, `curl` and `jq` where applicable, plus supported provider billing consoles. Use the provider console when no billing credential or endpoint is available. Report missing totals as unknown.
