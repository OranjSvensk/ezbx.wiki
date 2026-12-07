# Roadmap & Ideas

This page tracks what has shipped and upcoming themes for `ezbx`. Nothing beyond the released versions is locked in—priorities and release scopes are decided per release.

---

## Release Milestones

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

## Pre-`1.0.0` Focus

Before `1.0.0`, the priority is strengthening the **`ezbx` runtime, platform support, and reliability** while maintaining the seven established harnesses (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`). Adding more built-in harnesses and allowing user-registered custom harnesses are planned for revisit **after `1.0.0`**.

The board route shipped in `v0.7.0`. In `v0.7.1`, Docker Desktop endpoints can use `host.docker.internal`; the gateway connects through that alias, sends a loopback HTTP `Host` header, and keeps the configured hostname for HTTPS verification. On the native Linux pilot, configure the Docker bridge address instead.

**`v0.9.0`** is planned for per-architecture lockfiles, so more harnesses can run on `arm64`.

**`v1.0.0`** is the target for the macOS pilot.

---

## Open Areas

### Platform Coverage

Windows 11 with Docker Desktop has end-to-end coverage for all seven harnesses. The native Ubuntu pilot verifies text completions for all seven on Ubuntu 24.04 and 26.04 `amd64`, and for Pi and OpenClaw on Ubuntu 24.04 `arm64`, with a fake model server. Per-architecture lockfiles are planned for `v0.9.0`. Broader Linux verification remains open. The macOS pilot is planned for `v1.0.0`. [Platform scope](Getting-Started#native-linux-pilot)

### Cloud API Keys Through the Gateway *(Design Decision 8)*

Let harnesses inside the box talk to cloud providers (such as Anthropic, OpenAI, OpenRouter, and others) through dedicated reverse routes on the gateway—similar to the local model route—where the gateway injects the API key and forwards only to that provider's fixed host. The box itself never sees the real key.

- *(Covers API-key providers first; OAuth/account logins that refresh tokens on their own remain a separate future case.)*

### Everyday UX, Distribution & Gateway Polish

- **`ezbx init --here` (`ezbx.local.toml`):** Keep a local config next to a repo checkout (gitignored by default).
- **`pip` and `venv` in `catalog/`:** Add real `pip` / `venv` support so `python-ml` can install Python packages inside the box out of the box.
- **Winget listing:** The initial submission closed without merging. Revisit the package listing and version update at `1.0.0`. [Winget submission](https://github.com/microsoft/winget-pkgs/pull/486841)
- **Richer LM Studio model facts:** Read `capabilities.vision` and `loaded_instances` from LM Studio's API.

---

## Longer-Term & Post-`1.0.0` Ideas

- **New & custom harnesses (post-`1.0.0`):** Revisit new built-in harnesses and user-registered custom harness manifests once the `1.0.0` runtime stabilizes.
- **Host OS credential store:** Read engine/cloud keys from the OS credential manager instead of host environment variables.
- **Direct-download tools in `catalog/`:** Support verified direct-download binaries with SHA-256 checks for tools Debian lacks or ships too old.
- **Box hardening option:** Read-only root filesystem on the box container with `tmpfs` for scratch space.
- **Gateway debug logging:** An opt-in switch to log prompts and replies when debugging. (Request queuing per box and log rotation by size shipped in `v0.8.0`.)
- **Tray / GUI front end & other runtimes:** A lightweight desktop/tray UI and support for additional container runtimes.
- **Model self-test:** A tool-calling self-test to verify a local model actually handles harness tool calls reliably.
- **Zero external dependencies:** Replace `BurntSushi/toml` with a small custom TOML parser in Go (Design Decision 10) so `ezbx` depends only on the Go standard library.
- **Signed release archives:** Sign release artifacts on top of `checksums.txt` SHA-256 verification.
