# Install Tech Budget

Install from the root of the project where you want to use Tech Budget. The installer needs Node.js and npm.

| Client | Install or load |
| --- | --- |
| Codex | Run the command below with `-a codex`. In Codex, invoke `$tech-budget` or ask by name. |
| Claude Code | Use `-a claude-code`. Invoke `/tech-budget` or ask by name. |
| Continue | Use `-a continue`. Open the project in Continue and ask it to use `tech-budget`. |
| Cursor | Use `-a cursor`. Open Agent mode and ask it to use `tech-budget`. |
| Goose | Use `-a goose`. Start Goose in the project and ask it to use `tech-budget`. |
| Hermes Agent | Use `-a hermes-agent -g` to install into the active user's Hermes skill directory. Ask Hermes to use `tech-budget`. |
| Aider CLI | Clone the skill and pass its `SKILL.md` with `--read`, as shown below. |
| Ollama | Use Ollama as the model provider in Goose, then use the Goose instructions. |

```sh
npx skills add ifthenelse/Tech-budget --skill tech-budget -a codex
```

You can install for multiple clients in one command by passing their IDs after `-a`. Restart the agent or open a fresh session if the skill list is cached. Use `npx skills add ifthenelse/Tech-budget --list` to see the skill without installing it. See the [skills CLI agent list](https://github.com/vercel-labs/skills/blob/main/docs/agents.md) for supported paths.

### Aider and Ollama

Clone the skill next to your target working tree. Open Aider from that target project with the skill entry point as read-only context:

```sh
git clone https://github.com/ifthenelse/Tech-budget.git ../tech-budget-skill
aider --read ../tech-budget-skill/SKILL.md
```

Then ask: “Use Tech Budget to report this month’s extra spend and record the budget in this project.” If Aider needs a bundled file, add it with `/read-only`, using its path in the skill checkout. Keep assets/AGENTS.md accessible. Run any required shell steps in the target project's terminal or with Aider's `/run`.

For Ollama, [configure Goose’s Ollama provider](https://docs.ollama.com/integrations/goose), choose a local model that supports tool calling, and run Goose from the target project. The bare `ollama run` command can discuss the supplied Markdown as prompt context. The Goose host provides the skill loader, terminal and file tools needed to execute it.

Follow the skill-specific prerequisites even when your agent can load the instructions. For an agent without native skill discovery, open the skill's `SKILL.md` and provide its companion files from the same checkout.

### Billing access

Provide any available provider billing credentials through the environment of the process executing the checks. The skill uses `gh`, `curl` and `jq` where applicable, plus supported provider billing consoles. Use the provider console when no billing credential or endpoint is available. Report missing totals as unknown.
