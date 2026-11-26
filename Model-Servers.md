# Model Servers & API Kinds

`ezbx` works with any model server running on your computer by the **API** (application programming interface) it speaks—not by recognizing a specific brand or program name.

> **Terminology note:** In CLI commands (`ezbx engine detect`, `ezbx engine use`) and `[engine]` in `ezbx.toml`, "engine" simply means your model server.

---

## Supported API Kinds

Each API kind is defined as a plain data file in `providers/<id>/adapter.json`:

| API Kind | `api =` | What the Server Must Answer | Extra Features |
|---|---|---|---|
| **OpenAI-compatible** | `openai` | `GET /v1/models` (with a `data` list) and `POST /v1/chat/completions` | Works with LM Studio, Ollama, llama.cpp, vLLM, and any other OpenAI-compatible server. |
| **LM Studio** | `lmstudio` | OpenAI routes plus `GET /api/v1/models` | Reads model `max_context_length` and skips `type == "embedding"` models automatically. |
| **Anthropic-compatible** | `anthropic` | `GET /v1/models` (with `data` and `has_more`) and `POST /v1/messages` | Passes `/v1/messages` & valid `count_tokens` through (falls back to local estimate if missing/invalid); translates `/v1/chat/completions` and `/v1/responses`. |

- **`api = "auto"` (default):** Picks the most specific API kind that the server answers. For example, LM Studio answers both `openai` and `lmstudio`, so `lmstudio` wins. Setting `api = "openai"` explicitly uses only the plain OpenAI routes, and `ezbx up` refuses a server that doesn't speak the named kind.
- **No model lifecycle control:** `ezbx` never starts, stops, or unloads your models—that stays with you and your server.

---

## Finding & Switching Servers

### `ezbx engine detect`
`ezbx init` and `ezbx engine detect` probe common local **loopback** (`127.0.0.1`, this computer only) ports—`1234`, `8080`, `9931`, and `11434`—plus any addresses you pass with `--url`:

```text
ezbx engine detect
ezbx engine detect --url http://127.0.0.1:5000
ezbx engine detect --json
```

1. Sends short, read-only `GET` probes with no personal data.
2. Ranks matches by specificity (number of probe checks passed).
3. If an address responds with HTTP `401` or `403`, `ezbx` notes that the server asks for an API key rather than hiding it.

Once `ezbx.toml` is written, **`ezbx up` and `ezbx doctor` contact only `[engine].url`**—never random ports.

### `ezbx engine use`
If you move your model server to another port or swap servers while the box is running:
```text
ezbx engine use --url http://127.0.0.1:8080
```
The running gateway swaps its upstream for new requests (in-flight requests finish on the old server), and `ezbx` refreshes the harness configs inside the box. This lasts until the next `ezbx up`, which returns to `ezbx.toml`. Switching to a new URL also drops any previous `key_env`, `host`, and `default_model`.

*(Note: `ezbx engine use` refuses keyed engines; for servers with `key_env`, update `ezbx.toml` and run `ezbx down` then `ezbx up`.)*

---

## The `default` Model Alias (`default_model`)

*(New in `v0.4.0`)* Under `[engine]` in `ezbx.toml`, you can set a `default_model`:
```toml
[engine]
url           = "http://127.0.0.1:1234"
default_model = "my-coding-model"
```
- Any request sent to the gateway asking for `"model": "default"` (across `/v1/chat/completions`, `/v1/responses`, and `/v1/messages`) is rewritten to the configured `default_model` before reaching your server.
- `gateway.log` and the `X-Ezbx-Model` response header always record the **real** model name.
- `GET /v1/models` advertises `default` alongside your server’s models. It inherits the configured target’s capabilities, and `ezbx up` configures all seven harnesses to select it.
- `default_model` must be up to 200 printable ASCII characters and cannot be `"default"` itself.

---

## API Keys (`key_env`)

If your local server requires an API key:

1. Store the key in a host environment variable (for example `ENGINE_API_KEY`).
2. Put **only the variable name** in `ezbx.toml`:
   ```toml
   [engine]
   url     = "http://127.0.0.1:1234"
   key_env = "ENGINE_API_KEY"
   ```
3. `ezbx up` checks that the variable is non-empty, writes the key to a private `engine-key` file in the state folder, mounts it read-only **into the gateway only** (`/run/ezbx/engine-key`), and removes the file on `ezbx down`.
4. The gateway injects `Authorization: Bearer <key>` (for `openai`/`lmstudio`) or `x-api-key: <key>` + `anthropic-version: 2023-06-01` (for `anthropic`).

- **Never stored in images, logs, or `docker inspect`:** The box only sees a placeholder key.
- **Scoped strictly to `[engine].url`:** `key_env` requires `url` to be set, never follows HTTP redirects, and is never sent to hint ports. Moving to a new URL in `init` or `engine use` clears any old `key_env` and `host`.

---

## Host Reachability

On native Linux, use an address reachable from the Docker bridge and host. The Docker Desktop host aliases are for Desktop. An `airgap` box starts without probing the configured model server, including when startup runs the doctor. [Native Linux setup](Getting-Started#native-linux-pilot)

## Common Server Gotchas

### Reasoning Models
Most local servers do not report whether a model emits thinking/reasoning tokens before answering. If a reasoning model runs with a small token limit, it may spend its entire budget thinking and return an empty answer.
- Answer `y` when `ezbx init` asks *"Is `<model>` a reasoning model?"*, or add a `[models."<id>"]` section to `ezbx.toml`:
  ```toml
  [models."my-reasoning-model"]
  reasoning  = true
  max_tokens = 8192
  ```
- Then run `ezbx down` and `ezbx up` (or `ezbx engine use`).

### File-Path Model Names (`llama-server` etc.)
Some servers name models by their full host file path (such as `C:\Users\Example\models\model.gguf`). Because model IDs are written into harness configs inside the box, `ezbx engine detect`, `ezbx init`, and `ezbx up` warn you if a model ID looks like a host file path. Give the model a short alias on your server (for example `--alias my-model` in `llama-server`).

### `Host` Header & DNS Rebinding Protection
Some servers reject requests whose HTTP `Host` header isn't `localhost` (to guard against DNS rebinding attacks). When the gateway connects to your host via Docker Desktop's `host.docker.internal` or `gateway.docker.internal` alias, it automatically rewrites the `Host` header to `localhost:PORT`. For custom setups, set `host = "..."` under `[engine]` in `ezbx.toml`.
