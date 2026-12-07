# Configuration (`ezbx.toml`)

`ezbx` uses a single **TOML** (a simple, human-readable key-value config format) file named `ezbx.toml`.

> **Strict checking:** Unknown settings in `ezbx.toml` are refused with an error rather than quietly ignored, so a typo like `netwrok = "off"` is caught immediately.

---

## Where Files Live

`ezbx` separates your configuration from your runtime state and keeps both **outside** your workspace and repository so the agent can never read or modify them.

| What | Windows Default | macOS Default | Linux Default |
|---|---|---|---|
| **Config (`ezbx.toml`) & build log (`images.json`)** | `%LOCALAPPDATA%\ezbx\` | `~/Library/Application Support/ezbx/` | `$XDG_CONFIG_HOME/ezbx/` (usually `~/.config/ezbx/`) |
| **State (`state/<box>/` — snapshots, gateway logs, backups, approved hosts, admin token)** | `%LOCALAPPDATA%\ezbx\state\<box>\` | `~/Library/Application Support/ezbx/state/<box>/` | `$XDG_STATE_HOME/ezbx/<box>/` (usually `~/.local/state/ezbx/<box>/`) |

- **Custom config path:** Use `--config FILE` on any command, or set the `EZBX_CONFIG` environment variable.
- **Test override:** Setting `EZBX_HOME` moves both the config and state directories (useful for isolated testing).
- **Windows path tip:** Inside `ezbx.toml`, wrap Windows paths in **single quotes** (`'C:\Users\Example\ezbx'`) or use forward slashes (`C:/Users/Example/ezbx`). Backslashes inside double quotes act as escape characters in TOML.

*(Note: Why `%LOCALAPPDATA%` on Windows instead of `Roaming`? Tokens, gateway logs, and local folder paths belong to one specific machine and should not roam across computers.)*

---

## Full Example (`ezbx.toml.example`)

See the committed reference file: [ezbx.toml.example](https://github.com/OranjSvensk/ezbx/blob/main/ezbx.toml.example).

```toml
version = 1

# More boxes can follow as [box.other] sections with their own workspace;
# commands then need --box NAME. They share the [engine] below.
[box.main]                        # name: up to 32 lowercase letters, digits, and dashes
workspace = '~/ezbx/workspace'    # the ONLY host folder the agent can write to
# memory  = "8g"                  # default: half of Docker's memory, from 2g to 8g
# cpus    = 4                     # default: no limit
# pids    = 512                   # process limit, default 512 (minimum 64)
network   = "off"                 # airgap | off | allow | on
# allow   = ["registry.npmjs.org"] # extra hosts allowed in "allow" mode
harnesses = ["pi"]                # at least one verified harness
tools     = ["pack:coding"]       # packs (pack:coding, pack:web, pack:media) and/or single tools

# Optional workspace snapshot settings (defaults shown)
# [box.main.snapshots]
# skip     = ["node_modules", ".venv", "venv", "__pycache__", ".pytest_cache", ".mypy_cache", ".next", ".cache"]
# max_file = "100m"               # larger files are skipped
# keep     = 20                   # automatic snapshots kept; manual snapshots stay

# Optional read-only host folders at /readonly/<name> (one block per folder)
# [[box.main.readonly]]
# path   = "~/projects"
# name   = "projects"             # default: folder's own name, lowercased
# mask   = ["secrets.yml", "private/"]
# unmask = [".npmrc"]

# Local model server (any OpenAI- or Anthropic-compatible API)
[engine]
url     = "http://127.0.0.1:1234"
api     = "auto"                  # auto | openai | lmstudio | anthropic
# key_env = "ENGINE_API_KEY"      # NAME of env var holding key (never the key itself)
# host    = "localhost:PORT"      # optional Host header override
# default_model = "MODEL"         # what a request for the model "default" gets

# Optional model facts that servers don't report (use ID from "ezbx engine detect")
# [models."big-model"]
# reasoning  = true
# max_tokens = 8192
# context    = 32768
# name       = "Big model"

