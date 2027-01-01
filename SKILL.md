---
name: tech-budget
description: Track monthly GitHub, OpenAI, Mistral and Claude spending and record project budget rules in AGENTS.md. Use for usage, billing, spending limits or monthly budgets. The default is zero extra spend.
---

# Tech budget

Reply in the user's language, briefly.

## 1. Budget
Use, in order: the amount in the user's request; the one in the project's `AGENTS.md` (`tech-budget` block); otherwise **zero extra spend**.
"Extra" = anything beyond subscription fees already being paid: overage, pay-as-you-go, usage credits, prepaid credit top-ups or consumption.
Budgets are monthly. If a single total is given for the four providers, compare the sum with it; do not invent a split.

## 2. Read month-to-date extra spend
Prefer a CLI over an MCP server. Run where the user's credentials are (their computer if connected). Keys come from environment variables only: never ask for one in chat, print it or write it to a file. No key or no access: ask the user to open the page and report the figure, or mark it **unknown**. Fetch only totals.

| Provider | Command | If unavailable |
|---|---|---|
| GitHub | `GH_TOKEN=$GITHUB_BILLING_TOKEN gh api "/users/LOGIN/settings/billing/usage/summary?year=YYYY&month=M" --jq '[.usageItems[].netAmount]\|add // 0'` (fine-grained token, "Plan" read) | https://github.com/settings/billing |
| OpenAI | `curl -s "https://api.openai.com/v1/organization/costs?start_time=$(date -u -d "$(date -u +%Y-%m-01)" +%s 2>/dev/null \|\| date -u -j -f %F "$(date -u +%Y-%m-01)" +%s)&limit=31" -H "Authorization: Bearer $OPENAI_ADMIN_KEY" \| jq -e '[.data[].results[].amount.value\|tonumber]\|add // 0'` | Settings > Organization > Usage |
| Claude API | `/v1/organizations/cost_report` with `$ANTHROPIC_ADMIN_KEY` (organizations only, not individual accounts) | Console cost page |
| Claude plan | no CLI for billed credits | claude.ai Settings > Usage (usage credits) |
| Mistral | `GET https://api.mistral.ai/v1/admin/usage?month=M&year=YYYY`, header `x-api-key: $MISTRAL_ADMIN_KEY` (Enterprise only) | https://admin.mistral.ai, API > Usage |

A failed call or an error body is **unknown**, never zero. GitHub figures exclude organization-billed usage. Keep each provider's currency; say so if converting.

## 3. Report
One table: provider, extra spend, budget, hard cap (yes/no/unverified), status.
Status: `OK` below 80%; `WARN` at 80% or more; `STOP` above the budget, or any extra spend when the budget is zero; `UNKNOWN` if not read.

## 4. Stay within budget
Alerts do not block; only a hard cap does. Point to it, and change it only after an explicit yes:
- GitHub: Billing > Budgets and alerts, amount = budget, "stop usage" on.
- OpenAI: Organization limits > Spend, with "Enforce a hard limit" on.
- Claude plan: usage credits off (zero) or monthly spend limit. Claude API: Console spend limit.
- Mistral: Admin > Billing > Limits; for zero, do not enable pay-as-you-go.

Never buy credits, enable pay-as-you-go or raise a limit on your own.
On `WARN` or `STOP`, propose the cheapest fix first: run CI locally or on a self-hosted runner, drop macOS/Windows jobs, add concurrency cancel and path filters, smaller model, fewer tokens, wait for the reset.

## 5. Write the rules to AGENTS.md
When run inside a project, add `assets/AGENTS.md` to its root `AGENTS.md`, with the agreed budget on the `Budget` line. Replace an existing `tech-budget` block instead of adding a second one. Skip convention bullets the file already states, keep all other text, keep the file under 200 lines.
