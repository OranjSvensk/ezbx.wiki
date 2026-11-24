# Read-Only Folders & Secret Masking

Read-only folders let you share extra host folders with the agent—such as reference projects or documentation—at `/readonly/<name>` inside the box. The agent can read them, can never modify them, and common secret files inside them are automatically hidden.

```toml
[[box.main.readonly]]
path   = "~/projects"
name   = "projects"                     # optional: mounted at /readonly/projects
mask   = ["secrets.yml", "private/"]    # extra patterns hidden on top of defaults
unmask = [".npmrc"]                     # optional: reveal a specific default mask
```

---

## How Masking Works

When `ezbx up` starts the box:
1. It **bind-mounts** (maps a host folder directly into the container) each folder read-only at `/readonly/<name>` (`name` defaults to the folder's own name, lowercased).
2. For every file matching a mask pattern, it mounts `/dev/null` read-only over that path—inside the box, the file appears as 0 bytes.
3. For every folder matching a mask pattern, it mounts an empty read-only **tmpfs** (a tiny in-memory folder, `4k`, mode `0555`) over it—inside the box, the folder appears completely empty.

Because the agent has no Linux capabilities (`umount` and `mount -o remount,rw` fail), it cannot uncover the masked host files.

### Safeguards & Limits at `ezbx up`
- **Same folder restrictions as workspace:** Refuses drive roots, your home folder itself, system folders, `ezbx` config/state folders, overlaps with `/workspace` or another read-only folder, and folders whose own name is a default mask (like `~/.ssh` or `~/.aws`).
- **Walk & mount caps:** Walking stops past **200,000 entries** (suggesting a narrower folder) and stops if more than **256 mask mounts** would be created (telling you which pattern matched most so you can mask its parent folder instead).
- **Links and Windows junctions:** The walk never follows symlinks or Windows junctions and leaves them unmasked (in the box, host-absolute targets resolve to nonexistent `/mnt/host/...` paths). Note: the link target string itself stays visible via `readlink`.

---

## Built-In Default Masks

Matched case-insensitively at any depth (a trailing `/` matches folders only):

| Kind | Default Patterns |
|---|---|
| **Environment files** | `.env`, `.env.*` *(note: includes `.env.example` unless unmasked)* |
| **Keys & certificates** | `*.pem`, `*.key`, `*.p12`, `*.pfx`, `id_rsa*`, `id_ecdsa*`, `id_ed25519*` |
| **Credential folders** | `.ssh/`, `.aws/`, `.gnupg/`, `.kube/`, `.azure/`, `.config/gcloud/` |
| **Credential files** | `.netrc`, `.npmrc`, `.pypirc`, `.git-credentials`, `.docker/config.json`, `credentials.json` |

### Writing `mask` and `unmask` Patterns
- `*` and `?` match within a single file or folder name.
- A pattern containing `/` (like `.docker/config.json`) matches that path suffix at any depth.
- Start with `./` (like `./config/secrets.yml`) to anchor only to the root of that read-only folder.
- No `..`, no leading `/`, no backslashes `\`, and no empty patterns.
- `unmask` entries must match one of the built-in defaults **verbatim** (typos are refused).

---

## Content Warnings & Pre-Session Re-Checks

- **Secret-content warnings:** On unmasked files up to 1 MB, `ezbx init`, `ezbx up`, and `ezbx doctor` check for private key headers, cloud/API token shapes, and credentials inside `.git/config` URLs.
  - `ezbx init` lists matches and offers to add `./path` masks for them.
  - `ezbx up` and `ezbx doctor` print a warning naming the file and secret kind (never the secret text itself) and still start.
- **New secret files caught before `ezbx shell`:** Docker mounts are fixed while a container runs. Before starting each `ezbx shell` session, `ezbx` re-walks your read-only folders and compares filenames against `state/<box>/masks.json`. If a new file matching a mask appeared on the host since `ezbx up`, `ezbx shell` refuses to start until you run `ezbx down` and `ezbx up` to apply the new mask.

---

## Limits to Keep in Mind

- **Masking is by filename** (plus heuristic content warnings). A secret pasted into an ordinary source file (e.g., `config.go`) may still be readable if the content check doesn't recognize its shape.
- **Mid-session additions:** A secret file created on the host *while a shell session is already open* is readable until the next `ezbx shell` catches it.
- **Metadata stays visible:** Masked files still show their filename, size, and timestamp in directory listings—only their contents are hidden.
- **Network reminder:** Anything readable in `/readonly/<name>` can be sent to an allowed host when `network` is `"allow"` or `"on"`.
