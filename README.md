# Projects

Things I have designed, built and run. Each page covers what the project does, how
it is put together, and how it is tested and shipped, including why I chose that
pipeline over the alternatives.

<!-- Add a line or two about yourself and how to reach you here, if you want. -->

## At a glance

| Project | What it is | Built with | Delivery |
| --- | --- | --- | --- |
| [MS Dev Console](projects/ms-dev-console.md) | Windows desktop app that puts every Microsoft 365 and Azure admin portal in one window, with an AI assistant per tenant whose changes need approval first | Electron, Node.js, Claude Agent SDK, Microsoft Graph, Azure Resource Manager | GitHub Actions PR check on Windows; gated release script; self-updating installs |
| [Meal Planner](projects/meal-planner.md) | Self-hosted web app that pulls recipes out of TikTok and Instagram posts and builds a weekly grocery list | Python, FastAPI, SQLite, yt-dlp, ffmpeg, Claude API, Raspberry Pi, Terraform | Full CI and security scanning on GitHub Actions; tag-to-deploy with automatic rollback |

## What these projects show

| Area | Where |
| --- | --- |
| CI/CD design and cost trade-offs | Both: a Windows-only check kept cheap, and a pull-based deploy with health checks and rollback |
| Supply-chain security | SHA-pinned actions, read-only tokens, npm signature checks, hash-locked Python deps, CodeQL, gitleaks, zizmor, OpenSSF Scorecard |
| Security design | MS Dev Console: per-tenant isolation, an approval gate on every write, DPAPI-encrypted secrets, untrusted-text handling |
| AI integration | Both use the Claude API or Agent SDK, with structured output, tool gating and fallbacks |
| Infrastructure as code | Terraform for GitHub repo settings and tag rulesets; Terraform playbooks for Azure |
| Running in production | systemd services and timers, nightly backups, a memory cap on a 1 GB Pi, self-updating desktop installs |
| Writing decisions down | Each repo keeps a `docs/DECISIONS.md` with the alternatives considered |
