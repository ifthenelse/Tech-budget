# Install Tech Budget

[Skills.sh listing](https://skills.sh/ifthenelse/tech-budget/tech-budget)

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
