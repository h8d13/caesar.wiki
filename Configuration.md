## How config resolves

Two separate mechanisms, fully disjoint:

- **Env vars** (table below): read directly at startup. They own all deploy/infra knobs (`server`, `webRtc`, `limits`). None have a `config.ini` counterpart.
- **`config.ini`** (auto-created under the data volume, e.g. `./data/config.ini`): file-based config, holds the rate limiters and login lockout only. Missing sections are refilled from defaults and rewritten on every boot, so old configs self-upgrade (no manual migration).

No key lives in both. Set ports, debug, WebRTC and the user cap via env; tune the limiters in `config.ini`.

---

## Operator knobs

| Variable | Default | Range / values | What it does |
|---|---|---|---|
| `CAESAR_SITE` | `localhost` | single hostname (`:port` for `prod-dev` only) | Public host the instance answers on. Read by both containers: Caddy site address, and the server's WebAuthn RP ID + expected origin. Single host only, the server throws at boot on a space/comma value (see [Caddy vs app](#caddy-vs-app-who-reads-what)). |
| `CAESAR_PORT` | `4991` | positive integer | Internal HTTP port the server listens on (behind Caddy). `docker-compose.yaml` feeds the same value to Caddy as `CAESAR_UPSTREAM`, so both sides move together. |
| `CAESAR_MAX_REQUEST_BODY_BYTES` | `65536` (64 KiB) | positive integer (bytes) | Hard cap on buffered request bodies (`/login`, `/login-2fa`). Caps memory an unauthenticated peer can make the server hold before auth or rate limiting runs. Uploads have their own path and limits. |
| `CAESAR_DEBUG` | `false` in prod, `true` in dev | boolean | Verbose server logs. |
| `CAESAR_MAX_USERS` | `0` (unlimited) | non-negative integer | Cap on active (non-deleted) registered users. Bootstrap (first signup) always bypasses. New invites refused at cap; signup refused at cap. UI shows `X / Y users` on the Invites screen when set. |
| `CAESAR_WEBRTC_WORKERS` | `1` | non-negative integer | Mediasoup worker processes. Each worker binds `CAESAR_WEBRTC_PORT + i`. Must match the exposed port range in `docker-compose.yaml`. Primary CPU/concurrency lever. |
| `CAESAR_WEBRTC_PORT` | `40000` | positive integer | Base port for mediasoup workers. Worker N binds base+N. |
| `CAESAR_WEBRTC_ANNOUNCED_ADDRESS` | empty (auto) | IP literal | LAN/public IP advertised in ICE candidates. Set only when clients can't reach the host via its default address (e.g. testing from another LAN device against `prod-dev`). |
| `CAESAR_WEBRTC_MAX_BITRATE` | `30000000` (30 Mbps) | positive integer (bps) | Per-user transport cap (sum of inbound + outbound across that user's mic/cam/screenshare). Applied via `setMaxIncomingBitrate` / `setMaxOutgoingBitrate`. |
| `CAESAR_WEBRTC_LOG_LEVEL` | `warn` in prod, `debug` in dev | `debug`, `warn`, `error`, `none` | Mediasoup worker log verbosity. |
| `CAESAR_WEBAUTHN_RPNAME` | `Caesar` | string | 2FA hardware keys. Display name shown in browser 2FA prompts. |
| `CAESAR_TRUSTED_PROXY_HOPS` | `1` | non-negative integer | Reverse proxies in front of the app. Client IP (for rate limiting + audit) is the Nth `X-Forwarded-For` from the right. `1` matches the bundled Caddy; `0` = exposed directly (trust socket peer only). |
| `CAESAR_TRUSTED_CLIENT_IP_HEADER` | empty | header name | Single-value real-IP header to trust for CDN setups (e.g. `cf-connecting-ip` behind Cloudflare). Overrides `CAESAR_TRUSTED_PROXY_HOPS`. Empty = don't trust such headers (spoofable). |

---

## Internal / build-time 

> Avoid touching, unless you know what you doing

| Variable | Set by | Purpose |
|---|---|---|
| `CAESAR_ENV` | `Dockerfile.prod` (= `production`) | Marks runtime as production. Dev path leaves it unset. |
| `CAESAR_BUILD_VERSION` | Docker `--build-arg` | Burned into the bundle at build time. Surfaced in UI. |
| `MEDIASOUP_WORKER_BIN` | `dev.sh` (host) or Dockerfile (container) | Path to the prebuilt mediasoup worker. Skips the native build. |
| `CAESAR_TLS_DIRECTIVE` | `docker-compose.yaml` (`prod-dev` profile only) | Injects `tls internal` into Caddyfile for self-signed `:8443`. |
| `CAESAR_UPSTREAM` | `docker-compose.yaml` (both caddy services) | Caddy's reverse proxy target. Prod: `caesar:${CAESAR_PORT}`. Prod-dev: `caesar-prod-dev:4991`. |

---

## Caddy vs app: who reads what

`caddy/Caddyfile` has exactly three substitution points, all resolved **by
Caddy, from the caddy container's environment**, at config load:

```Caddyfile
{$CAESAR_SITE:localhost} {                       # site address
	{$CAESAR_TLS_DIRECTIVE:}                 # prod-dev: tls internal
	reverse_proxy {$CAESAR_UPSTREAM:caesar:4991}
}
```

So a var only reaches Caddy if it sits in the **caddy** service's
`environment:` block, and only reaches the app if it sits in the **caesar**
service's. `CAESAR_SITE` is in both, and means something different on each
side:

| side | what it takes from `CAESAR_SITE` |
|---|---|
| Caddy | site address: which `Host` matches, which name ACME requests a cert for, and (if you write `host:port`) which port to listen on |
| server | `RP_ID` = hostname with the port stripped; `EXPECTED_ORIGIN` = scheme + full value. Scheme is `http` only for bare `localhost`, `https` otherwise |

Two consequences worth knowing before you edit either file:

- **One host per instance.** Caddy happily takes `example.com, www.example.com`
  as one site block, and the app would then derive a nonsense RP ID from it:
  hardware 2FA and passkeys stop verifying while password login keeps working.
  The server rejects such a value at boot instead. Aliases get their own
  `redir` block, see [Home](./Home#domains).
- **Ports are Caddy's job.** The prod caddy service publishes 80/443 only, so
  `CAESAR_SITE=example.com:9000` just makes Caddy listen where nothing is
  published. `localhost:8443` is the one supported ported form (`prod-dev`).

Nothing else in the server checks request origin: it is same-origin by design
(CSP + `Cross-Origin-Opener-Policy` / `-Resource-Policy: same-origin`, no CORS
allowlist). `CAESAR_SITE` is not a CORS setting.

---

## Where to set them

- **Prod (single instance)**: write to `.env` at the repo root. `docker-compose.yaml` sources it automatically.
- **Prod (multi-instance)**: per-service `environment:` block in `docker-compose.yaml`.
- **Dev (`./dev.sh`)**: export in your shell or prepend the command. `MEDIASOUP_WORKER_BIN` is auto-set by the script.

---

## Rate limiters & login lockout (INI only)

No env overrides. Edit `config.ini` directly: `[rateLimiters.*]` (each limiter has `maxRequests` + `windowMs`) and `[loginLockout]` (`maxFailures`, `windowMs`, `baseLockMs`, `maxLockMs`). Defaults are in `apps/server/src/config.ts`.

