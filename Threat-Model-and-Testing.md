# Threat Model & Isolation Testing

This page summarizes the boundaries and residual risks of `ezbx v1.0.2`. The verification record covers Windows 11 with Docker Desktop and the native Ubuntu pilot; it does not imply that every host configuration has been tested.

> **Core assumption:** Assume the agent may misbehave—due to a bad model response, a prompt injection inside a web page or file it reads, or a compromised dependency—and strictly limit what it can touch.

---

## What Is Protected

| Asset | How It Is Protected |
|---|---|
| **Host files outside `/workspace`** | Not mounted. Read-only folders at `/readonly/<name>` cannot be modified. |
| **Multiple boxes' workspaces** | No two boxes in `ezbx.toml` may share or nest workspaces, so one box cannot edit or `rewind` another's files. |
| **Host secrets (`.ssh`, `.env`, keys, browser profiles)** | Never mounted into the box. In read-only folders, hidden by name using `/dev/null` and read-only `tmpfs` overlays. `ezbx exec --env` refuses proxy overrides and secret-looking variable names (`KEY`, `TOKEN`, `SECRET`, `PASSWORD`). |
| **Model server API key** | Stored in `state/<box>/engine-key` only while the box runs; mounted read-only into the **gateway only**. |
| **Gateway admin token** | Stored in `state/<box>/admin-token`; mounted read-only into the **gateway only**; admin API listens on the gateway's own loopback. |
| **Local network & host services** | Blocked by network topology (`inside` uses `--internal` + `gateway_mode_ipv4=isolated`) and blocked in the egress proxy in **every** mode (`airgap`, `off`, `allow`, `on`), including `169.254.169.254` and DNS rebinding. `airgap` closes the model route too. |
| **Undo history (snapshots)** | Stored in `state/<box>/snapshots/` on the host, never mounted into the box. |
| **System resources** | Enforced memory, optional CPU, and `pids = 512` limits on the box container. |

---

## Residual Risks (What Remains)

| Risk | Why It Remains | Good Habit |
|---|---|---|
| **Code in `/workspace` runs on your PC later** | The agent can write git hooks, `.vscode/tasks.json`, `package.json` scripts, or malicious code into `/workspace`, which run with your full host rights if you open or build them outside the box. | Run `ezbx review --diff` before opening or running agent changes on your host; inspect `.git/hooks` and config files; build and test inside the box. |
| **Data exfiltration when internet is enabled** | With `network = "allow"` or `"on"`, the agent can send anything it can read (`/workspace`, `/home/agent`, `/readonly/...`) to allowed hosts (including code hosts and package registries). HTTPS isn't decrypted. | Keep secrets out of mounted folders, use `network = "off"` (or `"airgap"`) whenever possible, and approve hosts narrowly. |
| **Read-only masking is by filename** | Secrets inside ordinary files (or added on the host mid-session) can be read unless caught by content warnings or before the next `ezbx shell` / `ezbx exec`. | Keep secrets out of shared folders and pay attention to content warnings. |
| **Container escape** | Containers share the Docker Desktop Linux VM kernel. | Keep Docker Desktop updated and run `ezbx doctor` after upgrades. |
| **Malicious pinned harness version** | Lockfiles stop silent changes, not a bad package that was already pinned. | Review `ezbx.lock` updates; the box contains the harness like a misled agent. |
| **Engine's `/v1` API** | The agent can call any `/v1/...` endpoint your server exposes or keep the GPU busy. | Use a model server whose `/v1` surface has nothing sensitive. |
| **Unsigned release archives** | Checksums verify integrity against `checksums.txt`, not publisher signature. | Use `go install` or build from a trusted checkout if you need source verification. |

### Out of Scope
- Malware or another user already running under your Windows account (anyone running as you can control Docker and read the state folder).
- Attacks against your inference engine through model weights/files you load.
- Multi-user/shared machines (`ezbx` is designed for a single-user workstation).
- Linux configurations outside the Ubuntu 24.04 and 26.04 `amd64` and Ubuntu 24.04 `arm64` pilot, including rootless and user-namespace-remapped Docker, Docker Desktop for Linux, SELinux-enforcing hosts, and macOS. The pilot uses local rootful Docker. The macOS pilot is pending.

---

## Summary of Live Verification & Isolation Tests

