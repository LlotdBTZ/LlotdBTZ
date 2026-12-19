# IR Simulator Dojo

| | |
| --- | --- |
| **Repo** | [LlotdBTZ/ir-simulator-dojo](https://github.com/LlotdBTZ/ir-simulator-dojo) |
| **Status** | Active - [play it in your browser](https://llotdbtz.github.io/ir-simulator-dojo/) |
| **Stack** | Plain HTML, CSS and JavaScript ES modules, no build step and no dependencies; Node.js for tests and tooling; hosted on GitHub Pages |
| **More detail** | The repo's README (screenshots, architecture), docs/SCENARIO_AUTHORING.md |

## Description

Incident response practice in the browser. Each scenario is an identity security
incident at a fictional company: investigate and respond with mock identity,
ticketing, chat and code-review tools while the clock runs, then close the ticket
and get graded. Built for interview practice and for learning how identity
investigations work.

- Nine scenarios: MFA fatigue, OAuth consent phishing, token theft, privilege
  escalation, password spray, app credential backdoor, help desk social
  engineering, device code phishing and leaver account abuse.
- Pressure to do the wrong thing: managers who want access back now, and pull
  requests that would weaken security.
- Planted errors to flag on the evidence itself, with decoys that cost points.
- A debrief with a score, what was caught and missed, links to the evidence, and
  a model answer.
- Identity data follows Microsoft Graph resource shapes and field names, so the
  practice carries over to real tools.

## Diagrams

### How it fits together

```mermaid
flowchart TB
    Player(["Player's browser"])
    subgraph Site["Static site (GitHub Pages)"]
        Apps["Mock tools<br/>identity, tickets,<br/>chat, code review"]
        Engine["Engine<br/>world state, sim clock,<br/>action log"]
        Scenarios["Scenarios<br/>data only: seed, timeline,<br/>answer key"]
        Grader["Grader<br/>fixed rules over<br/>the action log"]
    end
    Save[("localStorage<br/>saved progress")]

    Player --> Apps
    Apps -- "actions" --> Engine
    Scenarios --> Engine
    Scenarios --> Grader
    Engine -- "action log" --> Grader
    Engine <--> Save
    Grader -- "results" --> Player
```

### Delivery pipeline

```mermaid
flowchart LR
    Push["Push to main"] --> Unit["Unit tests<br/>engine and grader"]
    Push --> E2E["End-to-end playtest<br/>every scenario in<br/>headless Chrome"]
    Unit --> Build["Stage site<br/>app files only"]
    E2E --> Build
    Build --> Deploy["Deploy to<br/>GitHub Pages"]
    PR["Pull request"] --> Checks["Same tests,<br/>no deploy"]
```

## CI/CD pipeline

### What runs

| Stage | Trigger | Where | What it does |
| --- | --- | --- | --- |
| Unit tests | Every PR and push to `main` | GitHub Actions, Ubuntu | Node's built-in test runner on the engine, the grader for each scenario, saved progress and shortcuts |
| End-to-end playtest | Every PR and push to `main` | GitHub Actions, headless Chrome | Plays every scenario through the real UI twice: a perfect run that must pass with 100, and a run with a critical mistake that must fail on it. Uploads screenshots on failure |
| Deploy | Push to `main`, after both test jobs pass | GitHub Actions | Publishes only the app files to GitHub Pages |
| Action updates | Weekly | Dependabot | One grouped PR for the pinned actions, which runs the same tests |

### Why this pipeline

- **A static site is enough.** There are no accounts and no server-side data, so
  there is no backend to run, patch or pay for.
- **No dependencies and no build step.** What is in the repo is what runs, and
  there are no npm packages to audit. The playtest drives Chrome directly over the
  DevTools protocol instead of adding a browser-testing framework.
- **The tests play the game.** The engine is deterministic, so the same actions
  always give the same grade. One perfect and one failing run per scenario check
  that each can be won, and that a dangerous action still fails it.
- **Grading uses fixed rules, not AI.** Results are repeatable and can be traced
  to the evidence, and the site needs no API key.
- **Least privilege in the workflow.** Actions are pinned to commit SHAs, the
  default token is read-only, and only the deploy job can publish to Pages.

## Data and security

- Everything in the scenarios is fictional. IP addresses come from the ranges
  reserved for documentation (RFC 5737) and the domain uses `.example`.
- Progress is saved in the player's own browser; nothing they do is sent anywhere.
- No secrets: deployment uses the short-lived token GitHub Actions issues.
- Independent project, not affiliated with Microsoft or any other vendor.
