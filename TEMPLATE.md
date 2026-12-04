# <Project name>

| | |
| --- | --- |
| **Repo** | [owner/repo](https://github.com/owner/repo) |
| **Status** | Active / Maintenance / Planned / Archived - current version `x.y.z` |
| **Stack** | Languages, frameworks, where it runs |
| **More detail** | Links to README, DEVELOPMENT, CHANGELOG, DECISIONS |

## Description

Two or three sentences: what it does, who uses it, and the problem it solves.
Then a short list of the main features.

## Diagrams

### How it fits together

A Mermaid diagram of the main parts and what talks to what. Keep it to one
screen; link to the repo for detailed diagrams.

```mermaid
flowchart LR
    User --> App --> Service
```

### Delivery pipeline

A Mermaid diagram from commit to running in production.

## CI/CD pipeline

### What runs

| Stage | Trigger | Where | What it does |
| --- | --- | --- | --- |
| PR check | Pull request to `main` | GitHub Actions | ... |
| Release | ... | ... | ... |
| Deploy | ... | ... | ... |

### Why this pipeline

- The constraint that drove each choice (platform, cost, security, hosting).
- The alternatives that were considered and why they were not chosen.
- Link to the decision record if there is one.

## Data and security

What data the project touches, where it is stored, and which secrets it needs
(names only, never values).
