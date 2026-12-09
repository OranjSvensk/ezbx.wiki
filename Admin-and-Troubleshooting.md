# Admin Shell, Reset & Troubleshooting

Maintenance commands (`ezbx admin shell`, `ezbx reset`, `ezbx destroy`, and `ezbx doctor`) are for the **human**—never the agent inside the box. When `ezbx.toml` has multiple boxes, pass `--box NAME` so each command targets the right box's workspace and state folder.

---

## `ezbx admin shell` (Human-Only Root Shell)

Need to fix file ownership or inspect `/workspace` or `/home/agent` as `root`?

```text
ezbx admin shell [--net] [--box NAME] [-- COMMAND...]
```

- Launches a **separate, temporary** container (`ezbx-<box>-admin`) from your box image with `--user 0:0` and Docker's default capabilities (never `--privileged`, never any Docker socket).
- Uses `HOME=/root` so nothing the agent put in `/home/agent/.bashrc` runs as root.
- **No network by default** (add `--net` to connect to the gateway's outside network for downloads).
- **Nothing outside `/workspace` and `/home/agent` persists** after exit—OS tools for the agent still belong in `tools` in `ezbx.toml` + `ezbx build`.
- Read-only folders are **not** mounted in the admin shell.

---

## `ezbx reset` (Fresh Agent Home With Backup)

Replaces the gateway/box containers and gives the agent a fresh `/home/agent` volume while keeping `/workspace`, snapshots, approved hosts, `ezbx.toml`, and built images:

```text
ezbx reset [--rebuild] [--restore ID] [--yes] [--no-doctor] [--box NAME]
ezbx reset --list [--box NAME]
```

- **Safety backup first:** Before touching anything, backs up `ezbx.toml`, `approved-hosts`, and `/home/agent` (`home.tar`) into `state/<box>/backups/<timestamp>/`. Reads the tar back in full to verify its end marker; if any step fails, nothing is changed. Keeps the newest 5 backups.
- **Undo a reset:** Run `ezbx reset --restore <ID>` (from `ezbx reset --list`).
- **`--rebuild`:** Rebuilds both images without Docker's build cache before recreating the box.
- Refuses to run while a shell session or admin shell is open.

---

## `ezbx destroy` (Remove Everything ezbx Made)

Removes a box's containers, networks, `/home/agent` volume, state folder (including snapshots, logs, approved hosts, and backups), and the `ezbx` images used only by that box.

```text
ezbx destroy [--box NAME] [--remove-config] [--images] [--yes] [--json]
```

- **Never touches `/workspace`.**
- **Box-scoped images (`v0.4.0`):** Keeps base images (`node`, `golang`) and any `ezbx` images needed by another box in `ezbx.toml` or another container. Pass `--images` to remove every unused `ezbx` image and `images.json`.
- **Config cleanup:** Keeps `ezbx.toml` unless you pass `--remove-config`, which removes only that box's section (or deletes the file if it was the only box).
- Prints exact sizes and snapshot/backup counts and asks you to type the box name before deleting (with `--json`, `--yes` is required; refuses while a session is running).

---

## `ezbx doctor` (Full Health & Security Check)

```text
ezbx doctor [--config FILE] [--box NAME] [--json]
```

Reports health and recovery steps. Before the first start, it can identify a missing or mismatched image and give the build command for the selected box.
1. **Docker** is running and is Engine **28 or later**, and every harness in the box runs on its CPU architecture *(since `v0.8.0`)*.
2. **Model server** check against the configured `[engine].url` and the gateway’s upstream. A box configured for `airgap` skips model-server contact.
3. **Networks:** `inside` is `--internal` with `gateway_mode_ipv4=isolated` and IPv6 off; `outside` exists and is not internal.
4. **Gateway:** healthy, non-root, no capabilities, `no-new-privileges`, read-only root filesystem, attached to both networks, no public or admin ports published, no engine key in container env.
5. **Admin API & images:** admin API responds, engine is ready, and running images match current `ezbx.toml` and `ezbx` build inputs.
6. **Box & `/workspace`:** non-root, no capabilities, `no-new-privileges`, `inside` network only, no Docker socket, and `agent` can write to `/workspace`.
7. **Read-only folders:** mounted read-only, masks active, no new unmasked secret files, no unmasked defaults/content warnings.
8. **Inside-network throwaway probe:** tests model list + 1-token completion (up to 2 min timeout; in `airgap` mode verifies the model route is blocked and skips the completion), port-scans gateway (`8000` and `3128` only), verifies no direct route to public IPs/host/VM bridge, and verifies proxy blocks local/metadata addresses and obeys the active network mode. (`doctor` probes carry `X-Ezbx-Doctor: 1` so `ezbx net` excludes them from blocked-host warnings.)

---

## Common Issues & Fixes

### Required images are missing or stale

Run `ezbx doctor --box NAME` and follow the image guidance for that box. Use the same `--config FILE` you passed at startup. Build with `ezbx build --box NAME`, then start the box. If old containers are still running, bring them down before starting again.

### "Nothing answered at ..." during `up`, or no server listed by `init`
Make sure your model server is running with at least one model loaded. If it runs on a non-standard port, pass `--url http://127.0.0.1:PORT` to `ezbx init` or update `url` under `[engine]` in `ezbx.toml`.

### "the [engine] section changed"
Your `ezbx.toml` was written by `ezbx` 0.2 or earlier (`engine.use` or `[engine.<id>]`). Replace `[engine]` with `url` and `api = "auto"` (see [Configuration (`ezbx.toml`)](Configuration)), or re-run `ezbx init --url ...`.

### Model replies stop mid-thought (empty or cut-off answer)
Your model is likely a **reasoning model** spending its token budget on thinking. Add a `[models."<model-id>"]` section to `ezbx.toml` with `reasoning = true` and `max_tokens = 8192`, then run `ezbx down` and `ezbx up` (or `ezbx engine use`).

### "Permission denied" in `/workspace`
On native Linux, choose a workspace writable by UID 1000 or give that UID targeted write access on the host. On Windows, check the host folder permissions and Docker Desktop shares. If Docker Desktop created a missing workspace as root, you can fix that workspace’s ownership from the host:
- **PowerShell:** `ezbx admin shell -- chown 1000:1000 /workspace`
- **Git Bash:** `MSYS_NO_PATHCONV=1 ezbx admin shell -- chown 1000:1000 /workspace` *(prevents Git Bash from rewriting `/workspace` into a Windows path)*.

### "Admin shell is already running"
If a terminal window closed unexpectedly while `ezbx admin shell` was open, stop the leftover container:
```text
docker stop ezbx-main-admin
```
(Replace `main` with your box name if customized.)

### `ezbx shell` or `ezbx exec` refuses to start because of a new secret file
A file matching a secret mask (like `.env.prod` or `id_rsa`) was added to one of your read-only folders after `ezbx up`. Apply the new mask by running:
```text
ezbx down
ezbx up
```
