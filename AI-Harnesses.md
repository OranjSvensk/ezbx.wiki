# AI Harnesses

In `ezbx`, a **harness** is an AI coding CLI or assistant tool that runs inside the sandboxed box. All seven supported harnesses are pinned in `ezbx.lock` and verified end to end on Windows 11 with Docker Desktop against both a fake engine and a real local reasoning model.

All seven harnesses are covered by the Ubuntu 24.04 and 26.04 `amd64` pilot and the Ubuntu 24.04 `arm64` pilot, using a fake model server. [Verification scope](Threat-Model-and-Testing#summary-of-live-verification--isolation-tests)

> See the [v1.0.2 lockfile](https://github.com/OranjSvensk/ezbx/blob/v1.0.2/ezbx.lock) for all bundled versions.

---

## Supported Harnesses (`v1.0.2`)

| ID | Name | Kind | Pinned Version | Required Tools | Autonomy Flag (Inside Box) |
|---|---|---|---|---|---|
| `pi` | Pi | Coding | `1.5.0` | `fd`, `ripgrep` | *(none needed)* |
| `opencode` | OpenCode | Coding | `2.3.2` | `ripgrep` | *(none needed)* |
| `omp` | oh-my-pi | Coding | `19.1.0` | `fd`, `ripgrep` | *(none needed)* |
| `codex` | Codex CLI | Coding | `0.171.0` | `ripgrep` | `--dangerously-bypass-approvals-and-sandbox` |
| `claude` | Claude Code | Coding | `2.1.330` | `ripgrep` | `--dangerously-skip-permissions` |
| `hermes` | Hermes Agent | Assistant | `1.0.8` | `python3`, `ripgrep` | `--yolo` |
| `openclaw` | OpenClaw | Assistant | `2026.11.6` | `ripgrep` | Configured in `~/.openclaw/openclaw.json` |

The `harnesses` list in `ezbx.toml` controls which tools go into the box image.

> **CPU architecture (`v1.0.2`):** All seven harnesses run on `amd64` and `arm64`. Each lockfile pins both platform builds side by side (Hermes's lock holds `aarch64` wheel hashes too), and the build installs the one for the Docker engine's CPU. Each manifest still lists its architectures, so `ezbx build` and the doctor's "harnesses run on this CPU" check refuse clearly if a future harness supports fewer.

### Adding or Removing Harnesses (`ezbx harness`)
Since `v0.4.0`, you can inspect and update a box's harnesses from the CLI:
```text
ezbx harness list [--box NAME]
ezbx harness add opencode [--box NAME]
ezbx harness remove claude [--box NAME]
```
Every box keeps at least one harness. After changing harnesses, rebuild and recreate the box: `ezbx build`, `ezbx down`, `ezbx up`.

---

## Update a box

Run `ezbx harness updates` to compare the installed CLI's pins with npm and the Hermes GitHub release feed. Use `ezbx harness updates hermes codex --json` to check specific harnesses. This report leaves boxes untouched and cannot tell you which image is running.

After [installing a new ezbx release](Getting-Started), substitute your box name for `NAME`. The first command prepares images using the reviewed pins for **all harnesses selected in that box**. It uses the same build as `ezbx build --box NAME`. You can keep working while it builds.

```sh
ezbx harness update --box NAME
# Finish active sessions before switching images.
ezbx down --box NAME
ezbx up --box NAME
```

A newer upstream version can appear in the report before ezbx includes it. See the [review workflow](https://github.com/OranjSvensk/ezbx/blob/v1.0.2/docs/harness-updates.md).

## Harness Details & Generated Configs

Every time `ezbx up` or `ezbx engine use` runs, `ezbx` queries your model server's `/v1/models` list (and applies any overrides from `[models."<id>"]` in `ezbx.toml`) and writes each installed harness's config files into `/home/agent` inside the box.

When `[engine].default_model` is set in `ezbx.toml`, all seven harnesses select the `default` alias. Concrete models remain available in pickers.

### Pi (`pi`)
- **Package:** `@earendil-works/pi-coding-agent@1.5.0` (Node 24).
- **Generated files:** `~/.pi/agent/models.json` and `~/.pi/agent/settings.json`.
- **Offline behavior:** `PI_OFFLINE=1` and `PI_SKIP_VERSION_CHECK=1` turn off startup update checks, online model catalog downloads, and telemetry. `fd` and `ripgrep` are built in so Pi doesn't try to download them from GitHub.
- **Launch:** `ezbx shell pi`

### OpenCode (`opencode`)
- **Package:** `@opencode/cli-linux-x64-baseline@2.3.2` (pinned prebuilt Linux x64 baseline binary so `npm ci --ignore-scripts` works safely without postinstall scripts).
- **Generated file:** `~/.config/opencode/opencode.json`.
- **Offline behavior:** `OPENCODE_DISABLE_MODELS_FETCH=1` stops OpenCode from fetching `models.opencode.ai` at startup; `NO_PROXY` includes loopback (`localhost`, `127.0.0.1`, `::1`) so OpenCode's internal background service talks locally inside the box.
- **Launch:** `ezbx shell opencode`

### oh-my-pi (`omp`)
- **Package:** `@oh-my-pi/pi-coding-agent@19.1.0` running on a pinned `@oven/bun-linux-x64-baseline@1.4.5` Bun runtime with prebuilt native bindings.
- **Generated files:** `~/.omp/agent/models.yml` and `~/.omp/agent/config.yml` (YAML).
- **Offline behavior:** Sets `PI_OFFLINE=1`, `PI_SKIP_VERSION_CHECK=1`, `OMP_OFFLINE=1`, and `models.offline: true`. (Non-interactive `omp -p` still attempts background catalog discovery calls, which the gateway safely blocks in `off` mode without interrupting the reply.)
- **Launch:** `ezbx shell omp`

### Codex CLI (`codex`)
- **Package:** `@openai/codex@0.171.0` (pins the static Linux x64 musl platform binary directly).
- **Generated file:** `~/.codex/config.toml` (TOML, using `wire_api = "responses"`).
- **API route:** Sends `POST /v1/responses` to the gateway, which translates requests, tool calls (`function_call` / `function_call_output`), and streaming responses to your engine if the engine only speaks `/v1/chat/completions` or `/v1/messages`.
- **Offline behavior:** Disables `check_for_update_on_startup`, `analytics`, and remote plugin/app feature checks.
- **Launch:** `ezbx shell codex -- --dangerously-bypass-approvals-and-sandbox` *(skips Codex's own Linux namespace sandbox, which needs privileges the container drops—the box itself is the sandbox).*

### Claude Code (`claude`)
- **Package:** `@anthropic-ai/claude-code-linux-x64@2.1.330` (pins the native Linux x64 platform package directly).
- **Generated files:** `~/.claude/settings.json` and `~/.claude.json`.
- **API route:** Sets `ANTHROPIC_BASE_URL` to the gateway root (`${gateway.url}`) and sends `POST /v1/messages` and `/v1/messages/count_tokens`. Against an OpenAI-compatible engine, the gateway translates both; against an Anthropic-compatible engine, they pass straight through.
- **Offline behavior:** Sets `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`, `DISABLE_AUTOUPDATER=1`, and `DISABLE_TELEMETRY=1`.
- **Launch:** `ezbx shell claude -- --dangerously-skip-permissions`

### Hermes Agent (`hermes`)
- The GitHub release tag is `v1.0.8`. Its wheel reports `hermes-agent 1.0.6`. Hermes uses private CPython 3.14.11 with 78 hash-locked wheels per architecture.
- **Generated file:** `~/.hermes/config.yaml` (YAML).
- **Offline behavior:** Sets `HERMES_DISABLE_LAZY_INSTALLS=1`, `HERMES_SKIP_NODE_BOOTSTRAP=1`, `security.tirith_enabled: false`, and `model.context_length: 131072` (avoiding OpenRouter metadata lookups).
- Run `ezbx shell hermes` for an interactive session.

#### Stream a reply

Use a running box with Hermes and a reachable local model. This example limits the chat to one turn and ignores project rules for the test.

```sh
ezbx exec --box NAME -- hermes chat --format stream-json --max-turns 1 --ignore-rules -q "Say hi"
```

Read one JSON object per line. The first record has type `system` and subtype `init`. Append the `text` chunks as they arrive. Check the final `result` for `exit_code` 0. The initial session ID can be empty.

For live output, leave off the outer `ezbx exec --json` flag. That flag collects stdout into a single [runtime contract](Runtime-Contract) response when the command finishes.

### OpenClaw (`openclaw`)
- **Package:** `openclaw@2026.11.6` (Node 24).
- **Generated file:** `~/.openclaw/openclaw.json` (with `agents.defaults.models` rendered as a keyed map `"ezbx/<id>": {}`).
- **Launch:** `ezbx shell openclaw`

---

## How Harness Manifests Work

Each harness lives in `harnesses/<id>/` with a `manifest.json`, an `install.sh`, and a lockfile (`package-lock.json` or `requirements.lock`). Adding a harness requires **no Dockerfile changes**—the box build stage runs each selected harness's `install.sh` as an unprivileged user and copies the result into `/usr/local/bin` owned by `root` so the agent can run it but never alter it.

Manifests use structured JSON templates with safe placeholders:
- `${gateway.baseUrl}` — OpenAI-compatible gateway URL inside the box (ends with `/v1`)
- `${gateway.url}` — Gateway root URL without `/v1`
- `${gateway.key}` — Placeholder key (not a real credential)
- `${models.default.id}` — Default model ID (becomes `default` when `[engine].default_model` is set)
- `$each: "models"` — Repeats a block (or keyed object via `"key"`) for every model your server reports, substituting `id`, `name`, `contextWindow`, `maxTokens`, `reasoning`, and `input` (plus a `default` entry inheriting the configured target's facts).

Any unknown placeholder or unexpanded `${...}` stops rendering with a clear error rather than writing a broken config file. You can test rendering locally without starting a box using:
```text
ezbx harness render pi --out ./preview-home
```
