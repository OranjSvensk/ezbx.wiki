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

The gateway is a minimal `scratch` container (~13–15 MB) running the single Go `ezbx` binary with no shell, a non-root user (`65532`), all capabilities dropped, and a **read-only root filesystem**.

It exposes three listeners:

| Listener | Address | Reachable From | Purpose |
|---|---|---|---|
| **Model route** | `:8000` | Box (`http://gateway:8000/v1`) | Forwards and translates model API requests to your host server. |
| **Egress proxy** | `:3128` | Box (`http://gateway:3128`) | HTTP/HTTPS forward proxy governed by `off` / `allow` / `on`. |
| **Admin API** | `127.0.0.1:PORT` | Host only, via `docker exec` | Status, readiness, live network mode, and engine switching. |

### Why the Admin API lives on the gateway's loopback
Because the box shares the `inside` network with the gateway, the box can reach any port the gateway opens on that network. Binding the admin API strictly to the gateway's own loopback interface (`127.0.0.1` inside the gateway container) means neither the box nor the host network can connect to it over TCP. The CLI calls it with `docker exec ezbx-<box>-gateway /ezbx gateway admin ...` using a 32+ character bearer token mounted read-only from `state/<box>/admin-token`.

---

## The Model Route & API Translation

The gateway exposes one stable endpoint to every harness inside the box:
- **Forwarding & security checks:** Accepts only `GET`, `HEAD`, and `POST` on `/v1/...` paths. Refuses `.` or `..` path segments (including URL-encoded `%2e%2e`), `//`, backslashes, control characters, and WebSocket/protocol upgrades. Request bodies are capped at 32 MiB (256 MiB shared memory budget across concurrent requests).
- **API translation:**
  - Against an **`openai`** or **`lmstudio`** server: `/v1/chat/completions` and `/v1/models` pass through; `POST /v1/responses` (Codex CLI) and `POST /v1/messages` + `/v1/messages/count_tokens` (Claude Code) are translated to `/v1/chat/completions` and back—including streaming **SSE** (Server-Sent Events), tool calls, and stop/finish reasons (`length` <-> `max_tokens` / `incomplete`).
  - Against an **`anthropic`** server: `/v1/messages` and `count_tokens` pass through (falling back to a local token estimate on 404); `/v1/chat/completions` and `/v1/responses` are translated to `/v1/messages` and back (defaulting `max_tokens` to 4096 if omitted).
- **Streaming & timeouts:** Streams are flushed chunk-by-chunk with no buffering. If the box disconnects, the gateway cancels the upstream engine request so your GPU stops generating immediately. Wait limit for first byte is 30 minutes; idle limit mid-stream is 10 minutes.
- **Response headers:** Every reply from the engine gets `X-Ezbx-Engine`, `X-Ezbx-Request-Id`, and (when named) `X-Ezbx-Model` (any `X-Ezbx-*` header sent by the upstream engine itself is stripped first).

---

## Gateway Request Log

When `[gateway].log` is `true` (the default), the gateway writes one JSON object per line to `state/<box>/logs/gateway.log`:
- **Recorded:** timestamp, request ID, route (`model`, `proxy`, `admin`), method/path or host:port, engine, model, HTTP status, latency (`ms` and `ttfb_ms`), whether a proxy request was `blocked` and why (`network_off`, `not_on_allowlist`, `local_address`, `port_not_allowed`), and early disconnects (`client_gone`, `engine_idle`, `network_tightened`).
- **Never recorded:** prompts, model replies, API keys, or the admin token.

---

## Planned Gateway Additions

Items noted in the design docs for later versions:
- Per-provider reverse routes for cloud API keys (design decision 8)
- Token counts (`tokens_in`, `tokens_out`) in `gateway.log`
- A `default` model alias so harness configs don't need rewriting when swapping models
- Engine unload support (`POST /admin/engine/unload` for "gaming mode")
