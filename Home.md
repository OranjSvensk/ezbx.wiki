# ezbx — Boxed-Up Local AI Agents

**ezbx** runs AI coding and assistant tools inside an isolated Docker **container** (a lightweight, sealed-off Linux environment), while your AI model server keeps running on your own computer with full access to your GPU.

> **Current status (`v0.4.0`):** Built and verified end to end on **Windows 11 with Docker Desktop** (Docker Engine 28 or later). All seven AI harnesses, read-only folders with secret masking, starter profiles, and OpenAI / LM Studio / Anthropic API kinds work. New in `v0.4.0`: multiple boxes in one `ezbx.toml`, the `airgap` network mode, the phase 1 JSON [Runtime Contract](Runtime-Contract) (`version --json`, `create`, `start`, `exec`, `status`, `stop`, `destroy --json`), gateway token counts, `default` model alias routing, and `ezbx harness add | remove | list` (with harnesses selecting `default` automatically on current `main`). Linux and macOS builds are published but untested.

---

## Why ezbx?

Running AI agents directly on your computer gives them access to all your files, SSH keys, browser profiles, and local network. ezbx narrows what an agent can touch without forcing you to give up your local GPU or favorite tools:

- **The model stays on your PC.** Any local server that speaks an OpenAI- or Anthropic-compatible **API** (the web interface programs use to talk to each other) works—ezbx does not lock you into one server program.
- **The work stays in the box.** The agent runs as an unprivileged user inside a container and can only edit the one **workspace** folder you pick.
- **One stable gateway in between.** A small gateway container sits between the box and your PC. If you switch model servers or ports, you update one setting instead of reconfiguring every agent tool.
- **Internet off by default.** A switch controls whether the agent has no model or internet (`airgap`), only the local model (`off`), access only to approved websites (`allow`), or public internet (`on`)—with your local network and computer always blocked.
- **Automatic undo points.** Before every session, ezbx snapshots your workspace outside the container so you can inspect diffs (`ezbx review --diff`) and undo changes (`ezbx rewind`).
- **Root stays with you.** The agent can never become administrator inside its box or install OS packages on its own.

---

## Quick Start

```text
# 1. Install on Windows with Scoop (see Getting Started for Winget, Releases, or Go)
scoop bucket add ezbx https://github.com/OranjSvensk/scoop-bucket
scoop install ezbx

# 2. Check the version, run guided setup, and open Pi in your sandbox
ezbx --version
ezbx init
ezbx shell pi
```

---

## How the Wiki Is Organized

### Start Here
- **[Getting Started](Getting-Started)** — Prerequisites, installation options, first-time setup with `ezbx init`, multi-box setups, and daily workflow.
- **[Starter Profiles](Starter-Profiles)** — Ready-made setups (`offline`, `open`, `python-ml`, `research`, `web-dev`) for common workflows.

### Using ezbx
- **[Configuration (`ezbx.toml`)](Configuration)** — File locations per OS, multi-box sections, `default_model`, strict validation, and example settings.
- **[CLI Command Reference](CLI-Reference)** — Every `ezbx` command and flag grouped by task.
- **[Runtime Contract (`--json`)](Runtime-Contract)** — Non-interactive JSON commands (`create`, `start`, `exec`, `status`, `stop`, `destroy --json`, `version --json`) for programs that drive `ezbx`.
- **[AI Harnesses](AI-Harnesses)** — Details on all 7 supported tools (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`), `ezbx harness`, pinned versions, and config templates.
- **[Model Servers & API Kinds](Model-Servers)** — How `openai`, `lmstudio`, and `anthropic` detection works, API keys, the `default` model alias, reasoning models, and switching servers.

### Security & Internals
- **[Architecture & The Gateway](Architecture-and-Gateway)** — Network isolation by topology, API translation (`/v1/responses` and `/v1/messages`), key injection, token logging, and the loopback admin API.
- **[Network Control (`ezbx net`)](Network-Control)** — Managing `airgap`, `off`, `allow`, and `on` modes, saved allowlists, and blocked-connection logs.
- **[Read-Only Folders & Secret Masking](Read-Only-Folders)** — Sharing reference folders safely at `/readonly/<name>` with automatic `.env` and key masking.
- **[Snapshots, Review & Rewind](Snapshots-and-Rewind)** — How ezbx's external snapshot store protects `/workspace` and undoes agent changes (including nested `.git` repos).
- **[Builds, Lockfiles & Tool Packs](Builds-and-Tool-Packs)** — Content-addressed images, `ezbx.lock`, `images.json`, pinned packages, and `pack:coding` / `pack:web` / `pack:media`.
- **[Threat Model & Isolation Testing](Threat-Model-and-Testing)** — What ezbx defends against, residual risks, and recorded test results.

### Maintenance & Planning
- **[Admin Shell, Reset & Troubleshooting](Admin-and-Troubleshooting)** — `ezbx admin shell`, `ezbx reset` backups, `ezbx destroy`, `ezbx doctor`, and common fixes.
- **[Roadmap & Ideas](Roadmap)** — What shipped in `v0.4.0`, pre-`1.0.0` focus, `v0.5.0` candidates, and longer-term ideas.
