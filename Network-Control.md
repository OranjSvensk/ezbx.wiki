# Network Control (`ezbx net`)

`ezbx` controls outbound internet access from the box through the gateway's **egress proxy** (`:3128`) and controls model server access through the gateway's **model route** (`:8000`). Because the box sits on an isolated internal network with no direct route out, any tool that ignores proxy environment variables simply fails to connect.

---

## The Four Network Modes

| Mode | Model Route to Host | Outbound Internet | Intended Use |
|---|---|---|---|
| `airgap` | **No.** Every model request gets `403` (`network_airgap`). | **None.** Every proxy request gets `403 Forbidden`. | Offline tests, builds, linters, and reviewed scripts. |
| `off` *(default)* | Yes | **None.** Every proxy request gets `403 Forbidden`. | Local AI coding with no internet access. |
| `allow` | Yes | **Only approved domain names** (from `ezbx.toml`'s `allow` list, harness domains, and `ezbx net allow`). | Package registries or specific approved websites. |
| `on` | Yes | **Public internet** (local, LAN, loopback, and cloud metadata addresses remain blocked). | Research or setup sessions approved by the human. |

---

A box configured for `airgap` can start without a model-server URL. Startup, including `--doctor`, skips model-server contact. If you later switch that running box to a model-enabled mode, attach an unkeyed server with `ezbx engine use` or restart with a server and a model-enabled mode configured. [Runtime Contract](Runtime-Contract)

## Everyday Commands

```text
ezbx net                          # Show current mode, approved hosts, and recently blocked attempts
ezbx net allow registry.npmjs.org # Approve a host (saved to state/<box>/approved-hosts) and apply live
ezbx net remove registry.npmjs.org# Remove a saved host and apply live
ezbx net allow                    # Switch running box to allow mode (until next ezbx up)
ezbx net on                       # Switch running box to on mode (until next ezbx up)
ezbx net off                      # Switch running box to off mode (model route only)
ezbx net airgap                   # Close model route too (cancels in-flight model requests)
```

### Temporary vs. Permanent Changes
- **Mode switches** (`ezbx net airgap`, `off`, `allow`, `on`) apply only to the **running gateway**. The next `ezbx up` or gateway container restart reverts to `network` in `ezbx.toml`, so a forgotten `ezbx net on` never persists across sessions.
- **Approved hosts** (`ezbx net allow HOST`) are saved in `state/<box>/approved-hosts` (mounted read-only into the gateway, never the box), so they persist across restarts until removed with `ezbx net remove HOST`.
- **Tightening closes active tunnels and requests:** Switching from `on` to `allow` or `off` immediately closes any open proxy tunnels that violate the new rules, and switching to `airgap` also cancels any in-flight model requests at the upstream engine (both logged as `"closed": "network_tightened"`).
- **Clean blocked-hosts summary (`v0.4.0`):** `ezbx doctor`'s own proxy probes carry `X-Ezbx-Doctor: 1` (logged as `"doctor": true`) and are excluded from `ezbx net`'s list of blocked hosts.

To watch proxy denials as they happen, run `ezbx events --jsonl --gateway --box NAME` with gateway logging enabled. Proxy probes from `doctor` carry `doctor: true` in this stream. [Gateway activity](Runtime-Contract#gateway-activity)

> **Read-only folder reminder:** If you have read-only folders mounted, `ezbx net allow` and `ezbx net on` print a reminder naming those `/readonly/...` folders—an agent with internet access can upload anything it can read.

---

## Rules Enforced in Every Mode

1. **Ports 80 and 443 only.** SSH (22), custom ports (8080), and all other ports are refused.
2. **Hostnames only, no raw IP filtering in allowlists.**
   - Exact domains (`example.com`) match only that hostname.
   - Subdomain wildcards (`*.example.com`) match subdomains (`api.example.com`), **not** `example.com` itself.
   - Top-level wildcards (`*.com`) and IP addresses (`10.0.0.1`) are refused in allowlists.
   - HTTPS tunnels (`CONNECT`) are **never decrypted**, so filtering is by hostname rather than URL path.
3. **Local and private networks stay blocked—even in `on` mode.**
   - Blocks loopback (`127.0.0.0/8`, `::1`), private LAN ranges (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`), link-local / cloud metadata (`169.254.169.254`), carrier-grade NAT, multicast, reserved ranges, and IPv4-mapped IPv6 forms (`::ffff:`, NAT64, 6to4).
   - Blocks `localhost` and Docker Desktop names (`host.docker.internal`, `gateway.docker.internal`) by name.
4. **Resolve once, then connect (anti-DNS-rebinding).** The gateway resolves each hostname itself. If **any** returned IP is local/private (for example `localtest.me` -> `127.0.0.1` or `10.0.0.1.nip.io`), the request is refused (`local_address`). Otherwise it connects directly to the verified IP.
5. **Open connection cap:** Up to 256 concurrent proxy tunnels (returns `503` with `Retry-After` if exceeded).
