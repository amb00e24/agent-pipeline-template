# Decisions Log

Living record of the decisions behind this agentic delivery pipeline. Grouped by area. Each decision has a status and a date. When a decision changes, edit the entry and add a line under "History" rather than deleting it.

Status: **Decided** (agreed with Andrew), **Proposed** (suggested, awaiting confirmation), **Open** (question still to answer).

Last updated: 2026-12-04

---

## 1. Goals and constraints

| Decision | Status | Date |
|---|---|---|
| Build a reusable pipeline for creating applications and websites, with agents doing most of the work | Decided | 2026-12-04 |
| Keep everything free except the Claude subscription (free tiers only for tools and hosting) | Decided | 2026-12-04 |
| Start from the Superpowers methodology (https://github.com/obra/superpowers) and build on top of it | Decided | 2026-12-04 |
| First things to build with it: websites and web apps (JS/TS), internal tools and automations, mobile apps | Decided | 2026-12-04 |

## 2. Repository decisions

| Decision | Status | Date |
|---|---|---|
| GitHub account: `amb00e24` | Decided | 2026-12-04 |
| Template repo: `amb00e24/agent-pipeline-template`, used as the starting point for every new project | Decided | 2026-12-04 |
| Branching: trunk-based. Short-lived `feat/*`, `fix/*` branches off `main`, squash merge, `main` always deployable | Proposed | 2026-12-04 |
| Pull request required for every change to `main`; branch protection on | Proposed | 2026-12-04 |
| Agents work in isolated git worktrees (Superpowers default) | Decided | 2026-12-04 |
| Guardrails for agents live in `CLAUDE.md` in the repo | Decided | 2026-12-04 |
| Only the repo owner can trigger the agent (`@claude` comment or `claude` label) | Proposed | 2026-12-04 |

## 3. Agent and workflow decisions

| Decision | Status | Date |
|---|---|---|
| Methodology: Superpowers (brainstorm, plan, worktrees, subagent-driven development, TDD, code review, finish branch) | Decided | 2026-12-04 |
| Install via `/plugin install superpowers@claude-plugins-official` | Decided | 2026-12-04 |
| Editor: VS Code with the Claude plugin | Decided | 2026-12-04 |
| Remote agent runtime: GitHub Actions, triggered by issue labels and `@claude` comments; agent opens a PR and asks questions as comments | Decided | 2026-12-04 |
| Agent authentication: Claude subscription token (not an API key). Note: subject to subscription usage limits | Decided | 2026-12-04 |

## 4. Remote control and communication

| Decision | Status | Date |
|---|---|---|
| Slack is the channel for agent questions and notifications. Workspace: `amb00e.slack.com` | Decided | 2026-12-04 |
| Slack is one-way notifications through an incoming webhook (secret `SLACK_WEBHOOK_URL`), set up by Andrew from `docs/slack-app-manifest.yml`. Simpler and free; no bot token needed | Proposed | 2026-12-04 |
| Agents ask questions as GitHub issue/PR comments; Slack pings Andrew with a link, and he replies on GitHub (web or mobile) | Proposed | 2026-12-04 |

## 5. Deployment and hosting decisions

| Decision | Status | Date |
|---|---|---|
| Hosting: Cloudflare (Pages and Workers, D1 for SQL, KV, R2), free tier | Decided | 2026-12-04 |
| Preview deploy for every pull request is automatic | Proposed | 2026-12-04 |
| **Production deploys wait for Andrew's approval**, even when every check passes (GitHub environment with required reviewer) | Decided | 2026-12-04 |

## 6. Quality and testing decisions

| Decision | Status | Date |
|---|---|---|
| Test-driven development enforced by Superpowers | Decided | 2026-12-04 |
| CI gates: lint, typecheck, Vitest unit tests, Playwright end-to-end tests, coverage threshold | Proposed | 2026-12-04 |
| Mutation testing as a later addition once the base gates are stable | Open | 2026-12-04 |

## 7. Security decisions

| Decision | Status | Date |
|---|---|---|
| Required checks on every PR: CodeQL, Dependabot updates, Gitleaks secret scan, Semgrep, Trivy, `npm audit` | Proposed | 2026-12-04 |
| Third-party GitHub Actions pinned to full commit SHAs (Semgrep rule `github-actions-mutable-action-tag` enforces it); Dependabot cooldown of 7 days before bumping | Proposed | 2026-12-04 |
| CodeQL runs only once a project has JS/TS source; Slack notify skips quietly when the webhook secret is unset | Decided | 2026-12-04 |
| Secrets live only in GitHub and Cloudflare secret stores, never in the repo | Proposed | 2026-12-04 |
| Agents cannot merge to `main` or deploy to production without approval | Decided | 2026-12-04 |

## 8. Reliability, metrics and dashboards

| Decision | Status | Date |
|---|---|---|
| Observability on free tiers: Cloudflare Analytics and Workers Logs, Sentry, uptime checks, Grafana Cloud dashboard | Proposed | 2026-12-04 |
| SLO template and incident runbook template included in the repo | Proposed | 2026-12-04 |

## 9. Mobile

| Decision | Status | Date |
|---|---|---|
| Mobile apps use Expo (React Native) with EAS builds on the free tier | Proposed | 2026-12-04 |

## 10. Open questions

- Should mutation testing be in the first version of the gates?
- Which real app proves the pipeline first (Work Buffer, resolutions buddy app, or another)?

## History

- 2026-12-04: Initial log created from the planning conversation.
- 2026-12-04: First CI runs: CodeQL failed (no JS/TS source), Semgrep failed (mutable action tags, Dependabot cooldown), Slack notify failed (no webhook yet). Fixed the first and last; SHA pinning applied in the same PR to fix Semgrep.
- 2026-12-04: Slack changed from bot token to incoming webhook; added CLAUDE.md, CI, security, deploy, agent and Slack workflows.
