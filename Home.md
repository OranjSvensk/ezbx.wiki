# ezbx — Boxed-Up Local AI Agents

**ezbx** runs AI coding and assistant tools inside an isolated Docker **container** (a lightweight, sealed-off Linux environment), while your AI model server keeps running on your own computer with full access to your GPU.

> **Current release (`v1.0.2`):** Windows 11 with Docker Desktop is verified across all seven harnesses. The native Linux pilot covers all seven on Ubuntu 24.04 and 26.04 `amd64` and on Ubuntu 24.04 `arm64`, with a fake model server. The runtime contract is stable for every `1.x` release, model server keys are tested on native Linux, and `ezbx` has no third-party Go modules. [Release notes](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.2)

---

## New in v1.0.2

[Prepare a box update](AI-Harnesses#update-a-box) without interrupting a session, or [stream a Hermes reply](AI-Harnesses#stream-a-reply) through the local gateway. The [release archives](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.2) include Windows, Linux and macOS binaries for amd64 and arm64.

## Why ezbx?

Running AI agents directly on your computer gives them access to all your files, SSH keys, browser profiles, and local network. ezbx narrows what an agent can touch without forcing you to give up your local GPU or favorite tools:

- **The model stays on your PC.** Any local server that speaks an OpenAI- or Anthropic-compatible **API** (the web interface programs use to talk to each other) works—ezbx does not lock you into one server program.
- **The work stays in the box.** The agent runs as an unprivileged user inside a container and can only edit the one **workspace** folder you pick.
- **One stable gateway in between.** A small gateway container sits between the box and your PC. If you switch model servers or ports, you update one setting instead of reconfiguring every agent tool.
- **Internet off by default.** A switch controls whether the agent has no model or internet (`airgap`), only the local model (`off`), access only to approved websites (`allow`), or public internet (`on`)—with your local network and computer always blocked.
- **Automatic undo points.** By default, `ezbx shell` snapshots your workspace outside the container so you can inspect diffs (`ezbx review --diff`) and undo changes (`ezbx rewind`).
- **Root stays with you.** The agent can never become administrator inside its box or install OS packages on its own.

---

## Quick Start

```text
# 1. Install with Go 1.27+ or use the release archive above
go install github.com/OranjSvensk/ezbx/cmd/ezbx@v1.0.2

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
- **[Runtime Contract (`--json`)](Runtime-Contract)** — JSON lifecycle commands and separate lifecycle and gateway event streams for programs that drive ezbx.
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
- **[Roadmap & Ideas](Roadmap)** — What shipped through `v1.0.2`, what comes next, and longer-term ideas.
