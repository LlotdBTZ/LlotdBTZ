# MS Dev Console

| | |
| --- | --- |
| **Repo** | [LlotdBTZ/MS-Dev-Console](https://github.com/LlotdBTZ/MS-Dev-Console) |
| **Status** | Active - 3.7.44 |
| **Stack** | Electron 45, Node.js, Claude Agent SDK, Microsoft Graph, Azure Resource Manager, Exchange Online PowerShell, AWS and Google Cloud APIs; Windows 10/11 |
| **More detail** | The repo's README (full diagrams), DEVELOPMENT.md and docs/DECISIONS.md |

## Description

A Windows desktop workspace for administrators who manage many Microsoft 365 and
Azure tenants. It hosts every Microsoft admin portal (Azure, Entra, Intune,
Defender, Exchange, Purview and more) in one window, for both the Commercial and
GCC High government clouds, with AWS and Google Cloud consoles beside them. Each
tenant gets its own isolated profile: its own sign-in, browser session, files and
AI assistant.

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
- AWS and Google Cloud profiles: sign-in kept per profile, and read-only posture
  tools limited to a fixed list and to the profile's own account or project.
- Read tools that save clicking through portals: PIM role settings in one read,
  and Defender advanced hunting next to Log Analytics KQL.
- Portal automation that works inside Azure's embedded frames, including a click
  or typing at a point on a screenshot, each approved for that exact element.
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
    Other["AWS or Google Cloud<br/>read-only"]
    Disk["Local PC<br/>encrypted vault,<br/>workspaces, audit logs"]

    You --> Window <--> Main --> Agent --> Gate --> Tools --> MS
    Tools --> Other
    Gate -. "approval card" .-> Window
    Main --- Disk
```

### Delivery pipeline

```mermaid
flowchart LR
    Branch["Feature branch"] --> Local["Local gates<br/>syntax, lint, unit tests,<br/>smoke tests, secret-scan hooks"]
    Local --> PR["Pull request"]
    PR --> CI["PR check + secret scan<br/>GitHub Actions, Windows<br/>includes launching the app"]
    CI --> Merge["Merge to main"]
    Merge --> Signed["Signed-in release test<br/>real agent turns on a TEST tenant,<br/>recorded as a commit status"]
    Signed --> Build["Release workflow: build job<br/>read-only token, every gate again,<br/>refuses without the signed-in pass"]
    Build --> Publish["Publish job<br/>the only write token"]
    Publish --> Installed["Installed copies<br/>check hourly, update in background"]
```

## CI/CD pipeline

### What runs

| Stage | Trigger | Where | What it does |
| --- | --- | --- | --- |
| Local gates | Every change | Developer PC | Syntax check, ESLint, unit tests (Node's built-in runner); smoke tests that launch the app and drive it over the Chrome DevTools Protocol; gitleaks pre-commit and pre-push hooks |
| PR check | Pull request to `main` (skipped for docs-only changes) | GitHub Actions, `windows-latest` | `npm ci`, syntax check, lint, unit tests, `npm audit` on shipped packages, `npm audit signatures`, and the smoke test that launches the app |
| Secret scan | Every pull request and push to `main` | GitHub Actions | gitleaks, docs included, from a release binary checked against a pinned SHA-256 |
| Signed-in release test | Before every release | Developer PC | `npm run smoke:release` starts the app, runs real agent turns against a TEST tenant (approval cards, popout, bundled CLI) and posts the result as a commit status |
| Release | Run by hand on `main` | GitHub Actions: Windows build job, Linux publish job | The build job re-runs every gate, checks the bundled speech-to-text files against pinned hashes and refuses without a signed-in pass on that exact commit; the publish job creates the GitHub release only when asked |
| Dependency updates | Weekly | Dependabot | Grouped update PRs, each waiting 7 days after a package's release; agent SDK and Electron updates need the signed-in test before the next release |
| Deploy | New release published | Each installed copy | Checks hourly, downloads in the background, offers Restart to update |

### Why this pipeline

- **A Windows runner, not Linux.** The app is Windows-only and its unit tests
  rely on Windows path rules (`C:\` drives and UNC network paths). On Linux they
  would fail for reasons that are not bugs.
- **The PR check starts the app.** The smoke test used to run only at release
  time or on my PC, where its windows interrupt work. Windows runner minutes
  cost twice as much as Linux ones, so docs-only PRs skip the check.
- **Releases are built in CI, published only when asked.** A clean runner builds
  the same way every time. The build job holds a read-only token; the publish
  job, the only one with write access, runs only when Publish is ticked, so a
  check-and-build run is safe at any time.
- **A release needs real agent turns.** The signed-in test is the only one that
  exercises the approval gate, the cards and the bundled CLI against a real
  tenant, and it had been skipped for four releases in a row. It now posts a
  commit status, and the release refuses without a pass on that exact commit.
  There is no override.
- **No secrets in CI.** Workflow tokens are read-only apart from the publish
  job, the PR check uses `pull_request` (never `pull_request_target`), and every
  action is pinned to a commit SHA so a moved tag cannot change what runs.
- **Ship-focused audits.** The release blocks on advisories in packages that ship
  in the installer and on npm registry signatures. It does not block on
  build-tool advisories that never reach users; those are tracked and fixed
  separately.
- **The signed-in test stays on my PC.** Running it in CI would mean storing a
  tenant sign-in and a Claude account at GitHub.
- **The installer stays unsigned, on purpose.** Only I install it. In CI a
  signing key would be reachable by anyone who can push to the repo, so it
  would add cost without adding update integrity.
- **Rejected:** a Linux runner (tests assume Windows), an override for the
  signed-in gate (the point is that it cannot be skipped quietly), paid code
  signing, and a full `npm audit` gate (it would block every release on
  build-tool advisories that do not ship).

## Data and security

- Each tenant is a separate browser session partition. The assistant's file
  tools are confined to that tenant's folders and refuse network shares.
- Saved passwords and tokens are encrypted with the Windows account key (DPAPI).
  Tokens are sent only to the resolved Microsoft endpoint.
- Text from outside sources (email, alerts, web pages) is treated as untrusted,
  and reading it tightens the approval rules for the rest of the conversation.
- Conversation search reads only the history of the profile, engine and account
  on screen, so it can never surface another tenant's conversations.
- The installed build has Electron's fuses on: it cannot be run as plain Node,
  given `NODE_OPTIONS` or a debugger, started with remote debugging, or run with
  an edited `app.asar`. Portal sign-in cookies are encrypted on disk.
- Tenant data stays on the local PC; only code goes to GitHub.
