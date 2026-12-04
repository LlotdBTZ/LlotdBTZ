# Meal Planner

| | |
| --- | --- |
| **Repo** | [LlotdBTZ/meal-planner](https://github.com/LlotdBTZ/meal-planner) |
| **Status** | Active - v0.24.2 |
| **Stack** | Python 3.11+, FastAPI, Jinja2, SQLite, yt-dlp, ffmpeg, Claude API; runs on a Raspberry Pi 3 B+ next to Pi-hole |
| **More detail** | The repo's README, CHANGELOG.md, docs/DECISIONS.md, design spec in docs/superpowers/specs |

## Description

Save recipes from TikTok, Instagram and blog links, pick meals for the week, and
copy one combined grocery list into iPhone Notes. Self-hosted on a Raspberry Pi
on the home network.

- Share a post or paste a link; the recipe name and ingredients are extracted
  from the caption, or failing that the spoken audio, on-screen text or photos.
- Review and fix the ingredients, then save.
- Tick meals for the week; get one grocery list grouped by aisle, amounts added up.
- Installable as a Home Screen app; optional single password.

## Diagrams

### How it fits together

```mermaid
flowchart LR
    Phone(["iPhone / browser"])
    subgraph Pi["Raspberry Pi 3 B+ (home network)"]
        App["FastAPI app<br/>uvicorn, systemd, 300 MB cap"]
        DB[("SQLite")]
        YT["yt-dlp + ffmpeg"]
        Timers["systemd timers<br/>autodeploy, backup,<br/>yt-dlp update"]
    end
    Social["TikTok / Instagram / blogs"]
    Claude["Claude API<br/>reads recipes"]
    STT["Speech-to-text API<br/>optional"]

    Phone -- "share link" --> App
    App --> DB
    App --> YT --> Social
    App --> Claude
    App -.-> STT
```

### Delivery pipeline

```mermaid
flowchart LR
    PR["Pull request"] --> CI["CI on GitHub Actions<br/>tests, lint, types, JS,<br/>shellcheck, terraform,<br/>CodeQL, audit, secrets,<br/>workflow lint"]
    CI --> Main["Merge to main"]
    Main --> Tag["Push tag vX.Y.Z<br/>admins only"]
    Tag --> Rel["Release workflow<br/>GitHub Release from CHANGELOG"]
    Rel --> Pull["Pi timer checks GitHub<br/>every 15 minutes"]
    Pull --> Deploy["update.sh<br/>back up DB, install, check /health"]
    Deploy -- "unhealthy" --> Rollback["Roll back to<br/>previous release"]
```

## CI/CD pipeline

### What runs

| Stage | Trigger | Where | What it does |
| --- | --- | --- | --- |
| CI | Every PR and push to `main` | GitHub Actions, Ubuntu | pytest with coverage on Python 3.11 and 3.13 (real ffmpeg tests on 3.11), ruff, mypy, lock-file freshness, JS tests, shellcheck, Terraform validate |
| Security | PR, push, weekly | GitHub Actions | CodeQL, pip-audit on hash-locked deps, gitleaks secret scan, zizmor + actionlint on workflows, OpenSSF Scorecard |
| Release | Push of a `vX.Y.Z` tag on `main` | GitHub Actions | Checks the tag is on `main` and matches `pyproject.toml`, publishes a GitHub Release with that CHANGELOG section |
| Deploy | New release tag | The Pi itself (systemd timer) | Pulls the tag, backs up the database, installs, checks `/health` reports the new version, rolls back if not |

### Why this pipeline

- **The Pi pulls; GitHub never pushes.** The repo is public, so GitHub holds no
  deploy secrets and cannot reach the Pi. Chosen over GitHub Actions deploying
  through Tailscale or SSH, and over a self-hosted runner, which would let
  public-repo workflows run on a home device.
- **Tagging is deploying.** Only tagged commits on `main` ever run on the Pi;
  tags are immutable and admin-only (rulesets managed in `infra/github` with
  Terraform). A bad release is fixed with a new patch tag.
- **Automatic rollback.** The deploy checks `/health` and rolls back on failure,
  so a broken release fixes itself without anyone SSH-ing in. Database changes
  are additive so the previous release still runs after a rollback.
- **Python 3.11 matches the Pi** (Raspberry Pi OS Bookworm); 3.13 catches
  upcoming breakage early.
- **Hash-locked dependencies** match what the Pi installs. yt-dlp is the one
  deliberate exception: the Pi updates it weekly because sites change often, so
  CI tests the latest release too.
- **Heavy security scanning** because the repo is public: CodeQL, secret scan,
  dependency audit, workflow lint and Scorecard. Ubuntu runners are free for
  public repos.
- Why the Pi at all: TikTok and Instagram often block cloud IPs and yt-dlp runs
  poorly on serverless; a home IP gets through. See the design spec, section 4.

## Data and security

- Recipes, photos and the SQLite database stay on the Pi; nightly backups keep
  the last 14.
- Secrets (`ANTHROPIC_API_KEY`, optional `TRANSCRIBE_API_KEY`, `APP_PASSWORD`,
  `SESSION_SECRET`) live only in `/etc/meal-planner/.env` on the Pi.
- LAN only by default, with optional Tailscale; never port-forwarded.