[gateway]
log = true                        # write JSON request log to state/<box>/logs/gateway.log (rotated at 10 MB)
# max_model_requests = 1          # model requests each box sends at once; the rest wait (0: no limit)
```

---

## Section-by-Section Reference

### Top level
- `version` *(required)*: Must be `1`.

### `[box.<name>]`
Since `v0.4.0`, one `ezbx.toml` can hold **several** `[box.<name>]` sections sharing `[engine]`. Each box has its own containers, networks, `/home/agent` volume, state folder, and image. Box names may use up to 32 lowercase letters, digits, and dashes (`[a-z0-9][a-z0-9-]{0,31}`). When multiple boxes exist, commands require `--box NAME` (never guessed).

| Key | Required | Default | Notes |
|---|---|---|---|
| `workspace` | Yes | — | The only host folder mounted read-write at `/workspace`. Refuses drive roots, home root, system folders, `ezbx` config/state folders, and overlaps with another box's workspace. |
| `memory` | No | Half of Docker VM memory (`2g`–`8g`) | Docker size format like `"4g"` or `"512m"`. |
| `cpus` | No | No limit (`0`) | Number of CPUs (e.g., `4` or `2.5`). |
| `pids` | No | `512` | Max processes inside the box (minimum `64`). |
| `network` | No | `"off"` | `"airgap"`, `"off"`, `"allow"`, or `"on"`. |
| `allow` | No | `[]` | Domain names (`registry.npmjs.org`) or subdomain wildcards (`*.example.com`). IP addresses and top-level wildcards (`*.com`) are refused. |
| `harnesses` | Yes | `["pi"]` (via `init`) | Non-empty list of harness IDs. Change via `ezbx harness add \| remove` or editing `ezbx.toml`, then `ezbx build`, `ezbx down`, `ezbx up`. |
| `tools` | No | `[]` (or `["pack:coding"]` via `init`) | Tool packs (`pack:coding`, `pack:web`, `pack:media`) and individual tool IDs (`ffmpeg`, `jq`, etc.). Changing this requires `ezbx build`, `ezbx down`, `ezbx up`. |

### `[box.<name>.snapshots]`
Optional settings for workspace snapshots. See [Snapshots, Review & Rewind](Snapshots-and-Rewind) for details.
- `skip`: List of file/folder **names** (not paths; wildcards `*` and `?` allowed) to exclude at any depth. Setting `skip = []` disables skipping.
- `max_file`: Maximum file size included in snapshots (default `"100m"`).
- `keep`: Number of automatic snapshots to keep (default `20`). Manual snapshots are kept until you delete them.

### `[[box.<name>.readonly]]`
Repeatable table for read-only folders mounted at `/readonly/<name>`. See [Read-Only Folders & Secret Masking](Read-Only-Folders).
- `path` *(required)*: Host folder path.
- `name`: Subfolder name under `/readonly/` (defaults to the folder's own name, lowercased). Must be unique across read-only entries.
- `mask`: Extra filename/path patterns to hide on top of the built-in secret masks.
- `unmask`: Built-in default mask patterns to reveal again (must match a default pattern verbatim).

### `[engine]`
Configures the model server shared by boxes in `ezbx.toml`. Boxes configured for `airgap` can start with an empty `[engine]` section or without a model server URL.
- `url`: Server address starting with `http://` or `https://` (e.g., `"http://127.0.0.1:1234"`).
- `api`: `"auto"` (default — picks the most specific API kind the server answers), `"openai"`, `"lmstudio"`, or `"anthropic"`.
- `key_env`: **Name** of an environment variable on your host holding the API key (for example `"ENGINE_API_KEY"`). Requires `url` to be set so the key is never sent anywhere else.
- `host`: Custom `Host` header to send to the engine (useful for servers with DNS-rebinding checks on non-standard setups).
- `default_model`: *(New in `v0.4.0`)* Model ID on the server that gateway requests for `"model": "default"` route to (up to 200 printable ASCII characters; cannot be `"default"` itself). Cleared if you switch to a new server URL.

> **Upgrading from ezbx 0.2 or earlier:** Configs using the old `engine.use` or `[engine.<id>]` tables are refused with a helpful message showing the new `[engine]` format.

### `[models."<model-id>"]`
Optional per-model metadata for facts that local servers don't report (use the model ID shown by `ezbx engine detect`):
- `reasoning`: `true` or `false`. Set `true` for reasoning models so thinking output isn't misconfigured.
- `max_tokens`: Maximum output tokens (default `8192`).
- `context`: Context window size in tokens (default `32768` when not reported by the server).
- `name`: Friendly display name for harness configs.

### `[gateway]`
- `log`: Defaults to `true`. Controls the host’s `logs/gateway.log` and the separate gateway activity journal. Recreate the box after changing this setting. With `false`, `ezbx events --jsonl --gateway` reports that gateway events are disabled. The lifecycle journal remains available. [Gateway activity](Runtime-Contract#gateway-activity)
- `max_model_requests` *(new in `v0.8.0`)*: Defaults to `0` (no limit); at most `64`. How many model requests the box's gateway sends to the model server at once; the rest wait their turn in arrival order. The limit is per box, so two boxes can still reach the same server at the same time. Recreate the box (`ezbx down`, then `ezbx up`) after changing it. [Request queue](Architecture-and-Gateway#gateway-request-queue)
