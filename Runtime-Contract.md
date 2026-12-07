# Runtime Contract (`--json`)

> **Current contract version: 1.** Lifecycle and exec commands use `--json`. `events --jsonl` follows lifecycle activity, and `events --jsonl --gateway` follows model request outcomes and blocked proxy hosts.

The **runtime contract** is the stable CLI and JSON interface for desktop apps, scripts, and orchestration tools that drive `ezbx` as a subprocess. `ezbx` handles container isolation, gateway routing, network enforcement, and snapshots; the caller manages Git worktrees, prompts, and approvals.

Full specification: [docs/runtime-contract.md](https://github.com/OranjSvensk/ezbx/blob/main/docs/runtime-contract.md).

---

## Design Rules

1. **CLI, not a daemon:** Callers invoke the `ezbx` binary directly. With `--json`, stdout receives **one JSON object** and nothing else; progress and diagnostics go to stderr.
2. **Never interactive:** Contract commands never prompt. Destructive commands require `--yes` (and `destroy --json` is refused without it).
3. **Fail closed:** If Docker is down, the box isn't running, or images don't match `ezbx.toml`, `ezbx` exits non-zero with a structured error and never runs commands on the host.
4. **No secrets or prompts in results:** `ezbx` never logs or returns engine keys. `exec --json` returns the output of the command the caller itself chose to run.

---

## Capability Handshake (`ezbx version --json`)

Callers check compatibility before creating or starting boxes:

```text
ezbx version --json
```

```json
{
  "ok": true,
  "version": "0.8.0",
  "contractVersion": 1,
  "features": ["board-route", "events-jsonl", "gateway-events-jsonl", "gateway-queue", "lifecycle-v1", "net-four-modes", "readonly-masks", "status-v1"],
  "platform": "windows/amd64"
}
```

- Require exact `contractVersion === 1` and verify the features you rely on are present.
- Check `events-jsonl` for lifecycle streaming and `gateway-events-jsonl` for the gateway stream.
- Check `gateway-queue` before relying on `[gateway] max_model_requests` (new in `v0.8.0`).

---

## Commands

Every command accepts `--box NAME` (optional with one box in `ezbx.toml`; **required** when several boxes exist) and `--config FILE`.

| Command | Purpose |
|---|---|
| `ezbx create --box NAME --workspace FOLDER [...] --json` | Adds `[box.NAME]` to `ezbx.toml` (defaults from `offline` profile unless `--profile` is given) and creates the workspace folder. Refuses overlapping workspaces. Builds and starts nothing. |
| `ezbx build --box NAME` | Builds the gateway and box images (the only command that downloads). |
| `ezbx start --box NAME [--doctor] --json` | Starts the box from current images (like `up --no-doctor`). Fails closed on `image_mismatch` or `box_already_running`. A box configured for `airgap` starts without an engine, including with `--doctor`. |
| `ezbx exec --box NAME [--cwd DIR] [--timeout 10m] [--env K=V]... [--snapshot] --json -- CMD...` | Runs one command as `agent` (UID 1000) without a terminal. Captures up to 1 MiB each of stdout/stderr (`stdoutTruncated`/`stderrTruncated`). |
| `ezbx status --box NAME --json` | Read-only check returning `state` (`missing`, `stopped`, `running`, `unhealthy`), `workspace`, `networkMode`, `configNetworkMode`, `allow`, `gatewayHealthy`, `imageTag`, `imageCurrent`, and `ezbxVersion`. |
| `ezbx stop --box NAME --json` | Stops and removes containers and networks (same as `down`); keeps workspace, home volume, and snapshots. |
| `ezbx destroy --box NAME --yes [--remove-config] [--images] --json` | Removes containers, networks, home volume, state folder, and images used only by this box. Never touches `/workspace`. |
| `ezbx net MODE --box NAME` | Switches the running box between `airgap`, `off`, `allow`, and `on`. |
| `ezbx events --jsonl [--gateway] [--box NAME] [--since RFC3339]` | Follows lifecycle activity or gateway activity, with optional replay. |

### `ezbx exec` Guardrails
- `--timeout` wraps the command with `timeout` **inside the box** (with a 5-second kill grace), so timed-out processes don't linger inside the container. On timeout, `ok` is `false`, `error.code` is `"timeout"`, and partial `data` includes `"timedOut": true`.
- `--env` accepts plain variables only: proxy variables, `HOME`, `PATH`, `USER`, and names containing `KEY`, `TOKEN`, `SECRET`, or `PASSWORD` are refused (`invalid_args`).
- Runs the same pre-session check on read-only folders as `ezbx shell`: a newly added secret file on the host stops `exec` until you restart the box.

---

## JSON Envelope & Error Codes

Every `--json` command (except `version`) prints one envelope:

```json
{
  "ok": false,
  "box": "agent-ada",
  "contractVersion": 1,
  "error": {
    "code": "image_mismatch",
    "message": "the image ezbx-box:3f2a91c0d4be isn't built yet. Run ezbx build (it needs the internet once), then ezbx up"
  }
}
```

Exit codes: `0` on success, `2` for `invalid_args`, `1` for all other errors.

| Error Code | Meaning |
|---|---|
| `invalid_args` | Invalid flag, refused value, or missing `--box` when multiple boxes exist (exit code `2`) |
| `box_not_found` | `ezbx.toml` has no `[box.<name>]` entry with that name |
| `box_exists` | `ezbx create` was asked to create a box name that already exists |
| `box_not_running` | The box's containers are not running |
| `box_already_running` | `ezbx start` found the box already running (`stop` first to apply config changes) |
| `docker_unavailable` | Docker does not answer, or is older than Engine 28 |
| `image_mismatch` | Required image isn't built or doesn't match current `ezbx.toml` inputs (`ezbx build`) |
| `timeout` | `ezbx exec --timeout` stopped the command, or a step timed out |
| `internal_error` | Any other failure (details in `error.message`) |

---

## Runtime Events

`ezbx events --jsonl --box NAME` emits one JSON record per line with `id`, UTC `ts`, `event`, `box`, and `data`. Without `--since`, it follows new records. Pass an RFC3339 timestamp to replay retained records at or after that time before following live.

- The lifecycle stream includes `box.created`, `box.started`, `box.stopped`, `box.destroyed`, `exec.started`, `exec.exited`, `net.changed`, and `snapshot.created`. Exec start and exit records share an `execId`. Command arguments and output stay out of the stream.
- Each box keeps up to 1,024 lifecycle records, including while stopped. Destroy clears them and leaves a receipt eligible for replay for up to 24 hours. Use the explicit box name to look it up even if the config was removed.
- On reconnect, use the last timestamp you saw and deduplicate by `id`. A replay gap is reported on stderr with exit status 1. Use `status` to refresh box state before reconnecting.

### Gateway Activity

`ezbx events --jsonl --gateway --box NAME` reads a separate journal when gateway logging is enabled.

| Event | Data |
|---|---|
| `gateway.request` | `requestId`, known API `endpoint` or `other`, `status`, `durationMs`, and optional `tokensIn`, `tokensOut`, `queueMs` (time spent waiting for a turn, `v0.8.0`), `end`, `closed`, or `reason`. |
| `gateway.blocked_host` | `requestId`, normalized `host`, `status`, `reason`, and `doctor: true` when the probe marker was present. |

- Gateway replay keeps up to 256 records per box. Track its reconnect timestamp independently of lifecycle replay. Stop keeps the records and destroy removes them.
- Rebuild and recreate boxes started with an older gateway. With `[gateway] log = false`, the stream reports that gateway events are disabled. Recreate the box after changing the logging setting.
- Events omit prompts, replies, keys, model IDs, arbitrary request paths, and query strings.

See the [event schemas and retention rules](https://github.com/OranjSvensk/ezbx/blob/v0.8.0/docs/runtime-contract.md#gateway-activity).
