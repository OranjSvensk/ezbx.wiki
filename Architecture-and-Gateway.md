# Architecture & The Gateway

`ezbx` enforces isolation through **network layout**, not just environment variables. Even if an agent inside the box clears `HTTP_PROXY` or ignores proxy settings, it physically has no route to your computer, local network, or the internet except through the gateway.

---

## Network Topology

```text
  Host (your PC)                             Docker
 ┌─────────────────────────┐   ┌───────────────────────────────────────────────┐
 │ Model server            │   │  "inside" network (no internet route)         │
 │  OpenAI- or Anthropic-  │   │  ┌─────────────┐        ┌──────────────────┐  │
 │  compatible API         │◄──┼──┤   gateway   │◄───────┤ box (harnesses)  │  │
 │                         │   │  └──────┬──────┘        └──────────────────┘  │
 └─────────────────────────┘   │         │ "outside" network (internet)        │
                               └─────────┼─────────────────────────────────────┘
                                         ▼
                                     the internet (only through the gateway)
```

### Why `gateway_mode_ipv4=isolated` matters
A standard Docker `--internal` network still gives the virtual bridge an IP address owned by Docker Desktop's Linux VM, which lets a container reach services listening on that VM.

`ezbx` creates `ezbx-<box>-inside` with **both** `--internal` and `-o com.docker.network.bridge.gateway_mode_ipv4=isolated` (and IPv6 disabled), which requires **Docker Engine 28 or later**. That leaves the bridge with no IP address at all: from inside the box, only the gateway's model and proxy ports are reachable.

---

## Inside the Box Container (`ezbx-<box>-box`)

