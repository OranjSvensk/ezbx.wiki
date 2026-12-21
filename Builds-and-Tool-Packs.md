# Builds, Lockfiles & Tool Packs (`ezbx build`)

`ezbx build` builds the two Docker images (`ezbx-gateway` and `ezbx-box`) from files **embedded directly inside the `ezbx` binary** (via Go's `embed` package), so `ezbx build` works even without a clone of the repository.

```text
ezbx build                  # Build missing gateway/box images for all boxes in ezbx.toml
ezbx build --box NAME       # Build images for one box only
ezbx build --prune          # Also remove older ezbx images (asks first; keeps all boxes' current ones)
ezbx build --prune --yes    # Prune older images without prompting
```

- `ezbx init` builds missing images automatically right before starting the box.
- `ezbx up` and `ezbx start` **never** build images; if an image is missing, they tell you to run `ezbx build`.
- After editing `harnesses` or `tools` in `ezbx.toml` (or running `ezbx harness add | remove`), run `ezbx build`, `ezbx down`, and `ezbx up`.

---

## Content-Hashed Image Names & `images.json`

Every image is tagged with the first 12 hex characters of a SHA-256 hash of its exact inputs (for example `ezbx-box:3f2a9c1d0b7e`) and carries the full hash in an `ezbx.inputs` Docker label:

- **Gateway (`ezbx-gateway:<hash>`):** Deterministic tar of the embedded source and `docker/gateway.Dockerfile`. Any change to `ezbx`'s code produces a new gateway hash. (~13–15 MB.)
- **Box (`ezbx-box:<hash>`):** Deterministic tar of `docker/box.Dockerfile`, the selected harnesses' install files/lockfiles (not `manifest.json` notes), and the selected tools. Adding/removing a harness or tool produces a new box image name. Two boxes with identical harnesses and tools share the same box image automatically.
- **`ezbx up` verification:** Computes the expected hash from your `ezbx.toml` and refuses any image missing the matching `ezbx.inputs` label (preventing manually tagged `docker build -t` images from slipping in).
- **Build record (`images.json`):** Stored next to `ezbx.toml`. After building, `ezbx` inspects the finished image in a throwaway zero-network, zero-capability container to record the exact Debian snapshot date, Debian package versions, and installed harness versions.

---

## Supply-Chain Pinning (`ezbx.lock`)

`ezbx.lock` at the repository root pins every build input (verified by tests so the repo fails CI if `ezbx.lock` is out of date):

| Layer | How It Is Pinned |
|---|---|
| **Base images** | `golang:1.27.4@sha256:...` `node:24.22.3-bookworm-slim@sha256:...` and the Hermes-only Python 3.14 Bookworm image pinned by exact digest. |
| **Debian packages** | `docker/box.Dockerfile` points `apt` at the exact dated `snapshot.debian.org` archive embedded in the Node base image (checking archive signatures). |
| **Go modules (gateway)** | The Go module has no third-party dependencies. |
| **Node harnesses** | Exact versions + `package-lock.json` integrity hashes (`ezbx.lock` stores each lockfile's SHA-256), installed with `npm ci --ignore-scripts`. |
| **Hermes** | A disposable stage builds the wheel from pinned source offline. A separate offline stage installs 78 SHA-256-locked wheels with `--no-index --require-hashes --only-binary=:all:`. The private Python runtime leaves the shared Debian Python tool unchanged. |

---

## Tool Packs & Individual Tools

Because the `agent` user has no root privileges and no package manager rights inside the box, tools are chosen in `ezbx.toml` and compiled into the image at build time:

```toml
tools = ["pack:coding", "ffmpeg"]
```

### Included Packs (`catalog/packs/`)
| Pack | Included Tools | Notes |
|---|---|---|
| `pack:coding` *(default in `init`)* | `curl`, `jq`, `less`, `make`, `python3`, `unzip` | Everyday CLI tools. (`python3` is Debian's Python 3 without `pip`/`venv` yet.) |
| `pack:web` | `chromium` (`chromium`, `fonts-liberation`) | Headless browser. Adds several hundred MB. Runs with `--no-sandbox` inside the box (since the container drops the kernel features Chromium's internal sandbox uses, and removes the setuid `chromium-sandbox` helper). |
| `pack:media` | `ffmpeg`, `imagemagick` | Audio, video (`ffmpeg`, `ffprobe`), and image (`convert`, `identify`) tools. |

### Always Included (Per-Harness Dependencies)
Harnesses declare required tools in their manifests—for example `fd` (linked from Debian's `fd-find`) and `ripgrep` (`rg`) for Pi/omp, `ripgrep` for all other harnesses, and `python3` for Hermes—which are automatically included whenever that harness is selected.

### Individual Tool IDs (`catalog/tools/`)
Every tool in the catalog is a verified Debian package entry:
`chromium`, `curl`, `fd`, `ffmpeg`, `imagemagick`, `jq`, `less`, `make`, `python3`, `ripgrep`, `unzip`.

*(Planned: verified direct-download binaries with SHA-256 checks for tools Debian lacks or ships too old.)*
