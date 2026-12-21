# Getting Started

This guide walks you through installing `ezbx`, setting up your first sandboxed box with `ezbx init`, running an AI harness inside it, undoing workspace changes, and keeping everything healthy.

> **Platform scope for `v1.0.2`:** Windows 11 with Docker Desktop is verified across all seven harnesses. The native Linux pilot covers text completions for all seven on Ubuntu 24.04 and 26.04 `amd64` and on Ubuntu 24.04 `arm64`, with a fake model server. Other Linux configurations and macOS builds are experimental.

---

## 1. Prerequisites

Before you start, you need three things on your computer:

1. **Docker Engine 28 or later**, through Docker Desktop on Windows or a local rootful daemon on pilot Linux. `ezbx` uses the isolated bridge option and leaves Docker installation and startup to you.
2. **A local model server** for model-enabled boxes, with at least one model and an OpenAI- or Anthropic-compatible API. A box configured for `airgap` can start without a model server.
3. **Go 1.27 or later** *(only needed if you install with `go install` or build from source)*.

---

### Native Linux pilot

- Use a local rootful Docker Engine with rootless mode and user namespace remapping disabled. Run `ezbx` as a regular account that can access Docker.
- Choose a workspace writable by container UID 1000. On the host, use a suitable directory permission or a targeted access control entry. `ezbx` leaves the host workspace owner and mode as they are.
- For model-enabled boxes, use a model-server address reachable from both the host and Docker bridge as `[engine].url`. Docker Desktop’s host aliases and a server bound only to loopback are specific to the Desktop setup.
- On an `arm64` Docker engine, all seven harnesses build: each lockfile pins its `amd64` and `arm64` installs side by side, and the build picks the one for the engine's CPU.
- A model server that needs a key works here too: the gateway runs as your account, so it can read a key file only you can read. Docker Desktop for Linux and SELinux-enforcing hosts are not verified yet.

See the [native Linux setup](https://github.com/OranjSvensk/ezbx/blob/v1.0.2/docs/getting-started.md#native-linux-pilot) and [isolation results](Threat-Model-and-Testing#summary-of-live-verification--isolation-tests).

---

## 2. Install ezbx

Install `v1.0.2` from the release archives or with the exact Go command below. Scoop tracks the package version in its bucket.

### Scoop (Windows)

Check the [bucket manifest](https://github.com/OranjSvensk/scoop-bucket/blob/main/bucket/ezbx.json) first. It still listed 1.0.1 when 1.0.2 shipped. Use the release archive or Go command below if you need exactly 1.0.2.

```text
scoop bucket add ezbx https://github.com/OranjSvensk/scoop-bucket
scoop install ezbx
```

### WinGet (Windows)
The `1.0.2` package (`OranjSvensk.ezbx`) has been submitted to the Windows Package Manager repository and will be available once it is reviewed there. [WinGet submission](https://github.com/microsoft/winget-pkgs/pull/501105)

Once it is listed:
```text
winget install OranjSvensk.ezbx
```

### GitHub Releases (Prebuilt Archive)
1. Download the release archive from [GitHub Releases](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.2).
2. Verify the SHA-256 **checksum** (a digital fingerprint that proves the download wasn't altered) against `checksums.txt`.
3. Unpack `ezbx.exe` (or `ezbx`) into a folder on your `PATH`.

### Go `install` or Source Build (Go 1.27+)
```text
go install github.com/OranjSvensk/ezbx/cmd/ezbx@v1.0.2
```
Or from a local clone:
```text
git clone https://github.com/OranjSvensk/ezbx.git
cd ezbx
go install ./cmd/ezbx
```

Already have a box? Upgrading the CLI leaves running containers alone. Follow [Update a box](AI-Harnesses#update-a-box) to prepare and switch images.

Verify `ezbx` is on your `PATH`:
```text
ezbx --version
ezbx --help
```

---

## 3. Set Up Your First Box (`ezbx init`)

Start Docker and, for a model-enabled box, your model server. Then run:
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
4. **Harnesses:** Choose one or more AI agent tools (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`). Only the harnesses you pick are built into your box image, keeping image size down.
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
- All seven harnesses select `default` when `default_model` is set. `GET /v1/models` includes the alias alongside the server’s concrete models.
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

## 6. Watch Box Activity

Run `ezbx events --jsonl --box NAME` to follow lifecycle, exec, network-mode, and snapshot events. Use `--gateway` to follow model request outcomes and denied proxy hosts when gateway logging is enabled. Use `--since` to replay retained records. [Runtime Contract](Runtime-Contract#runtime-events)

## Next Steps

- Check out [Starter Profiles](Starter-Profiles) to tailor your setup.
- Learn every setting in [Configuration (`ezbx.toml`)](Configuration).
- See [Runtime Contract (`--json`)](Runtime-Contract) if another program drives `ezbx`.
- Read [Threat Model & Isolation Testing](Threat-Model-and-Testing) to understand what the sandbox does—and doesn't—protect against.
