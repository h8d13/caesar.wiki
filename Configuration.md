## How config resolves

Caesar reads `config.ini` (auto-created at first boot under the data volume, e.g. `./data/config.ini`). Env vars listed below override the matching INI key at startup. 

> Unset env var + unset INI key falls back to the default.

Missing INI sections are filled from defaults on every boot and rewritten, so old configs upgrade themselves when new keys are added. No manual migration.

---

## Operator knobs

| Variable | Default | Range / values | What it does |
|---|---|---|---|
| `CAESAR_SITE` | `localhost` | hostname, optionally with `:port` | Public host the instance answers on. Drives Caddy site block + WebAuthn RP ID + allowed origins. |
| `CAESAR_PORT` | `4991` | positive integer | Internal HTTP port the server listens on (behind Caddy). |
| `CAESAR_DEBUG` | `false` in prod, `true` in dev | boolean | Verbose server logs. |
| `CAESAR_MAX_USERS` | `0` (unlimited) | non-negative integer | Cap on active (non-deleted) registered users. Bootstrap (first signup) always bypasses. New invites refused at cap; signup refused at cap. UI shows `X / Y users` on the Invites screen when set. |
| `CAESAR_WEBRTC_WORKERS` | `1` | non-negative integer | Mediasoup worker processes. Each worker binds `CAESAR_WEBRTC_PORT + i`. Must match the exposed port range in `docker-compose.yaml`. Primary CPU/concurrency lever. |
| `CAESAR_WEBRTC_PORT` | `40000` | positive integer | Base port for mediasoup workers. Worker N binds base+N. |
| `CAESAR_WEBRTC_ANNOUNCED_ADDRESS` | empty (auto) | IP literal | LAN/public IP advertised in ICE candidates. Set only when clients can't reach the host via its default address (e.g. testing from another LAN device against `prod-dev`). |
| `CAESAR_WEBRTC_MAX_BITRATE` | `30000000` (30 Mbps) | positive integer (bps) | Per-user transport cap (sum of inbound + outbound across that user's mic/cam/screenshare). Applied via `setMaxIncomingBitrate` / `setMaxOutgoingBitrate`. |
| `CAESAR_WEBRTC_LOG_LEVEL` | `warn` in prod, `debug` in dev | `debug`, `warn`, `error`, `none` | Mediasoup worker log verbosity. |
| `CAESAR_WEBAUTHN_RPNAME` | `Caesar` | string | 2FA hardware keys. Display name shown in browser 2FA prompts. |
| `CAESAR_TRUSTED_PROXY_HOPS` | `1` | non-negative integer | How many reverse proxies sit in front of the app. The client IP (used for rate limiting, login lockout and audit logs) is taken as the Nth `X-Forwarded-For` entry from the right; entries further left are client-supplied and ignored. `1` matches the bundled Caddy. Set `0` when the app is exposed directly (trust only the socket peer, ignore all forwarding headers). |
| `CAESAR_TRUSTED_CLIENT_IP_HEADER` | empty | header name, e.g. `cf-connecting-ip` | Opt-in single-value real-IP header for CDN deployments (e.g. Cloudflare). When set it overrides `CAESAR_TRUSTED_PROXY_HOPS`. Leave empty unless you are actually behind that CDN, otherwise the header is spoofable. |
| `CAESAR_LOGIN_LOCKOUT_MAX_FAILURES` | `10` | non-negative integer | Failed credential attempts from one IP before it is locked out. Sits behind the `joinServer` burst limiter and targets sustained brute force; a successful login clears the counter. IP-keyed, not per-account (avoids account-lockout DoS). In-memory, resets on restart. |
| `CAESAR_LOGIN_LOCKOUT_WINDOW_MS` | `900000` (15 min) | non-negative integer (ms) | Window over which failures accumulate. |
| `CAESAR_LOGIN_LOCKOUT_BASE_LOCK_MS` | `300000` (5 min) | non-negative integer (ms) | First lock duration once the threshold is hit; doubles per extra failure. |
| `CAESAR_LOGIN_LOCKOUT_MAX_LOCK_MS` | `3600000` (1 h) | non-negative integer (ms) | Cap on the doubling lock duration. |

---

## Internal / build-time 

> Avoid touching, unless you know what you doing

| Variable | Set by | Purpose |
|---|---|---|
| `CAESAR_ENV` | `Dockerfile.prod` (= `production`) | Marks runtime as production. Dev path leaves it unset. |
| `CAESAR_BUILD_VERSION` | Docker `--build-arg` | Burned into the bundle at build time. Surfaced in UI. |
| `MEDIASOUP_WORKER_BIN` | `dev.sh` (host) or Dockerfile (container) | Path to the prebuilt mediasoup worker. Skips the native build. |
| `CAESAR_TLS_DIRECTIVE` | `docker-compose.yaml` (`prod-dev` profile only) | Injects `tls internal` into Caddyfile for self-signed `:8443`. |
| `CAESAR_UPSTREAM` | `docker-compose.yaml` (`prod-dev` profile only) | Overrides Caddy's reverse proxy target to `caesar-prod-dev:4991`. |

---

## Where to set them

- **Prod (single instance)**: write to `.env` at the repo root. `docker-compose.yaml` sources it automatically.
- **Prod (multi-instance)**: per-service `environment:` block in `docker-compose.yaml`.
- **Dev (`./dev.sh`)**: export in your shell or prepend the command. `MEDIASOUP_WORKER_BIN` is auto-set by the script.

---

## Rate limiters (INI only)

No env overrides. Edit `config.ini` directly under `[rateLimiters.*]`. Each limiter has `maxRequests` + `windowMs`. Defaults are in `apps/server/src/config.ts`.

