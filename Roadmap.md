# Roadmap & Ideas

This page tracks what has shipped and upcoming themes for `ezbx`. Nothing beyond the released versions is locked in—priorities and release scopes are decided per release.

---

## Recently Shipped (`v0.4.0`)

- **Runtime contract (phase 1):** `version --json`, `create`, `start`, `exec`, `status`, `stop`, and `destroy --json` for external tools driving `ezbx`.
- **Several boxes in one `ezbx.toml`:** `[box.<name>]` sections sharing `[engine]`, non-overlapping workspaces, and explicit `--box NAME` targeting.
- **`airgap` network mode:** Closes the model route as well as outbound internet (and cancels in-flight model requests).
- **Gateway token counts & `default` alias:** `tokens_in` / `tokens_out` in `gateway.log` (including translated streams via `stream_options.include_usage`) and `[engine].default_model` alias rewriting (with harnesses selecting `default` automatically on current `main`).
- **Harness & destroy improvements:** `ezbx harness list | add | remove`, box-scoped `ezbx destroy` (`--images` for all unused images), and `doctor: true` probe filtering in `ezbx net`.

---

## Pre-`1.0.0` Focus

Before `1.0.0`, the priority is strengthening the **`ezbx` runtime, platform support, and reliability** while maintaining the seven verified harnesses (`pi`, `opencode`, `omp`, `codex`, `claude`, `hermes`, `openclaw`). Adding more built-in harnesses and allowing user-registered custom harnesses are planned for revisit **after `1.0.0`**.

---

## Candidate Themes for `v0.5.0` & Near Term

### 1. Runtime Contract Phase 2 (`ezbx events --jsonl`)
Add `ezbx events --jsonl [--box NAME] [--since RFC3339]` (and `events-jsonl` in `ezbx version --json`) to stream compact JSON lines for lifecycle and gateway events (`box.*`, `exec.*`, `net.*`, `gateway.request`, `snapshot.created`) without logging prompts, command arguments, or secrets.

### 2. Real Linux & macOS Support *(Design Decision 4)*
Linux and macOS binaries already compile and publish with every release, but live end-to-end verification so far covers **Windows 11 + Docker Desktop** only.
- **What needs solving on Linux:**
  - Allowing the gateway user (`uid 65532`) to read `0600` host-written files (`admin-token`, `engine-key`) and write `gateway.log` cleanly.
  - Reaching a loopback-only host model server without Docker Desktop's `host.docker.internal` alias.
  - Adding a Linux Docker end-to-end CI job to prove isolation and connectivity automatically.

### 3. Cloud API Keys Through the Gateway *(Design Decision 8)*
Let harnesses inside the box talk to cloud providers (such as Anthropic, OpenAI, OpenRouter, and others) through dedicated reverse routes on the gateway—similar to the local model route—where the gateway injects the API key and forwards only to that provider's fixed host. The box itself never sees the real key.
- *(Covers API-key providers first; OAuth/account logins that refresh tokens on their own remain a separate future case.)*

### 4. Everyday UX, Distribution & Gateway Polish
- **`ezbx init --here` (`ezbx.local.toml`):** Keep a local config next to a repo checkout (gitignored by default).
- **`pip` and `venv` in `catalog/`:** Add real `pip` / `venv` support so `python-ml` can install Python packages inside the box out of the box.
- **Winget listing:** Finish moderator review on the initial `microsoft/winget-pkgs` submission and update the Winget manifest to `v0.4.0`+.
- **Richer LM Studio model facts:** Read `capabilities.vision` and `loaded_instances` from LM Studio's API.

---

## Longer-Term & Post-`1.0.0` Ideas

- **New & custom harnesses (post-`1.0.0`):** Revisit new built-in harnesses and user-registered custom harness manifests once the `1.0.0` runtime stabilizes.
- **Host OS credential store:** Read engine/cloud keys from the OS credential manager instead of host environment variables.
- **Direct-download tools in `catalog/`:** Support verified direct-download binaries with SHA-256 checks for tools Debian lacks or ships too old.
- **Engine unload / "gaming mode":** `POST /admin/engine/unload` on the gateway for servers whose API supports unloading models to free VRAM.
- **Box hardening option:** Read-only root filesystem on the box container with `tmpfs` for scratch space.
- **Gateway request queuing & logging options:** Optional single-request-at-a-time queuing per engine, log rotation by size, and an opt-in switch to log prompts/replies when debugging.
- **Tray / GUI front end & other runtimes:** A lightweight desktop/tray UI and support for additional container runtimes.
- **Model self-test:** A tool-calling self-test to verify a local model actually handles harness tool calls reliably.
- **Zero external dependencies (`v1.0.0` goal):** Replace `BurntSushi/toml` with a small custom TOML parser in Go (Design Decision 10) so `ezbx` depends only on the Go standard library.
- **Signed release archives (`v1.0.0` goal):** Sign release artifacts on top of `checksums.txt` SHA-256 verification.
