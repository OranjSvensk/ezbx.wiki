# Getting Started

This guide walks you through installing `ezbx`, setting up your first sandboxed box with `ezbx init`, running an AI harness inside it, undoing workspace changes, and keeping everything healthy.

> **Platform scope:** `ezbx v0.3.1` is built and verified on **Windows 11 with Docker Desktop** (Docker Engine 28 or later). Linux and macOS support is planned next.

---

## 1. Prerequisites

Before you start, you need three things on your computer:

1. **Docker Desktop** (running Docker Engine **28 or later**). `ezbx` never installs or starts Docker for you. Engine 28+ is required for Docker's `gateway_mode_ipv4=isolated` network isolation option.
2. **A local model server** with at least one model loaded, speaking an OpenAI- or Anthropic-compatible API (for example LM Studio, Ollama, llama.cpp, or another compatible server). You can still run `ezbx init --later` if you want to start your model server afterward.
3. **Go 1.27 or later** *(only needed if you install with `go install` or build from source)*.

---

## 2. Install ezbx

Choose whichever install method fits your setup:

### Scoop (Windows)
```text
scoop bucket add ezbx https://github.com/OranjSvensk/scoop-bucket
scoop install ezbx
```

### Winget (Windows)
*(Available once the `microsoft/winget-pkgs` submission is merged.)*
```text
winget install OranjSvensk.ezbx
```

### GitHub Releases (Prebuilt Archive)
1. Download the release archive from [GitHub Releases](https://github.com/OranjSvensk/ezbx/releases).
2. Verify the SHA-256 **checksum** (a digital fingerprint that proves the download wasn't altered) against `checksums.txt`.
3. Unpack `ezbx.exe` (or `ezbx`) into a folder on your `PATH`.

### Go `install` or Source Build (Go 1.27+)
```text
go install github.com/OranjSvensk/ezbx/cmd/ezbx@v0.3.1
```
Or from a local clone:
```text
git clone https://github.com/OranjSvensk/ezbx.git
cd ezbx
go install ./cmd/ezbx
```

Verify `ezbx` is on your `PATH`:
```text
ezbx --version
ezbx --help
```

---

## 3. Set Up Your First Box (`ezbx init`)

Start Docker Desktop and your model server, then run:
```text
ezbx init
```

Want to preview what `ezbx init` will ask and create without touching anything on disk? Run:
```text
ezbx init --plan
```

Want to start from a ready-made setup like `web-dev` or `python-ml`? See [Starter Profiles](Starter-Profiles), or list them with `ezbx init --list-profiles`.

### What `ezbx init` walks through

1. **Model server:** Scans common local ports (`1234`, `8080`, `9931`, `11434`) on your loopback address (`127.0.0.1`, meaning "this computer only") and lists servers by the API they speak.
   - If your server uses another port, pass `--url http://127.0.0.1:PORT`.
   - If your server requires an API key, pass `--key-env ENV_VAR_NAME` (only the environment variable *name* is saved, never the key itself).
2. **Starter profile (new configs only):** Picks `offline` by default (`[1]`), or `open`, `python-ml`, `research`, or `web-dev`.
3. **Reasoning models:** Model servers don't reliably report whether a model "thinks" step-by-step before answering. `init` asks per model (`Is <model> a reasoning model?`) so it can leave enough output token budget (`max_tokens = 8192` by default) and prevent answers from being cut off mid-thought.
4. **Harnesses:** Choose one or more AI agent tools (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`). Only the harnesses you pick are built into your box image, keeping image size down (Pi + `pack:coding` is ~726 MB; all 7 harnesses with no extra packs is ~4.28 GB).
5. **Tools & tool packs:** Built into the image at build time because the agent has no root rights inside the box to install OS packages. Defaults to `pack:coding` (`curl`, `jq`, `less`, `make`, `python3`, `unzip`).
6. **Workspace & read-only folders:**
   - **Workspace:** The **only** host folder the agent can edit (mounted at `/workspace` inside the container). `ezbx` refuses drive roots, your home folder itself, system folders, and its own config/state folders.
   - **Read-only folders (optional):** Extra folders the agent can read at `/readonly/<name>` with secret files automatically masked. See [Read-Only Folders & Secret Masking](Read-Only-Folders).
7. **Network mode & memory limit:**
   - `off` (default): No internet; only the model route through the gateway works.
   - `allow`: Only approved domain names are reachable.
   - `on`: Public internet allowed; local/LAN/cloud-metadata addresses stay blocked.
   - **Memory limit:** Defaults to half of Docker's allocated memory (from `2g` to `8g`), plus a process limit (`pids = 512`).

At the end, `ezbx init` shows the complete **plan** (nothing is changed until you confirm `y`). When you confirm, it writes `ezbx.toml`, runs `ezbx build` for any missing images, runs `ezbx up`, and checks everything with `ezbx doctor`.

---

## 4. Daily Workflow

### Launch a harness or shell
Start any installed harness inside `/workspace` as the unprivileged `agent` user:

```text
ezbx shell pi
ezbx shell opencode
ezbx shell omp
ezbx shell codex -- --dangerously-bypass-approvals-and-sandbox
ezbx shell claude -- --dangerously-skip-permissions
ezbx shell hermes -- --yolo
ezbx shell openclaw
```

- Anything after `--` is passed straight to the harness (for example: `ezbx shell pi -- -p "explain main.go"`).
- Run `ezbx shell` with no harness name for a plain `bash` shell inside `/workspace`.

### Review and undo changes
Every `ezbx shell` automatically takes a workspace **snapshot** before opening. Snapshots are stored on your host outside the container so the agent cannot tamper with them.

```text
ezbx review                  # List changed, added, and deleted files since the last snapshot
ezbx review --diff           # Also show line-by-line text diffs
ezbx rewind                  # Restore the workspace (takes a safety snapshot first!)
```

You can also create manual undo points anytime:
```text
ezbx snapshot -m "before big refactor"
ezbx snapshot list
```

### Control network access on the fly
```text
ezbx net                          # Show current mode, allowed hosts, and blocked attempts
ezbx net allow registry.npmjs.org # Permanently save and allow a host
ezbx net allow                    # Temporarily switch to allow mode (resets on next ezbx up)
ezbx net on                       # Temporarily allow public internet (resets on next ezbx up)
ezbx net off                      # Return to off mode
```

### Stop, rebuild, or check health
```text
ezbx down       # Stop and remove containers & networks (keeps workspace, home volume, snapshots)
ezbx up         # Start containers again from ezbx.toml
ezbx doctor     # Run full security, isolation, and model connectivity checks
```

If you edit `harnesses` or `tools` in `ezbx.toml` later, rebuild and recreate the box:
```text
ezbx build
ezbx down
ezbx up
```

---

## Next Steps

- Check out [Starter Profiles](Starter-Profiles) to tailor your setup.
- Learn every setting in [Configuration (`ezbx.toml`)](Configuration).
- Read [Threat Model & Isolation Testing](Threat-Model-and-Testing) to understand what the sandbox does—and doesn't—protect against.
