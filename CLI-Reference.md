# CLI Command Reference

Every `ezbx` command runs on your host computer (except `gateway serve`, `gateway admin`, and `gateway health`, which also run inside the gateway container).

Most box commands accept `--config FILE` (defaults to `EZBX_CONFIG`, then your OS config folder's `ezbx.toml`) and `--box NAME` (defaults to the single box in `ezbx.toml`, else `main`; **required** when `ezbx.toml` has several boxes).

---

## Setup & Building

### `ezbx init`
Guided setup that detects your model server, asks about reasoning models, harnesses, tools, folders, network mode, and memory, shows the full plan, and then writes `ezbx.toml`, builds images, starts the box, and runs `ezbx doctor`.

```text
ezbx init [flags]
```

| Flag | Purpose |
|---|---|
| `--plan` | Show what `init` would do without prompting or changing anything |
| `--yes` | Accept defaults without prompting |
| `--no-start` | Write `ezbx.toml`, but don't build images or start the box |
| `--box NAME` | Box name to create or update (default `main`, or the existing single box) |
| `--config FILE` | Config file to read (if present) and write |
| `--profile NAME` | Starter profile (`offline`, `open`, `python-ml`, `research`, `web-dev`) |
| `--list-profiles` | Print available starter profiles and exit |
| `--url ADDRESS` | Model server URL (e.g. `http://127.0.0.1:1234`) |
| `--api KIND` | API kind: `auto`, `openai`, `lmstudio`, or `anthropic` |
| `--key-env NAME` | Name of host environment variable holding the engine API key |
| `--later` | Write config without a running model server |
| `--reasoning` | Mark detected models as reasoning models |
| `--harness LIST` | Comma-separated harnesses (`pi,opencode,omp,codex,claude,hermes,openclaw`) |
| `--tools LIST` | Comma-separated packs/tools (`pack:coding,ffmpeg`) or `none` |
| `--workspace PATH` | Host folder to mount read-write at `/workspace` |
| `--readonly PATH` | Read-only folder to mount at `/readonly/<name>` (repeatable; `--readonly none` clears) |
| `--network MODE` | `airgap`, `off`, `allow`, or `on` |
| `--memory SIZE` | Memory limit (e.g. `8g`) |

### `ezbx build`
Builds the gateway and box Docker images from the files embedded inside the `ezbx` binary, tagged by a SHA-256 hash of their inputs.

```text
ezbx build [--box NAME] [--config FILE] [--prune [--yes]]
```
- Without `--box`, builds images for all boxes in `ezbx.toml`; with `--box`, builds only that box's image (plus the gateway).
- `--prune`: Remove older `ezbx` images after asking (always keeps every box's current images and the ones they replaced).
- `--yes`: Skip confirmation prompt when pruning.

---

## Daily Use

### `ezbx up` / `ezbx down`
Start or remove a box's containers (`ezbx-<box>-gateway`, `ezbx-<box>-box`) and networks (`ezbx-<box>-inside`, `ezbx-<box>-outside`).

```text
ezbx up [--box NAME] [--config FILE] [--no-doctor]
ezbx down [--box NAME] [--config FILE]
```
- `up` refreshes harness configs from the model server's current model list, mounts any read-only folders with secret masks, and runs `ezbx doctor` (unless `--no-doctor` is passed).
- `down` removes containers, networks, and temporary host files (`engine-key`, `masks.json`), while keeping `/workspace`, the agent home volume, snapshots, approved hosts, and images.

### `ezbx shell`
Opens an interactive terminal or launches a harness inside `/workspace` as the unprivileged `agent` user. Takes an automatic workspace snapshot first.

```text
ezbx shell [HARNESS] [--box NAME] [--config FILE] [--no-snapshot] [-- HARNESS_ARGS...]
```
- Omit `HARNESS` for an interactive `bash` shell.
- Pass `--no-snapshot` to skip the pre-session snapshot (for example, if the snapshot store is locked).
- Put harness-specific flags after `--` (e.g. `ezbx shell claude -- --dangerously-skip-permissions`).

### `ezbx exec`
*(New in `v0.4.0`)* Runs a single command inside a running box as the unprivileged `agent` user, without a terminal. Useful for scripts and orchestration tools.

```text
ezbx exec [--box NAME] [--config FILE] [--cwd DIR] [--timeout 10m] [--env NAME=VALUE]... [--snapshot] [--json] -- COMMAND [ARGS...]
```
- `--cwd DIR`: Working directory inside the box (defaults to `/workspace`).
- `--timeout DURATION`: Stops the command inside the box (`timeout` with a 5-second kill grace).
- `--env NAME=VALUE`: Passes plain environment variables (refuses proxy variables, `HOME`, `PATH`, `USER`, and secret-looking names containing `KEY`, `TOKEN`, `SECRET`, or `PASSWORD`).
- `--snapshot`: Takes a workspace snapshot first (off by default in `exec`).
- Runs the same pre-session read-only secret-file check as `ezbx shell`. See [Runtime Contract (`--json`)](Runtime-Contract) for `--json` output details.

### `ezbx harness`
List harnesses, change box membership, check upstream versions or prepare a box update.

```text
ezbx harness updates [ID...] [--json]
ezbx harness update --box NAME [--config FILE]
ezbx harness list [--box NAME] [--config FILE] [--json]
ezbx harness add ID... [--box NAME] [--config FILE]
ezbx harness remove ID... [--box NAME] [--config FILE]
```
- Refuses to remove the last harness from a box.
- `updates` compares bundled versions with upstream releases without installing anything.
- `update` prepares images with the installed CLI's pins for all selected harnesses in one box. Finish active sessions, then run `ezbx down --box NAME` and `ezbx up --box NAME` to switch. [Update a box](AI-Harnesses#update-a-box)

---

## Runtime Contract & Automation

Non-interactive commands expose JSON results, machine-readable errors, and event streams. [Runtime Contract](Runtime-Contract)

```text
ezbx version [--json]
ezbx status [--box NAME] [--config FILE] [--json]
ezbx create --box NAME --workspace FOLDER [--network MODE] [--allow HOST]... [--readonly FOLDER]... [--harness LIST] [--tools LIST] [--profile NAME] [--memory 8g] [--url ADDRESS] [--api KIND] [--key-env NAME] [--config FILE] [--json]
ezbx start [--box NAME] [--config FILE] [--doctor] [--json]
ezbx stop [--box NAME] [--config FILE] [--json]
ezbx events --jsonl [--gateway] [--box NAME] [--config FILE] [--since RFC3339]
```
- `ezbx create`: Adds a `[box.NAME]` section to `ezbx.toml` without prompting (keeps `.previous` backup) and creates the workspace folder; builds and starts nothing.
- `ezbx start` / `ezbx stop`: Same lifecycle as `ezbx up --no-doctor` and `ezbx down`, with `--json` status output. A configured `airgap` box can start without an engine, including with `--doctor`.
- `ezbx status`: Read-only check reporting `missing`, `stopped`, `running`, or `unhealthy`, plus network mode and image status.
- `ezbx events`: Follows lifecycle records. Add `--gateway` for the separate gateway stream and `--since` to replay retained records.

---

## Snapshots & Undo

### `ezbx snapshot`
```text
ezbx snapshot [-m NOTE] [--box NAME] [--config FILE]
ezbx snapshot list [--box NAME] [--config FILE]
ezbx snapshot remove ID [--yes] [--box NAME] [--config FILE]
```
- Manual snapshots are kept until explicitly removed.

### `ezbx review`
Shows changed, added, and deleted files in `/workspace` compared to a snapshot (the newest snapshot by default).
```text
ezbx review [ID] [--diff] [--box NAME] [--config FILE]
```

### `ezbx rewind`
Restores `/workspace` to a snapshot (the newest by default) after taking a `rewind` safety snapshot of the current state. Refuses while a shell session or process is running in the box.
```text
ezbx rewind [ID] [--yes] [--box NAME] [--config FILE]
```

---

## Network & Model Servers

### `ezbx net`
Inspect or change outbound internet and model-route rules for a running box.
```text
ezbx net [--box NAME] [--config FILE]                      # Show mode, allowlist, and blocked log entries
ezbx net airgap|off|allow|on [--box NAME] [--config FILE]  # Switch mode until next ezbx up
ezbx net allow HOST... [--box NAME] [--config FILE]        # Approve and persist host(s)
ezbx net remove HOST... [--box NAME] [--config FILE]       # Remove persisted host(s)
```

### `ezbx engine detect`
Scans common local ports (`1234`, `8080`, `9931`, `11434`) plus any `--url` addresses and prints each server's API kind and models.
```text
ezbx engine detect [--json] [--timeout 500ms] [--url ADDRESS]...
```

### `ezbx engine use`
Points a running gateway at the server in `ezbx.toml` (or `--url` / `--api`) and re-renders harness configs inside the running box. Lasts until the next `ezbx up`.
```text
ezbx engine use [--url ADDRESS] [--api auto|openai|lmstudio|anthropic] [--box NAME] [--config FILE]
```
*(Refuses engines that require `key_env`; for those, edit `ezbx.toml` and run `ezbx down` + `ezbx up`.)*

---

## Admin, Diagnostics & Lifecycle

### `ezbx admin shell`
Starts a short-lived root container for the **human** (never the agent), sharing `/workspace` and `/home/agent`, with no Docker socket and no network unless `--net` is passed.
```text
ezbx admin shell [--net] [--box NAME] [--config FILE] [-- COMMAND...]
```

### `ezbx reset`
Backs up `ezbx.toml`, `approved-hosts`, and the agent home volume (`home.tar`), then replaces the containers and home volume with a fresh one. Keeps `/workspace`, snapshots, approved hosts, config, and images.
```text
ezbx reset [--rebuild] [--restore ID] [--yes] [--no-doctor] [--box NAME] [--config FILE]
ezbx reset --list [--box NAME] [--config FILE]
```

### `ezbx destroy`
Removes all `ezbx` resources for a box: containers, networks, home volume, state folder (including snapshots and backups), and images that only this box uses. **Never touches `/workspace`.** Prompts you to type the box name unless `--yes` is passed.
```text
ezbx destroy [--box NAME] [--config FILE] [--remove-config] [--images] [--yes] [--json]
```
- `--remove-config`: Removes only that box's section from `ezbx.toml` (or deletes the file if it was the only box).
- `--images`: Also removes every unused `ezbx` image and `images.json`.

### `ezbx doctor`
Checks Docker version, model server availability, network isolation, gateway & box security flags, read-only masks, workspace permissions, and runs an end-to-end test inside a throwaway isolated container.
```text
ezbx doctor [--config FILE] [--box NAME] [--json]
```

---

## Lower-Level Commands

### `ezbx harness render`
Renders a harness's config files from its manifest and the detected model server into a target folder (useful for testing or inspecting generated configs).
```text
ezbx harness render ID --out FOLDER [--url ADDRESS] [--gateway-url URL] [--default MODEL] [--context N] [--max-tokens N] [--reasoning]
```

### `ezbx gateway`
Used inside the gateway container (or manually on the host for testing):
- `ezbx gateway serve`: Starts the model route, egress proxy, and loopback admin API (`--default-model` turns on the `default` alias).
- `ezbx gateway admin`: Calls the loopback admin API (`status`, `ready`, `engine UPSTREAM [KIND] [DEFAULT_MODEL]`, `network airgap|off|allow|on [HOST]...`, `allow HOST`).
- `ezbx gateway health`: Exits `0` if `/healthz` responds (Docker healthcheck).
