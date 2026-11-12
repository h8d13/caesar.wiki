## How config resolves

Two separate mechanisms, fully disjoint:

- **Env vars** (table below): read directly at startup. They own all deploy/infra knobs (`server`, `webRtc`, `limits`). None have a `config.ini` counterpart.
- **`config.ini`** (next to `docker-compose.yaml`, mounted read-only): rate limiters and login lockout only. The server reads it and never writes it. Missing keys use the defaults from code, so new limiters need no migration.

No key lives in both. Set ports, debug, WebRTC and the user cap via env; tune the limiters in `config.ini`.

---

## Operator knobs

| Variable | Default | Range / values | What it does |
|---|---|---|---|
| `CAESAR_IMAGE_TAG` | `edge` | `edge`, `sha-<short>`, `latest`, `x.y`, `x.y.z`, or a local tag | Compose only: which `ghcr.io/h8d13/caesar` image the `caesar` service runs. Follow master with `edge`, pin a commit with `sha-<short>`, a release with `x.y.z` (none published yet), or run your own build (see [Home](./Guide#running-your-own-build)). |
| `CAESAR_SITE` | `localhost` | single hostname (`:port` for `prod-dev` only) | Public host the instance answers on. Read by both containers: Caddy site address, and the server's WebAuthn RP ID + expected origin. Single host only, the server throws at boot on a space/comma value (see [Caddy vs app](#caddy-vs-app-who-reads-what)). |
| `CAESAR_MEM_LIMIT` | `2g` | size (`768m`, `1g`, ...) | Compose only: memory cap of the `caesar` container (Node + mediasoup workers + 64 MiB per login being hashed). Above it the kernel kills the container and compose restarts it. On a 1-2 GB VPS set about RAM minus 512m; raise it on a busy voice server. |
| `CAESAR_CPUS` | `0` (no cap) | number, at most the host's vCPUs | Compose only: CPU cap of the `caesar` container. Docker refuses to start a container asking for more CPUs than the host has, hence no cap by default. Rootless podman needs the `cpu` cgroup controller delegated for a non-zero value. |
| `CAESAR_PORT` | `4991` | positive integer | Internal HTTP port the server listens on (behind Caddy). `docker-compose.yaml` feeds the same value to Caddy's `--to caesar:<port>`, so both sides move together. |
| `CAESAR_MAX_REQUEST_BODY_BYTES` | `65536` (64 KiB) | positive integer (bytes) | Hard cap on buffered request bodies (`/login`, `/login-2fa`). Caps memory an unauthenticated peer can make the server hold before auth or rate limiting runs. Uploads have their own path and limits. |
| `CAESAR_DEBUG` | `false` in prod, `true` in dev | boolean | Verbose server logs. |
| `CAESAR_MAX_USERS` | `0` (unlimited) | non-negative integer | Cap on active (non-deleted) registered users. Bootstrap (first signup) always bypasses. New invites refused at cap; signup refused at cap. UI shows `X / Y users` on the Invites screen when set. |
| `CAESAR_WEBRTC_WORKERS` | `3` in `docker-compose.yaml` (`1` bare server) | non-negative integer | Mediasoup worker processes. Each worker binds `CAESAR_WEBRTC_PORT + i`. Must fit the published port range in `docker-compose.yaml` (`40000-40002`). Primary CPU/concurrency lever. |
| `CAESAR_WEBRTC_PORT` | `40000` | positive integer | Base port for mediasoup workers. Worker N binds base+N. |
| `CAESAR_WEBRTC_ANNOUNCED_ADDRESS` | empty (auto) | IP literal | LAN/public IP advertised in ICE candidates. Set only when clients can't reach the host via its default address (e.g. testing from another LAN device against `prod-dev`). |
| `CAESAR_WEBRTC_MAX_BITRATE` | `30000000` (30 Mbps) | positive integer (bps) | Per-user transport cap (sum of inbound + outbound across that user's mic/cam/screenshare). Applied via `setMaxIncomingBitrate` / `setMaxOutgoingBitrate`. |
| `CAESAR_WEBRTC_LOG_LEVEL` | `warn` in prod, `debug` in dev | `debug`, `warn`, `error`, `none` | Mediasoup worker log verbosity. |
| `CAESAR_WEBAUTHN_RPNAME` | `Caesar` | string | 2FA hardware keys. Display name shown in browser 2FA prompts. |
| `CAESAR_TRUSTED_PROXY_HOPS` | `1` | non-negative integer | Reverse proxies in front of the app. Client IP (for rate limiting + audit) is the Nth `X-Forwarded-For` from the right. `1` matches the bundled Caddy; `0` = exposed directly (trust socket peer only). Behind a CDN read [Behind a CDN](#behind-a-cdn-client-ip) before touching it. |
| `CAESAR_TRUSTED_CLIENT_IP_HEADER` | empty | header name | Single-value real-IP header to trust for CDN setups (e.g. `cf-connecting-ip` behind Cloudflare). Overrides `CAESAR_TRUSTED_PROXY_HOPS`. Empty = don't trust such headers (spoofable). **Only safe when nothing but the CDN can reach ports 80/443 of this server**, see [Behind a CDN](#behind-a-cdn-client-ip). |

The `caesar` container also runs with a fixed `pids_limit: 512`, no
capabilities, `no-new-privileges`, and rotated logs (5 x 10 MB, both
containers); those are plain values in `docker-compose.yaml`, change them in
`docker-compose.override.yaml` if you must.

---

## Behind a CDN: client IP

The client IP feeds every per-IP rate limit, the login lockout and the audit
log. Without a CDN leave both variables alone: Caddy is the first server
clients connect to, it ignores any `X-Forwarded-For` they send and sets it to
the address it saw, and `CAESAR_TRUSTED_PROXY_HOPS=1` reads exactly that.

Behind a CDN (Cloudflare proxy, ...) Caddy's peer is the CDN edge, and there
are two ways to get the real client back. Both have a condition; skip it and
the setup is worse than having no CDN.

**`CAESAR_TRUSTED_CLIENT_IP_HEADER=cf-connecting-ip`** (or your CDN's header).
Caddy passes request headers it does not know through to the server untouched,
and `docker-compose.yaml` publishes 80/443 to the whole internet. Anyone who
connects to the server's own IP instead of going through the CDN can send that
header themselves and choose a new IP on every request: no rate limit and no
login lockout applies to them, and the audit log records whatever they typed.
The server's IP is not a secret either: it is announced to every voice user in
the WebRTC ICE candidates (`CAESAR_WEBRTC_ANNOUNCED_ADDRESS`, or what
`CAESAR_SITE` resolves to).

Requirement: firewall the origin so that **only the CDN's published IP ranges
reach 80/443** (tcp and udp), e.g. in the VPS provider's firewall. With rootful
Docker `ufw` cannot do it, published ports bypass it (see
[Guide](./Guide#firewall)). Keep the list current, CDNs add ranges. The voice
ports stay open to everyone: voice does not go through the CDN.

**`CAESAR_TRUSTED_PROXY_HOPS`**, without the header:

- `1` (default): by default Caddy trusts no proxy, so it drops the
  `X-Forwarded-For` the CDN sent and puts the CDN edge address there. Nothing is
  spoofable, but every user now shares a handful of edge IPs: one person
  failing logins or hitting a rate limit locks out everyone behind the same
  edge. Not usable as is.
- `2`: correct only together with a [Custom Caddyfile](./Guide#custom-caddyfile)
  that tells Caddy which peers are the CDN, so it keeps their
  `X-Forwarded-For` and appends the edge address:

  ```Caddyfile
  {
  	servers {
  		trusted_proxies static 173.245.48.0/20 103.21.244.0/22 # ... the CDN's full list
  	}
  }
  ```

  A request that reaches the origin directly is not from a trusted range, so
  Caddy overwrites its `X-Forwarded-For` with the real peer (one entry, fewer
  than 2 hops, and the server falls back to the socket peer, which is Caddy:
  such requests share one bucket instead of picking their own IP). `2` without
  `trusted_proxies` behaves the same for everybody: all users in one bucket.

Either way the origin firewall above is the better half of the fix: it is what
keeps people from skipping the CDN at all.

---

## Internal / build-time 

> Avoid touching, unless you know what you doing

| Variable | Set by | Purpose |
|---|---|---|
| `CAESAR_ENV` | `Dockerfile.prod` (= `production`) | Marks runtime as production. Dev path leaves it unset. |
| `CAESAR_BUILD_VERSION` | Docker `--build-arg`: CI image (tag or short hash). Unset: git short hash, or `dev` without git (local image builds) | Burned into the bundle at build time. Surfaced in UI. |
| `XDG_CONFIG_HOME` | `Dockerfile.prod` (= `/home/node/.config`) | Data path parent: everything lives in `$XDG_CONFIG_HOME/caesar`, the mount point of the data volume. |

---

## Caddy vs app: who reads what

The caddy service has no config file and no environment. Compose substitutes
`.env` / shell values straight into its command line:

```yaml
command: >-
  caddy reverse-proxy
  --from ${CAESAR_SITE:-localhost}       # site address
  --to caesar:${CAESAR_PORT:-4991}       # upstream
```

`compose.prod-dev.yaml` adds `--internal-certs` (self-signed) with fixed
`localhost:8443` / `caesar:4991`. The app only sees what sits in the
**caesar** service's `environment:` block. With a
[Custom Caddyfile](./Guide#custom-caddyfile) the site address is whatever you
write there, keep it equal to `CAESAR_SITE`.

`CAESAR_SITE` reaches both, and means something different on each side:

| side | what it takes from `CAESAR_SITE` |
|---|---|
| Caddy | site address: which `Host` matches, which name ACME requests a cert for, and (if you write `host:port`) which port to listen on |
| server | `RP_ID` = hostname with the port stripped; `EXPECTED_ORIGIN` = scheme + full value. Scheme is `http` only for bare `localhost`, `https` otherwise |

Two consequences worth knowing before you edit either file:

- **One host per instance.** Caddy happily takes `example.com, www.example.com`
  as one site block, and the app would then derive a nonsense RP ID from it:
  hardware 2FA and passkeys stop verifying while password login keeps working.
  The server rejects such a value at boot instead. Aliases get their own
  `redir` block, see [Home](./Guide#domains).
- **Ports are Caddy's job.** The prod caddy service publishes 80/443 only, so
  `CAESAR_SITE=example.com:9000` just makes Caddy listen where nothing is
  published. `localhost:8443` is the one supported ported form (`prod-dev`).

Nothing else in the server checks request origin: it is same-origin by design
(CSP + `Cross-Origin-Opener-Policy` / `-Resource-Policy: same-origin`, no CORS
allowlist). `CAESAR_SITE` is not a CORS setting.

---

## Where to set them

- **Prod (single instance)**: `.env` next to `docker-compose.yaml`, start from
  [env.example](https://github.com/h8d13/caesar/blob/master/env.example).
  Every variable in it reaches the server (`env_file`), and compose also uses it
  for `CAESAR_SITE` / `CAESAR_PORT` on the Caddy side. Apply with `docker compose up -d`.
- **Prod (multi-instance)**: per-service `environment:` block in `docker-compose.override.yaml` (see [Multi-instances](./Multi‐instances)).
- **Dev (`compose.dev.yaml`)**: `.env.dev` at the repo root (gitignored), same variables.

---

## Rate limiters & login lockout (INI only)

No env overrides. The shipped
[config.ini](https://github.com/h8d13/caesar/blob/master/config.ini) lists every
key commented out at its default. Uncomment and change what you need, then:

```shell
docker compose restart caesar
```

Sections: `[rateLimiters.*]` (each limiter has `maxRequests` + `windowMs`) and
`[loginLockout]` (`maxFailures`, `windowMs`, `baseLockMs`, `maxLockMs`).
Defaults live in `apps/server/src/helpers/ini-config.ts`; a test keeps the
shipped file in sync with them.

A typo'd key or bad value stops the boot and names it (`docker logs caesar`):

```
[caesar] fatal during boot: Error: invalid config.ini:
✖ Unrecognized key: "loginn"
  → at rateLimiters
```

`config.ini` must exist when the container is created: a missing bind-mount
source gets created as a directory, and the server refuses to boot saying so.
Remove that directory, download the file, `docker compose up -d`.

In dev (`compose.dev.yaml`): same format, optional, at
`apps/server/data/config.ini` in the checkout.

