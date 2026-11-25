# Starter Profiles

**Starter profiles** are ready-made presets of harnesses, built-in tools, network mode, and allowed websites that `ezbx init` offers when setting up a new box.

```text
ezbx init --list-profiles
ezbx init --profile web-dev
ezbx init --profile python-ml --yes
```

---

## Included Profiles

Each profile lives as a plain JSON data file in `catalog/profiles/<id>.json`.

| ID | Name | Harnesses | Tools | Network | Allowed Hosts |
|---|---|---|---|---|---|
| `offline` | Offline coding | `pi` | `pack:coding` | `off` | *(none)* |
| `open` | Open workspace | `pi` | `pack:coding`, `pack:web`, `pack:media` | `on` | *(all public hosts; LAN/host still blocked)* |
| `python-ml` | Python and ML | `pi` | `pack:coding` | `allow` | `files.pythonhosted.org`, `github.com`, `huggingface.co`, `pypi.org` |
| `research` | Research | `pi` | `pack:coding`, `pack:web` | `allow` | `arxiv.org`, `en.wikipedia.org`, `github.com`, `raw.githubusercontent.com` |
| `web-dev` | Web development | `pi` | `pack:coding`, `pack:web` | `allow` | `api.github.com`, `github.com`, `raw.githubusercontent.com`, `registry.npmjs.org` |

### Things to know about specific profiles
- **`open`:** Builds all three verified tool packs (`pack:coding`, `pack:web`, `pack:media`) and sets `network = "on"` for full public internet access while keeping the box non-root and isolated from your LAN, host loopback services, and files outside `/workspace`.
- **`research` and `web-dev`:** Both include `pack:web`, which adds headless Chromium (several hundred MB; see [Builds, Lockfiles & Tool Packs](Builds-and-Tool-Packs)). If you want a smaller `research` box, override tools during setup with `--tools pack:coding`.
- **`python-ml`:** `python3` in `pack:coding` is Debian's Python 3 without `pip` or `venv` built in yet, though the profile sets the PyPI, Hugging Face, and GitHub network allowlist alongside everyday coding tools.

---

## How Profiles Work

1. **Explicit settings, no hidden state.**
   When `ezbx init` applies a profile, it writes plain `harnesses`, `tools`, `network`, and `allow` fields directly into `ezbx.toml`—never a hidden `profile = "..."` key. That way:
   - Every allowed domain and tool is visible when you read `ezbx.toml`.
   - Future updates to `ezbx` can never silently change the rules of an existing box.
2. **Safe default for unattended runs.**
   On a brand-new setup, `offline` is the default (`1`), so `ezbx init --yes` stays completely offline unless you explicitly ask for another profile or network mode.
3. **Overrides work naturally.**
   Every prompt and flag after the profile step (`--harness`, `--tools`, `--network`) can override what the profile suggested. If you override `--network` to `off` or `on`, `ezbx init` clears the profile's `allow` list.
4. **Re-running `ezbx init` on an existing config.**
   If `ezbx.toml` already exists, `ezbx init` skips the starter profile prompt so it won't overwrite your custom settings. To apply a profile to an existing config, pass `--profile NAME` explicitly and review the diff before saving.
