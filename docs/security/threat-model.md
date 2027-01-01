# Tech Budget threat model

This review covers the skill source, its marketplace bundle, installation and publication surfaces, and repository workflows. Priorities reflect impact and required access. The public scanner verdicts describe older snapshots and will be reassessed by their providers.

The skill retrieves account-level usage totals and writes a budget block to the approved project root. Local credential storage, billing consoles, provider API responses and the project filesystem are separate trust boundaries. Billing credentials, account-level usage and the budget policy are the primary assets.

| Priority | Risk and scanner mapping | Mitigation and remaining exposure |
| --- | --- | --- |
| High | E004. Repository instructions previously gave cloud agents standing authority to push branches and open PRs without task-specific approval. | Remove the standing grant. Budget checks authorize reads and the requested budget file update. |
| High | Gen Agent Trust Hub CREDENTIALS_UNSAFE. An administrative key in process arguments, logs or a redirect can be disclosed to another process or host. | Use official consoles or approved read-only clients. Keep credentials local to the client and exclude them from arguments, logs, project files and redirects. |
| High | Incomplete, malformed or failed reads could be treated as zero and lead to unapproved spending. | Require a complete, validated total. Report unknown when the total or its classification is uncertain. Spending changes require explicit approval. |
| Medium | W012. Installing from a mutable ref can replace instructions that operate near billing data. | Verify the publisher, pin a reviewed commit and verify the packaged skill in CI. |
| Medium | W013. An untrusted checkout could redirect a budget-file edit outside the project or use a budget block to introduce unrelated permissions. | Scope the update to the approved root AGENTS.md. Refuse symlinks. Write only budget rules and project conventions. |
| Low | Account-level totals can include usage unrelated to the project. Billing results can contain sensitive account data. | Report what is attributable, preserve currency and avoid committing raw responses or account identifiers. |

## Verification

The Security audit workflow checks changed Git history for secrets on pull requests and pushes, scans reachable history on schedule, checks GitHub Actions configuration, and compares packaged skill files with the canonical copies.

Public scanner reports from [Snyk](https://skills.sh/ifthenelse/tech-budget/tech-budget/security/snyk), [Gen Agent Trust Hub](https://skills.sh/ifthenelse/tech-budget/tech-budget/security/agent-trust-hub), and [Socket](https://skills.sh/ifthenelse/tech-budget/tech-budget/security/socket).

## Snyk release gate

GitHub release workflows scan the exact commit before publishing. Configure
`SNYK_TOKEN` as a GitHub Actions secret in each repository. The audit can also
run separately by dispatching **Snyk release audit** on the default branch.

The gate scans both skill entry points and their resources from a snapshot of
tracked files. Snyk receives the submitted skill content for analysis. The
workflow prints finding names and scores and fails on high or critical results
(scores of 600 or greater), missing results, and scanner or authentication
errors. Low and medium scores remain visible in the log. This scan does not
refresh the public Skills.sh report.

[Agent Scan JSON format](https://github.com/snyk/agent-scan/blob/v0.7.5/docs/json-output.md) · [Risk scores](https://github.com/snyk/agent-scan/blob/v0.7.5/docs/risks.md#risk-scores)