- **User:** Unprivileged `agent` user (UID 1000). No `sudo`, no setuid binaries, `no-new-privileges` enabled, and **all** Linux capabilities dropped.
- **Mounts:** Only your workspace (`/workspace`), the agent's own Docker home volume (`/home/agent`), and any optional read-only folders (`/readonly/<name>` with secrets masked). **Never** the Docker socket, and never ezbx's config/state folders.
- **Limits:** Memory (default half of Docker's memory, 2 GB–8 GB), optional CPU limit, and `pids = 512`.

---

## Inside the Gateway Container (`ezbx-<box>-gateway`)

The gateway is a minimal `scratch` container (~13–15 MB) running the single Go `ezbx` binary with no shell, a non-root user, all capabilities dropped, and a **read-only root filesystem**. Docker Desktop uses UID 65532. The native Linux pilot matches the invoking account’s UID and GID so the gateway can read its private host files.

It exposes three listeners:

| Listener | Address | Reachable From | Purpose |
|---|---|---|---|
| **Model route** | `:8000` | Box (`http://gateway:8000/v1`) | Forwards and translates model API requests to your host server (unless `network = "airgap"`). |
| **Egress proxy** | `:3128` | Box (`http://gateway:3128`) | HTTP/HTTPS forward proxy governed by `airgap` / `off` / `allow` / `on`. |
| **Admin API** | `127.0.0.1:PORT` | Host only, via `docker exec` | Status, readiness, live network mode, and engine switching. |

### Why the Admin API lives on the gateway's loopback
Because the box shares the `inside` network with the gateway, the box can reach any port the gateway opens on that network. Binding the admin API strictly to the gateway's own loopback interface (`127.0.0.1` inside the gateway container) means neither the box nor the host network can connect to it over TCP. The CLI calls it with `docker exec ezbx-<box>-gateway /ezbx gateway admin ...` using a 32+ character bearer token mounted read-only from `state/<box>/admin-token`.

---

## The Model Route & API Translation

The gateway exposes one stable endpoint to every harness inside the box:
- **Forwarding & security checks:** Accepts only `GET`, `HEAD`, and `POST` on `/v1/...` paths. Refuses `.` or `..` path segments (including URL-encoded `%2e%2e`), `//`, backslashes, control characters, and WebSocket/protocol upgrades. Request bodies are capped at 32 MiB (256 MiB shared memory budget across concurrent requests). In `airgap` mode, all `/v1/...` model requests are refused with `403` (`network_airgap`), and switching to `airgap` cancels in-flight model requests.
- **API translation:**
  - Against an **`openai`** or **`lmstudio`** server: `/v1/chat/completions` and `/v1/models` pass through; `POST /v1/responses` (Codex CLI) and `POST /v1/messages` + `/v1/messages/count_tokens` (Claude Code) are translated to `/v1/chat/completions` and back—including streaming **SSE** (Server-Sent Events), tool calls, real usage counts (`stream_options.include_usage`, retrying once without it on `400`), and stop/finish reasons (`length` <-> `max_tokens` / `incomplete`).
  - Against an **`anthropic`** server: `/v1/messages` passes through; `/v1/messages/count_tokens` passes through only when the server returns HTTP 200 with a valid non-negative integer `input_tokens` (falling back to a local estimate otherwise, handling servers that return 200 with an error body); `/v1/chat/completions` and `/v1/responses` are translated to `/v1/messages` and back (defaulting `max_tokens` to 4096 if omitted).
- **The `default` model alias (`v0.4.0`):** When `[engine].default_model` is set, requests for `"model": "default"` are rewritten to that configured model ID on every route, while `gateway.log` and `X-Ezbx-Model` record the real model. `GET /v1/models` also injects a `default` entry on the page containing the configured target model.
- **Streaming & timeouts:** Streams are flushed chunk-by-chunk with no buffering. If the box disconnects, the gateway cancels the upstream engine request so your GPU stops generating immediately. Wait limit for first byte is 30 minutes; idle limit mid-stream is 10 minutes.
- **Response headers:** Every reply from the engine gets `X-Ezbx-Engine`, `X-Ezbx-Request-Id`, and (when named) `X-Ezbx-Model` (any `X-Ezbx-*` header sent by the upstream engine itself is stripped first).

---

## Gateway Request Log

When `[gateway].log` is `true` (the default), the gateway writes one JSON object per line to `state/<box>/logs/gateway.log`:
- **Recorded:** timestamp, request ID, route (`model`, `proxy`, `admin`), method/path or host:port, engine, model, HTTP status, latency (`ms` and `ttfb_ms`), `tokens_in` / `tokens_out` *(new in `v0.4.0`: read from JSON bodies up to 4 MiB or SSE `data:` lines up to 1 MiB, in OpenAI or Anthropic format)*, whether a proxy/airgap request was `blocked` and why (`network_airgap`, `network_off`, `not_on_allowlist`, `local_address`, `port_not_allowed`), `doctor: true` for `ezbx doctor` probes, `queue_ms` when a request waited for a turn *(`v0.8.0`)*, and early ends (`client_gone`, `engine_idle`, `network_tightened`).
- **Never recorded:** prompts, model replies, API keys, or the admin token.
- **Rotation (`v0.8.0`):** When the next line would take the log past 10 MB, it is moved to `gateway.log.1`, replacing any older one, so a box's log stays near 20 MB at most. Lines are never split. If the move fails (on Windows another program may hold the file briefly), the gateway keeps writing and tries again after another 1 MB. `ezbx net` reads both files.

---

## Gateway Request Queue

With `[gateway] max_model_requests = N` *(new in `v0.8.0`)*, the gateway sends at most `N` model requests to the server at once. Every `POST` on the model route counts except `/v1/messages/count_tokens`; the model list never waits. Requests wait after their body is read and get turns in arrival order. Up to 64 can wait; past that the gateway answers `503` `gateway_busy` with `Retry-After: 1`. A client that leaves while waiting never reaches the engine, and switching to `airgap` ends waiting requests too. The limit is per box, since each box has its own gateway.

---

## Gateway Activity Events

`ezbx events --jsonl --gateway` follows model request outcomes and blocked proxy hosts when host logging is enabled. Its 256-record replay is independent of the lifecycle journal. The event data omits model IDs, arbitrary paths, query strings, and request content. [Gateway activity](Runtime-Contract#gateway-activity)

## Planned Gateway Additions

Items noted in the design docs for later versions:
- Per-provider reverse routes for cloud API keys (Design Decision 8)
- An opt-in debugging switch for request payloads
