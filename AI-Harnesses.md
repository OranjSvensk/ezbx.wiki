# AI Harnesses

In `ezbx`, a **harness** is an AI coding CLI or assistant tool that runs inside the sandboxed box. All seven supported harnesses are pinned in `ezbx.lock` and verified end to end on Windows 11 with Docker Desktop against both a fake engine and a real local reasoning model.

All seven harnesses are covered by the Ubuntu 24.04 and 26.04 `amd64` pilot using a fake model server. Pi and OpenClaw are also covered on Ubuntu 24.04 `arm64`. [Verification scope](Threat-Model-and-Testing#summary-of-live-verification--isolation-tests)

> **Pre-`1.0.0` focus:** Before `1.0.0`, development is focused on the `ezbx` runtime, platform support, and maintaining these seven established harnesses. New built-in harnesses and user-registered custom harnesses are planned for revisit after `1.0.0`.

---

## Supported Harnesses (`v0.8.0`)

| ID | Name | Kind | Pinned Version | Required Tools | Autonomy Flag (Inside Box) |
|---|---|---|---|---|---|
| `pi` | Pi | Coding | `1.5.0` | `fd`, `ripgrep` | *(none needed)* |
| `opencode` | OpenCode | Coding | `2.3.2` | `ripgrep` | *(none needed)* |
| `omp` | oh-my-pi | Coding | `19.1.0` | `fd`, `ripgrep` | *(none needed)* |
| `codex` | Codex CLI | Coding | `0.171.0` | `ripgrep` | `--dangerously-bypass-approvals-and-sandbox` |
| `claude` | Claude Code | Coding | `2.1.330` | `ripgrep` | `--dangerously-skip-permissions` |
| `hermes` | Hermes Agent | Assistant | `0.19.0` | `python3`, `ripgrep` | `--yolo` |
| `openclaw` | OpenClaw | Assistant | `2026.11.6` | `ripgrep` | Configured in `~/.openclaw/openclaw.json` |

> **Only what you pick is installed:** Your `harnesses` list in `ezbx.toml` controls what goes into your box image. A box with only Pi + `pack:coding` is ~726 MB; all seven harnesses with no extra packs is ~4.28 GB.

> **CPU architecture (`v0.8.0`):** Each harness manifest lists the architectures its pinned install runs on. Pi and OpenClaw run on `amd64` and `arm64`; the other five pin x86-64 programs or wheels and run on `amd64` only. On an `arm64` Docker engine, `ezbx build` refuses a box that lists one of them, and `ezbx doctor` reports it as the "harnesses run on this CPU" check.

### Adding or Removing Harnesses (`ezbx harness`)
Since `v0.4.0`, you can inspect and update a box's harnesses from the CLI:
```text
ezbx harness list [--box NAME]
ezbx harness add opencode [--box NAME]
ezbx harness remove claude [--box NAME]
```
Every box keeps at least one harness. After changing harnesses, rebuild and recreate the box: `ezbx build`, `ezbx down`, `ezbx up`.

---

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
- **Package:** `hermes-agent@0.19.0` (Python), installed from `requirements.lock` (61 wheels pinned by SHA-256 hash using `pip install --no-deps --require-hashes --only-binary :all:`).
- **Generated file:** `~/.hermes/config.yaml` (YAML).
- **Offline behavior:** Sets `HERMES_DISABLE_LAZY_INSTALLS=1`, `HERMES_SKIP_NODE_BOOTSTRAP=1`, `security.tirith_enabled: false`, and `model.context_length: 131072` (avoiding OpenRouter metadata lookups).
- **Launch:** `ezbx shell hermes -- --yolo`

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
