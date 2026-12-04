# Agent guardrails

This repo is the template for projects built by agents. Follow these rules in every project created from it.

## Workflow
- Use the Superpowers skills: brainstorm, write a plan, work in a git worktree, subagent-driven development, TDD, code review, finish the branch.
- Write a failing test first. Do not mark work done until tests, lint and typecheck pass locally.
- Prefer small pull requests that do one thing.

## Branching
- Trunk-based. `main` is always deployable.
- Branch names: `feat/<topic>`, `fix/<topic>`, `chore/<topic>`, `docs/<topic>`.
- Never push to `main`. Open a pull request; squash merge after checks pass.
- Commit messages: imperative, under 72 characters on the first line.

## Hard limits (never do these without Andrew's explicit approval)
- Do not deploy to production. Production deploys go through the `production` GitHub environment, which needs Andrew's approval.
- Do not merge your own pull request.
- Do not change branch protection, workflow permissions, secrets or the files in `.github/workflows/` unless the task is explicitly about them.
- Do not commit secrets, tokens or `.env` files. Use GitHub or Cloudflare secrets.
- Do not disable or skip a failing check, test or security scan to make a build pass. Fix the cause or ask.
- Do not add paid services or dependencies with non-permissive licences. The project is free-tier only.

## When you are unsure
Ask Andrew. In GitHub Actions runs, post the question as a comment on the issue or PR and stop; a Slack notification will tell him. Do not guess on anything that affects security, cost, data or production.

## Decisions
Record any decision that changes how the pipeline works in `docs/DECISIONS.md`, in the right section, in the same pull request.

## Stack defaults
- Web: TypeScript, Vitest for unit tests, Playwright for end-to-end tests.
- Hosting: Cloudflare Pages and Workers, D1 for SQL, KV and R2 as needed.
- Mobile: Expo (React Native).
