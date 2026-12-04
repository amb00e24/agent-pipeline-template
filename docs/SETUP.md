# One-time setup

Everything here is done by Andrew in the GitHub, Slack and Cloudflare web UIs. Agents cannot do these steps.

## 1. Claude subscription token (for the agent)
1. On a machine with Claude Code installed, run `claude setup-token` and sign in with your Claude subscription.
2. Copy the token it prints.
3. GitHub repo, Settings, Secrets and variables, Actions, New repository secret: name `CLAUDE_CODE_OAUTH_TOKEN`, paste the token.
4. Install the Claude GitHub app on the repo if it is not installed yet: https://github.com/apps/claude

Note: runs use your subscription usage limits.

## 2. Slack notifications
1. In `amb00e.slack.com`, create a channel such as `#agents`.
2. Go to https://api.slack.com/apps, Create New App, From a manifest, pick the workspace, paste `docs/slack-app-manifest.yml`.
3. Features, Incoming Webhooks: activate, Add New Webhook to Workspace, choose `#agents`, copy the URL.
4. GitHub repo secret: name `SLACK_WEBHOOK_URL`, paste the URL.

Slack is one-way (notifications). To answer an agent, tap the link in Slack and reply on the GitHub issue or PR; this is simple and free.

## 3. Production approval gate
1. GitHub repo, Settings, Environments, New environment: `production`.
2. Tick Required reviewers and add `amb00e24`. Optionally restrict deployment branches to `main`.
3. Create a second environment named `preview` with no reviewers.

## 4. Branch protection
GitHub repo, Settings, Rules, New branch ruleset for `main`:
- Require a pull request before merging.
- Require status checks: CI (quality, e2e) and Security (secrets, codeql, semgrep, trivy, npm-audit).
- Block force pushes. Require linear history.

## 5. Cloudflare (when a project is ready to deploy)
1. Create a free Cloudflare account and a Pages project.
2. Create an API token with Cloudflare Pages edit permission; note the account ID.
3. GitHub secrets: `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.
4. GitHub repository variables: `CLOUDFLARE_PAGES_PROJECT` (project name) and optionally `CLOUDFLARE_PAGES_OUTPUT_DIR` (default `dist`).

## 6. Optional
- Turn on Dependabot alerts and secret scanning in Settings, Code security.
- In VS Code, install the Claude Code extension, then run `/plugin install superpowers@claude-plugins-official`.
