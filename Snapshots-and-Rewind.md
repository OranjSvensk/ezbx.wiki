# Snapshots, Review & Rewind

A **snapshot** is an undo point for your `/workspace` folder. Every `ezbx shell` automatically takes a snapshot before opening, so you can inspect everything an agent changed and roll back cleanly if needed.

```text
ezbx snapshot [-m NOTE]        # Take a manual undo point (kept until you delete it)
ezbx snapshot list             # List all snapshots (kind, time, file count, size, note)
ezbx snapshot remove ID        # Delete a snapshot (prompts unless --yes)
ezbx review [ID] [--diff]      # Show changed, added, and deleted files (newest by default)
ezbx rewind [ID] [--yes]       # Restore workspace to a snapshot (newest by default)
ezbx shell --no-snapshot       # Start a session without taking a snapshot first
```

---

## How the Snapshot Store Works

- **Stored outside the box:** Snapshots live in `state/<box>/snapshots/` on your host—never mounted into the box—so an agent can never delete or alter its own undo history.
- **Content-addressed & deduplicated:** Each file's contents are gzip-compressed and stored once by SHA-256 hash under `objects/`. Identical files across snapshots take zero extra space.
- **Atomic writes:** The snapshot's JSON manifest (`snaps/<id>.json`) is written through a temporary file last, so a crash never leaves a half-written snapshot.
- **Safe for nested Git repos:** `ezbx` does **not** use Git for its snapshot store (Git treats nested Git repos inside a workspace as submodule pointers rather than saving their files). `ezbx` snapshots nested `.git` folders in full, so even `git reset --hard` or rewritten commits inside `/workspace` can be rewound cleanly.
  - To keep output readable, `ezbx review` and `ezbx rewind` summarize `.git` internals in one line per project (for example: `git history: app/.git (git's own files: 5 changed, 3 new)`).
- **Concurrency lock:** A lockfile (`state/<box>/lock`) prevents two `ezbx` commands from modifying the store at once (stale locks older than 1 hour are automatically recovered).

---

## Automatic vs. Manual Snapshots & Exclusions

- **Automatic (`auto`):** Taken at the start of every `ezbx shell`. By default, the newest **20** automatic snapshots (including `rewind` safety snapshots) are kept; older ones are pruned and unreferenced objects are cleaned up.
- **Manual (`manual`):** Taken with `ezbx snapshot [-m NOTE]`. Never pruned automatically.
- **Default exclusions (`skip`):** Folder/file names `node_modules`, `.venv`, `venv`, `__pycache__`, `.pytest_cache`, `.mypy_cache`, `.next`, and `.cache` at any depth, plus files over `100m`.

### Customizing in `ezbx.toml`
```toml
[box.main.snapshots]
skip     = ["node_modules", ".venv", "*.log"]   # replaces defaults ([] disables skipping)
max_file = "100m"                               # skip files larger than this
keep     = 20                                   # automatic snapshots to retain
```
`skip` matches individual filenames/foldernames (not paths) using `*` and `?` wildcards.

---

## How `ezbx rewind` Protects Your Computer

Because `ezbx rewind` writes into your host workspace folder using your permissions, it includes extra safety checks:

1. **Refuses while the box is busy:** Won't run while any process other than the container's idle entrypoint is running in the box.
2. **Takes a safety snapshot first:** Records the current workspace as kind `rewind` before making changes, so a rewind itself can be undone.
3. **Reads files in full:** `review` and `rewind` hash every file's actual contents rather than trusting file size/timestamps.
4. **Guards against symlink/path escapes:** Refuses any path containing `..`, absolute paths, Windows drive letters/backslashes (`:` / `\`), and refuses to write through a folder that was replaced by a symbolic link.
5. **Leaves excluded folders alone:** Excluded folders like `node_modules` aren't overwritten or restored by snapshots.

> **Windows symlink note:** Restoring symbolic links on Windows requires Developer Mode or administrator rights. If Windows refuses to recreate a symlink, `rewind` reports it clearly.