Full test logs live in [docs/isolation-test.md](https://github.com/OranjSvensk/ezbx/blob/main/docs/isolation-test.md). Key verified results on Windows 11 + Docker Desktop (Engine 29.9.3):

- **Network isolation (`isoprobe`):** Confirmed that plain `--internal` left Docker Desktop's VM RPC portmapper reachable on the bridge IP, and adding `gateway_mode_ipv4=isolated` eliminated it completely—leaving **only** gateway ports `:8000` and `:3128` reachable.
- **Egress proxy & admin API:** Confirmed `:8099` admin port unreachable directly or via proxy (`127.0.0.1`, `localhost`, `[::ffff:127.0.0.1]`, `0.0.0.0`); confirmed `airgap`, `off`, `allow`, `on`, DNS-rebinding (`localtest.me`, `nip.io`), port blocking (`22`, `8080`), and instant tunnel/model-request termination (`network_tightened`).
- **All 7 harnesses end-to-end:** An earlier test built all seven in one shared image (`4.28 GB` with no extra tool packs) with install scripts disabled and Hermes's 61 wheels hash-verified. All 7 (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`) successfully read `note.txt` in `/workspace` and wrote `answer-<harness>.txt` using a real local reasoning model on `network = "off"`—including `/v1/responses` (Codex) and `/v1/messages` (Claude Code) translation.
- **Multi-box, `airgap`, and `v0.4.0` runtime contract:** Tested two boxes (`vt` in `off`, `vt2` in `airgap`) side by side with `create`, `start`, `exec` (exit codes, `--cwd`, `--env` secret refusal, `--timeout` process termination), `status`, `doctor` (with `doctor: true` probes filtered out of `ezbx net`), and box-scoped `destroy --remove-config --json`.
- **LM Studio `v0.4.0` gateway check (`openai` & `anthropic` APIs):** Verified real `tokens_in`/`tokens_out` counts across plain and streamed `/v1/chat/completions`, `/v1/messages`, and `/v1/responses`, `"model": "default"` rewriting, and `/v1/messages/count_tokens` fallback when a server returns 200 with an error body.
- **`default` harness alias (shipped in `v0.5.0`):** Verified all 7 harnesses selecting `default` against the fake engine on `network = "off"`, routing through `/v1/responses` (Codex), `/v1/messages` (Claude Code), and `/v1/chat/completions` (the other five).
- **Read-only folders & masks:** Verified `/dev/null` file masks and `tmpfs` (`readonly`, `0555`) folder masks against both `agent` and capability-less root (`umount`, `remount`, overwrite, delete all refused), Windows junctions left unreachable, new secret files caught by `ezbx shell`, `ezbx exec`, and `ezbx doctor`, and content warnings firing without printing the secret value.
- **Snapshots, `reset`, `destroy`, and `key_env`:** Verified workspace rewind (including nested `.git` commits), home backup/restore verification, and `engine-key` absent from `docker inspect` and `gateway.log`.
- **Automated mutation checks:** Security checks across gateway, engine key, read-only masks, snapshots, `default` alias, and `ezbx doctor` are verified in Go tests.

### v0.6.1 Acceptance

The Windows Docker Desktop fixture passed for Pi and OpenCode. Both also passed on native Ubuntu 24.04 `amd64` with a keyed fake engine. The checks covered workspace permissions, read-only masks, model alias routing, isolation, and lifecycle and gateway event replay. OpenCode ran a harness completion, and Pi exercised engine-free airgap startup. [Ubuntu CI](https://github.com/OranjSvensk/ezbx/actions/runs/45907954292) · [Native Linux setup](Getting-Started#native-linux-pilot)

### v0.7.1 Acceptance

The release regression checked the Docker Desktop board endpoint through `host.docker.internal`; the stub accepted requests only with the expected loopback `Host` header. The Pi fixture passed with a fake model engine and stub board, including doctor checks, event replay, airgap refusal, and cleanup. Native Ubuntu pilot jobs cover all seven harnesses on Ubuntu 24.04 and 26.04 `amd64`; the Linux release archive also passed Pi acceptance before publication. See the [Go tests](https://github.com/OranjSvensk/ezbx/actions/workflows/go.yml), [Linux pilot](https://github.com/OranjSvensk/ezbx/actions/workflows/linux-pilot.yml), [privacy scan](https://github.com/OranjSvensk/ezbx/actions/workflows/privacy-scan.yml), and [v0.7.1 release](https://github.com/OranjSvensk/ezbx/releases/tag/v0.7.1).

### v0.8.0 Acceptance

All sixteen [Linux pilot jobs](https://github.com/OranjSvensk/ezbx/actions/runs/47729489164) passed: the fourteen `amd64` jobs, and Pi and OpenClaw on Ubuntu 24.04 `arm64` (Docker Engine 28.0.4). Both `arm64` harnesses returned the fake engine's reply through the gateway. The `arm64` Pi job also checked that `ezbx build` refuses a box with an `amd64`-only harness before building any image. Go tests cover log rotation (including a failed move on Windows) and the request queue (turn order, the 64-request waiting limit, clients that leave while waiting, and airgap ending waiting requests). The Linux release archive passed Pi acceptance before publication. [v0.8.0 release](https://github.com/OranjSvensk/ezbx/releases/tag/v0.8.0)

### v1.0.2 Acceptance

All 21 [Linux pilot jobs](https://github.com/OranjSvensk/ezbx/actions/runs/50726603981) passed using a fake model server. The [release workflow](https://github.com/OranjSvensk/ezbx/actions/runs/50727115292) also exercised the packaged Linux amd64 binary with Pi.

On Windows with Docker Desktop, all seven harness pilots passed. In a separate network-off box, Hermes streamed a real local model reply through the gateway. The nine text chunks matched the final result and the exit code was 0. [Streaming example](AI-Harnesses#stream-a-reply)

### v1.0.0 Acceptance

All 21 [Linux pilot jobs](https://github.com/OranjSvensk/ezbx/actions/runs/48213174172) passed on the release commit: all seven harnesses on Ubuntu 24.04 and 26.04 `amd64` and on Ubuntu 24.04 `arm64`, each returning the fake engine's reply through the gateway. Before tagging, the Windows Docker Desktop Pi fixture passed: 32 doctor checks with none failed, a completion through the gateway, lifecycle and gateway event replay, isolation, engine-free airgap startup, and doctor recovery of a stopped box. A keyed llama.cpp server was tested on native Docker Engine, including a key file ending in a line break and a refused key. The new TOML parser passes the official toml-test suite for TOML 1.1 and was fuzzed against the library it replaced. The Linux release archive passed Pi acceptance before publication. [v1.0.0 release](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.0)

To report a security issue, see [SECURITY.md](https://github.com/OranjSvensk/ezbx/blob/main/SECURITY.md).
