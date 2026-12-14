# MS Dev Console

| | |
| --- | --- |
| **Repo** | [LlotdBTZ/MS-Dev-Console](https://github.com/LlotdBTZ/MS-Dev-Console) |
| **Status** | Active - 3.7.39 |
| **Stack** | Electron 45, Node.js, Claude Agent SDK, Microsoft Graph, Azure Resource Manager, Exchange Online PowerShell; Windows 10/11 |
| **More detail** | The repo's README (full diagrams), DEVELOPMENT.md and docs/DECISIONS.md |

## Description

A Windows desktop workspace for administrators who manage many Microsoft 365 and
Azure tenants. It hosts every Microsoft admin portal (Azure, Entra, Intune,
Defender, Exchange, Purview and more) in one window, for both the Commercial and
GCC High government clouds. Each tenant gets its own isolated profile: its own
sign-in, browser session, files and AI assistant.

The assistant can act through Microsoft Graph, Azure Resource Manager and Exchange
PowerShell as the signed-in administrator, but every change passes an approval
gate first. It is a fork of the MIT-licensed Flightdeck, rebuilt from the
installed app after the original build tooling was lost, with its own tests,
lint, CI and release process added.

- Sign in once per profile; tenants never share cookies, sessions or files.
- Three assistant modes: Read-only, Approve (every change shows a card with the
  exact change), and Auto-run (still asks for email, client systems and explicit
  questions).
- Playbook Center: a versioned library of Markdown playbooks the assistant can
  run against the tenant, including suites that run steps in order. The public
  repo ships format examples; my own library is kept private.
- Message search: Ctrl+F finds text in the conversation on screen, and the
  history picker searches past conversations, using one shared match rule.
- Encrypted credential vault, per-tenant audit log, and installs that update themselves.

## Diagrams

### How it fits together

An overview; the repo's README has the detailed architecture, the approval-gate
flow, tenant isolation and the update sequence.

```mermaid
flowchart LR
    You(["Administrator"])
    subgraph App["MS Dev Console (Electron)"]
        Window["Main window<br/>portal tabs + assistant panel"]
        Main["Main process<br/>sign-in broker, vault, settings"]
        Agent["Per-tenant assistant<br/>Claude Agent SDK"]
        Gate{"Approval gate"}
        Tools["App tools<br/>Graph, ARM, Exchange PowerShell"]
    end
    MS["Microsoft cloud<br/>Commercial or GCC High"]
    Disk["Local PC<br/>encrypted vault,<br/>workspaces, audit logs"]

    You --> Window <--> Main --> Agent --> Gate --> Tools --> MS
    Gate -. "approval card" .-> Window
    Main --- Disk
```

### Delivery pipeline

```mermaid
flowchart LR
    Branch["Feature branch"] --> Local["Local gates<br/>syntax, lint, unit tests,<br/>smoke tests, secret-scan hooks"]
    Local --> PR["Pull request"]
    PR --> CI["PR check<br/>GitHub Actions, Windows"]
    CI --> Merge["Merge to main"]
    Merge --> Release["Release script<br/>re-runs lint + audits"]
    Release --> Build["Build NSIS installer"]
    Build --> GH["GitHub release"]
    GH --> Installed["Installed copies<br/>check hourly, update in background"]
```

## CI/CD pipeline

### What runs

| Stage | Trigger | Where | What it does |
| --- | --- | --- | --- |
| Local gates | Every change | Developer PC | Syntax check, ESLint, unit tests (Node's built-in runner); smoke tests that launch the app and drive it over the Chrome DevTools Protocol; gitleaks pre-commit and pre-push hooks |
| PR check | Pull request to `main` (skipped for docs-only changes) | GitHub Actions, `windows-latest` | `npm ci`, syntax check, lint, unit tests, `npm audit` on shipped packages, `npm audit signatures` |
| Release | Run by hand after merging | Developer PC | Re-runs lint and both audits, builds the installer with electron-builder, publishes a GitHub release |
| Deploy | New release published | Each installed copy | Checks hourly, downloads in the background, offers Restart to update |

### Why this pipeline

- **A Windows runner, not Linux.** The app is Windows-only and its unit tests
  rely on Windows path rules (`C:\` drives and UNC network paths). On Linux they
  would fail for reasons that are not bugs.
- **CI checks but does not build.** Windows runner minutes cost twice as much as
  Linux ones, so the job skips the Electron download, the build and docs-only PRs.
  It finishes in a few minutes and is a second, independent run of the gates
  the release script enforces.
- **No secrets in CI.** The token is read-only, it uses `pull_request` (never
  `pull_request_target`), and every action is pinned to a commit SHA so a moved
  tag cannot change what runs.
- **Releases are a deliberate manual step.** Installed copies pick up a release
  within an hour, so publishing is triggered on purpose, with a dry-run option.
  The release script repeats lint and the audits, so a check skipped locally is
  still caught.
- **Ship-focused audits.** The release blocks on advisories in packages that ship
  in the installer and on npm registry signatures. It does not block on
  build-tool advisories that never reach users; those are tracked and fixed
  separately.
- **Smoke tests stay local.** They need a desktop session, and the end-to-end
  agent test needs a real test tenant.
- **Rejected:** a Linux runner (tests assume Windows), building the installer in
  CI (paid minutes for something only a release needs), and a full `npm audit`
  gate (it would block every release on build-tool advisories that do not ship).

## Data and security

- Each tenant is a separate browser session partition. The assistant's file
  tools are confined to that tenant's folders and refuse network shares.
- Saved passwords and tokens are encrypted with the Windows account key (DPAPI).
  Tokens are sent only to the resolved Microsoft endpoint.
- Text from outside sources (email, alerts, web pages) is treated as untrusted,
  and reading it tightens the approval rules for the rest of the conversation.
- Conversation search reads only the history of the profile, engine and account
  on screen, so it can never surface another tenant's conversations.
- Tenant data stays on the local PC; only code goes to GitHub.
