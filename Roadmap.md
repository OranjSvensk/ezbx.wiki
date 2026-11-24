# Roadmap & Ideas

This page is a living place to track upcoming milestones and brainstormed ideas for `ezbx` after `v0.3.0`. Nothing here is locked in—items can move between versions as priorities evolve.

---

## Candidate Themes for `v0.4.0`

### 1. Cloud API Keys Through the Gateway *(Design Decision 8)*
Let harnesses inside the box talk to cloud providers (such as Anthropic, OpenAI, OpenRouter, and others) through dedicated reverse routes on the gateway—similar to the local model route—where the gateway injects the API key and forwards only to that provider's fixed host. The box itself never sees the real key.
- **Why now:** Builds directly on the `openai` and `anthropic` API kinds added in `v0.3.0`, making `ezbx` practical when a task needs a frontier cloud model alongside local models.
- *(Note: Covers API-key providers first; OAuth/account logins that refresh tokens on their own remain a separate future case.)*

### 2. Real Linux & macOS Support *(Design Decision 4)*
Linux and macOS binaries already compile, but live end-to-end verification so far covers **Windows 11 + Docker Desktop** only.
- **What needs solving on Linux:**
  - Allowing the gateway user (`uid 65532`) to read `0600` host-written files (`admin-token`, `engine-key`) and write `gateway.log` cleanly.
  - Reaching a loopback-only host model server without Docker Desktop's `host.docker.internal` alias.
- **Why now:** Opens `ezbx` up beyond Windows 11 + Docker Desktop (requires testing in a real Linux environment or VM).

### 3. Everyday UX & Gateway Polish
Smaller, high-impact improvements for daily work:
- **Harness & config commands:** Build `ezbx harness add | remove | list` (planned in `docs/design.md`) and `ezbx init --here` (keeping `ezbx.local.toml` next to a repo checkout).
- **Gateway model alias & usage logging:** Add a stable `default` model alias on the gateway so swapping models on your server doesn't require regenerating harness configs, plus accurate `tokens_in` / `tokens_out` counts in `gateway.log` (including streamed responses).
- **`pip` and `venv` in `catalog/`:** Add real `pip` / `venv` support so the `python-ml` starter profile can install Python packages inside the box out of the box.
- **Multi-box ergonomics:** `ezbx.toml` already uses `[box.<name>]` tables, so listing and switching between multiple named boxes can be made smoother.
- **Richer LM Studio model facts:** Read `capabilities.vision` and `loaded_instances` from LM Studio's API.
- **Small quality-of-life fixes:**
  - Keep `ezbx doctor`'s `example.com` proxy probe out of `ezbx net`'s blocked-hosts list.
  - Handle a root-owned empty workspace gracefully during `ezbx up`.
  - Polish read-only folder link/junction handling and large-folder walk behavior.

---

## Longer-Term & Brainstormed Ideas

Ideas noted across the design docs and planning notes that aren't tied to a specific release yet:
- **Host OS credential store:** Read engine/cloud keys from the OS credential manager instead of host environment variables.
- **Direct-download tools in `catalog/`:** Support verified direct-download binaries with SHA-256 checks for tools Debian lacks or ships too old.
- **Engine unload / "gaming mode":** `POST /admin/engine/unload` on the gateway for servers whose API supports unloading models to free VRAM.
- **Box hardening option:** Read-only root filesystem on the box container with `tmpfs` for scratch space.
- **Gateway request queuing & logging options:** Optional single-request-at-a-time queuing per engine, log rotation by size, and an opt-in switch to log prompts/replies when debugging.
- **Tray / GUI front end & other runtimes:** A lightweight desktop/tray UI and support for additional container runtimes.
- **Model self-test:** A tool-calling self-test to verify a local model actually handles harness tool calls reliably.

---

## `v1.0.0` Goals & Brainstorms

- **Zero external dependencies (custom TOML parser):** Write a small custom TOML parser in Go to replace `BurntSushi/toml` (already noted as a future option in Design Decision 10), bringing `ezbx` down to **zero third-party Go module dependencies**—just the Go standard library.
- **Signed release archives:** Sign release artifacts on top of `checksums.txt` SHA-256 verification.
