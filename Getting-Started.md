# Getting Started

This guide walks you through installing `ezbx`, setting up your first sandboxed box with `ezbx init`, running an AI harness inside it, undoing workspace changes, and keeping everything healthy.

> **Platform scope:** `ezbx v0.4.0` is built and verified on **Windows 11 with Docker Desktop** (Docker Engine 28 or later). Linux and macOS binaries are published with each release, and tested support for them is planned next.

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
go install github.com/OranjSvensk/ezbx/cmd/ezbx@v0.4.0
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
   - `airgap`: Nothing at all, not even the model route; useful for offline tests, builds, and linters.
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
- Want to run one command without opening a terminal (or from a script)? Use `ezbx exec`:
  ```text
  ezbx exec -- npm test
  ```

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
ezbx net off                      # Return to off mode (model route only)
ezbx net airgap                   # Close the model route too (ends in-flight model requests)
```

### Stop, rebuild, or check health
```text
ezbx status     # See whether a box is missing, stopped, running, or unhealthy
ezbx down       # Stop and remove containers & networks (keeps workspace, home volume, snapshots)
ezbx up         # Start containers again from ezbx.toml
ezbx doctor     # Run full security, isolation, and model connectivity checks
```

### Add or remove harnesses and tools
Change a box's harnesses with `ezbx harness` (or edit `harnesses` / `tools` in `ezbx.toml`), then rebuild and recreate the box:
```text
ezbx harness add opencode
ezbx build
ezbx down
ezbx up
```

---

## 5. Default Model & Several Boxes

### Choosing a default model (`default_model`)
Set `default_model` under `[engine]` in `ezbx.toml` to a model ID listed by your server. Any request sent to the gateway for `"model": "default"` is routed to that model.
- On current `main` (landed right after `v0.4.0`), `ezbx up` also configures all seven harnesses to select `default` automatically when `default_model` is set, and `GET /v1/models` advertises `default` alongside your server's models.
- If you change `default_model`, restart with `ezbx down` and `ezbx up` to update the harnesses.

### Running several boxes
One `ezbx.toml` can hold several `[box.<name>]` sections sharing one `[engine]` model server. Each box gets its own workspace, harnesses, network mode, containers, and snapshots (no two boxes may share or nest workspaces).
```text
ezbx init --box docs-box
ezbx build --box docs-box
ezbx up --box docs-box
ezbx shell pi --box docs-box
```
When `ezbx.toml` has more than one box, pass `--box NAME` to every command so `ezbx` never guesses. Automation tools can also use the non-interactive commands in [Runtime Contract (`--json`)](Runtime-Contract).

---

## Next Steps

- Check out [Starter Profiles](Starter-Profiles) to tailor your setup.
- Learn every setting in [Configuration (`ezbx.toml`)](Configuration).
- See [Runtime Contract (`--json`)](Runtime-Contract) if another program drives `ezbx`.
- Read [Threat Model & Isolation Testing](Threat-Model-and-Testing) to understand what the sandbox does—and doesn't—protect against.
