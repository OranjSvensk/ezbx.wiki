# Roadmap & Ideas

This page tracks what has shipped and upcoming themes for `ezbx`. Nothing beyond the released versions is locked in—priorities and release scopes are decided per release.

---

## Release Milestones

- [v1.0.2](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.2) added `ezbx harness update --box NAME` and [Hermes streaming](AI-Harnesses#stream-a-reply) with private Python 3.14.
- [v1.0.1](https://github.com/OranjSvensk/ezbx/releases/tag/v1.0.1) introduced `ezbx harness updates` and scheduled dependency review.

- **`v1.0.0`:** All seven harnesses on `arm64` (each lockfile pins both platform builds). A runtime contract stable for every `1.x` release, with the `error-codes-v2` codes for config and model server failures. Model server keys tested with a real keyed server on native Linux. `ezbx`'s own TOML 1.1, JSON and YAML handling, so it has no third-party Go modules. `EZBX_BUILD_CA` for image builds behind a proxy. Contribution guidelines, issue and PR templates, and a DCO sign-off check. A WinGet package submitted. (`v0.9.0` was folded into `1.0.0`.)
- **`v0.8.0`:** Gateway logs rotate at 10 MB, keeping one older file. An optional `[gateway] max_model_requests` limit makes extra model requests from a box wait their turn. Harness manifests list their CPU architectures, `ezbx build` and `ezbx doctor` refuse harnesses that can't run on an `arm64` engine, and the Ubuntu pilot covers Pi and OpenClaw on `arm64`.
- **`v0.7.1`:** Docker Desktop board endpoints may use `host.docker.internal`. The gateway sends a loopback HTTP `Host` header and retains the configured hostname for HTTPS verification.
- **`v0.7.0`:** An opt-in per-box route to a local MCP service, with board status, doctor checks, and gateway activity events for board calls.
- **`v0.6.2`:** Box recovery, reliable gateway event reads on Windows, and all seven harnesses in the Ubuntu pilot.
- **`v0.6.1`:** First-run recovery guidance, a separate gateway activity stream with bounded replay, and OpenCode coverage in the Ubuntu pilot.
- **`v0.6.0`:** Native Ubuntu `amd64` pilot with local rootful Docker Engine, Pi, and a keyed fake model server.
- **`v0.5.1`:** Engine-free startup for boxes configured for `airgap`, including when startup runs the doctor.
- **`v0.5.0`:** Lifecycle events with replay and a destroy receipt. All seven harnesses select the `default` alias when configured.

### `v0.4.0`

- **Runtime contract (phase 1):** `version --json`, `create`, `start`, `exec`, `status`, `stop`, and `destroy --json` for external tools driving `ezbx`.
- **Several boxes in one `ezbx.toml`:** `[box.<name>]` sections sharing `[engine]`, non-overlapping workspaces, and explicit `--box NAME` targeting.
- **`airgap` network mode:** Closes the model route as well as outbound internet (and cancels in-flight model requests).
- **Gateway token counts & `default` alias:** `tokens_in` / `tokens_out` in `gateway.log` (including translated streams via `stream_options.include_usage`) and `[engine].default_model` alias rewriting.
- **Harness & destroy improvements:** `ezbx harness list | add | remove`, box-scoped `ezbx destroy` (`--images` for all unused images), and `doctor: true` probe filtering in `ezbx net`.

---

## Upcoming work

Up to `1.0.0`, the priority was the **`ezbx` runtime, platform support, and reliability** while maintaining the seven established harnesses (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`). Through `1.x`, the runtime contract's promises hold, and the next themes are:

- **The macOS pilot:** run and verify `ezbx` on a Mac with Docker Desktop. It moved past `1.0.0` because GitHub's Apple Silicon runners can't run Docker, so it needs a real Mac. The `arm64` harness builds it needs are done.
- **More built-in harnesses, and registering your own.**
- **Cloud API keys through the gateway** (below).
- **A friendlier way in:** a simple graphical interface and tray beside the CLI.
- **More specific error codes:** for example, running as root on native Linux still reports `internal_error`.

The board route shipped in `v0.7.0`. In `v0.7.1`, Docker Desktop endpoints can use `host.docker.internal`; the gateway connects through that alias, sends a loopback HTTP `Host` header, and keeps the configured hostname for HTTPS verification. On the native Linux pilot, configure the Docker bridge address instead.

---

## Open Areas

### Platform Coverage

Windows 11 with Docker Desktop has end-to-end coverage for all seven harnesses. The native Ubuntu pilot verifies text completions for all seven on Ubuntu 24.04 and 26.04 `amd64` and on Ubuntu 24.04 `arm64`, with a fake model server. Broader Linux verification remains open: Docker Desktop for Linux and SELinux-enforcing hosts are not yet verified with model server keys. The macOS pilot remains pending. [Platform scope](Getting-Started#native-linux-pilot)

### Cloud API Keys Through the Gateway *(Design Decision 8)*

Let harnesses inside the box talk to cloud providers (such as Anthropic, OpenAI, OpenRouter, and others) through dedicated reverse routes on the gateway—similar to the local model route—where the gateway injects the API key and forwards only to that provider's fixed host. The box itself never sees the real key.

- *(Covers API-key providers first; OAuth/account logins that refresh tokens on their own remain a separate future case.)*

### Everyday UX, Distribution & Gateway Polish

- **`ezbx init --here` (`ezbx.local.toml`):** Keep a local config next to a repo checkout (gitignored by default).
- **`pip` and `venv` in `catalog/`:** Add real `pip` / `venv` support so `python-ml` can install Python packages inside the box out of the box.
- **WinGet listing:** The `1.0.2` package is submitted and waiting for review. Later: generate and validate the manifests in the release workflow for each tag. [WinGet submission](https://github.com/microsoft/winget-pkgs/pull/501105)
- **Richer LM Studio model facts:** Read `capabilities.vision` and `loaded_instances` from LM Studio's API.

---

## Longer-Term Ideas

- **New & custom harnesses:** New built-in harnesses and user-registered custom harness manifests, built on the stable `1.x` runtime.
- **Host OS credential store:** Read engine/cloud keys from the OS credential manager instead of host environment variables.
- **Direct-download tools in `catalog/`:** Support verified direct-download binaries with SHA-256 checks for tools Debian lacks or ships too old.
- **Box hardening option:** Read-only root filesystem on the box container with `tmpfs` for scratch space.
- **Gateway debug logging:** An opt-in switch to log prompts and replies when debugging. (Request queuing per box and log rotation by size shipped in `v0.8.0`.)
- **Tray / GUI front end & other runtimes:** A lightweight desktop/tray UI and support for additional container runtimes.
- **Model self-test:** A tool-calling self-test to verify a local model actually handles harness tool calls reliably.
- **Signed release archives:** Sign release artifacts on top of `checksums.txt` SHA-256 verification.
