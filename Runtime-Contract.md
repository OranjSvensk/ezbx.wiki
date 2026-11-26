# Runtime Contract (`--json`)

> **Status (`v0.4.0`):** Phase 1 is built: `version --json`, `create`, `start`, `exec`, `status`, `stop`, `destroy --json`, multi-box `ezbx.toml`, and the four network modes (`airgap`, `off`, `allow`, `on`). Phase 2 (`ezbx events --jsonl`) is planned next.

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
  "version": "0.4.0",
  "contractVersion": 1,
  "features": ["lifecycle-v1", "net-four-modes", "readonly-masks", "status-v1"],
  "platform": "windows/amd64"
}
```

- Require exact `contractVersion === 1` and verify the features you rely on are present.
- `events-jsonl` will be added to `features` once `ezbx events --jsonl` ships.

---

## Commands

Every command accepts `--box NAME` (optional with one box in `ezbx.toml`; **required** when several boxes exist) and `--config FILE`.

| Command | Purpose |
|---|---|
| `ezbx create --box NAME --workspace FOLDER [...] --json` | Adds `[box.NAME]` to `ezbx.toml` (defaults from `offline` profile unless `--profile` is given) and creates the workspace folder. Refuses overlapping workspaces. Builds and starts nothing. |
| `ezbx build --box NAME` | Builds the gateway and box images (the only command that downloads). |
| `ezbx start --box NAME [--doctor] --json` | Starts the box from current images (like `up --no-doctor`). Fails closed on `image_mismatch` or `box_already_running`. |
| `ezbx exec --box NAME [--cwd DIR] [--timeout 10m] [--env K=V]... [--snapshot] --json -- CMD...` | Runs one command as `agent` (UID 1000) without a terminal. Captures up to 1 MiB each of stdout/stderr (`stdoutTruncated`/`stderrTruncated`). |
| `ezbx status --box NAME --json` | Read-only check returning `state` (`missing`, `stopped`, `running`, `unhealthy`), `workspace`, `networkMode`, `configNetworkMode`, `allow`, `gatewayHealthy`, `imageTag`, `imageCurrent`, and `ezbxVersion`. |
| `ezbx stop --box NAME --json` | Stops and removes containers and networks (same as `down`); keeps workspace, home volume, and snapshots. |
| `ezbx destroy --box NAME --yes [--remove-config] [--images] --json` | Removes containers, networks, home volume, state folder, and images used only by this box. Never touches `/workspace`. |
| `ezbx net MODE --box NAME` | Switches the running box between `airgap`, `off`, `allow`, and `on`. |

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

## Planned Phase 2: `ezbx events --jsonl`

Planned for a future release: `ezbx events --jsonl [--box NAME] [--since RFC3339]` will stream one compact JSON line per lifecycle event (`box.created`, `box.started`, `box.stopped`, `box.destroyed`, `exec.started`, `exec.exited`, `net.changed`, `net.blocked`, `gateway.request`, `snapshot.created`) without ever logging prompts, arguments, or secrets.
