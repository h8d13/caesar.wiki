Step by step, deploy your own server.

It is very simple really:

# Prerequisites: 

```shell
git bash docker.io docker-compose
```

This can be installed on any linux server. Optionally install `sqlite3` and `binutils` for debugging. 

> You can also achieve this with [rootless-docker](https://docs.docker.com/engine/security/rootless/) or `podman` + `podman-compose`.
> Rootless (either) can't bind 80/443 by default: `sysctl net.ipv4.ip_unprivileged_port_start=80`.

## Firewall 

Recommended: install `ufw` and disable your VPS provider built-in firewall. Reason being that a lot of cheap VPS providers do not support HTTP/3-Quic protocol. 

Setting up the firewall locally:

```shell
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp # SSH adjust if you moved sshd off 22
ufw allow 443 # caddy: https (tcp) + http/3 (udp)
ufw allow 80/tcp # caddy ACME http-01 + http->https redirect
ufw enable && ufw status
```

The catch is to not expose the `CAESAR_PORT: "4991"` as this is our reverse proxy through `caddy`.

You can test this by `curl -v` this port directly, it should hang at Trying...

> Note: `docker` publishes ports through its own `iptables` chain that bypasses `ufw`. So ufw protects against accidental host listeners, not against the ports compose publishes. The real surface is `docker-compose.yaml` `ports:` blocks.

---

## Get Caesar

Two ways, same `docker-compose.yaml`:

**Prebuilt image** (no build tools, no clone). Images live at
[ghcr.io/h8d13/caesar](https://github.com/h8d13/caesar/pkgs/container/caesar):
`latest` / `x.y.z` for releases, `edge` for master, amd64 + arm64.
Each build carries a GitHub provenance attestation (commit + workflow run):
`gh attestation verify oci://ghcr.io/h8d13/caesar:latest --owner h8d13`

```shell
mkdir caesar && cd caesar
curl -fsSLO https://raw.githubusercontent.com/h8d13/caesar/master/docker-compose.yaml
```

**From source** (builds `Dockerfile.prod` locally through `./up.sh`):

```shell
git clone --depth 1 https://github.com/h8d13/caesar
cd caesar
```

---

## vCPUs depending on VPS

Docker uses ranges for mediasoup workers. On a cheap 4vCPUs server:
```yaml
    ports:
      - "40000-40002:40000-40002/tcp"
      - "40000-40002:40000-40002/udp"
    environment:
      CAESAR_PORT: "4991"
      CAESAR_WEBRTC_WORKERS: "3"
```

> Note: I left one vCPU but you could also try with 4 in config above.
> Adapt these ports according to number of CPUs (your hardware becomes the limit) if you modified [docker-compose.yaml](https://github.com/h8d13/caesar/blob/master/docker-compose.yaml)

See also [net-buffers](https://github.com/h8d13/caesar/blob/master/scripts/net-buffers.sh) helper. This increases memory for media-soup in case you plan to run multiple screen-share/webcams at the same time.

---

## Domains

Caddy runs `caddy reverse-proxy` straight from
[docker-compose.yaml](https://github.com/h8d13/caesar/blob/master/docker-compose.yaml):
one site, `CAESAR_SITE` to `caesar:CAESAR_PORT`, automatic HTTPS, no config file.
Anything beyond that: [Custom Caddyfile](#custom-caddyfile).

For further config refer to Caddy documentation: https://caddyserver.com/docs/

If you have a domain + a VPS, you can point to it by adding a A record:

```
www IN A XX.XX.XX.XXX
@ IN A XX.XX.XX.XXX
```

`CAESAR_SITE` is one canonical host, not a list: it is also the WebAuthn RP ID
(hardware 2FA / passkeys are bound to it), so the server refuses to boot on a
value containing a space or a comma. Serve the `www` record with its own
redirect block in a [Custom Caddyfile](#custom-caddyfile):

```Caddyfile
example.com {
	reverse_proxy caesar:4991
}

www.example.com {
	redir https://example.com{uri} 301
}
```

Both records then work, certs are issued for both, and the RP ID stays
`example.com`. Skip the `www` A record if you don't want the alias.

## Wiring up to Caesar

> Or edit it `.env` with editor of your choice.

```shell
echo 'CAESAR_SITE=sub.example.com' >> .env
```
> This is sourced automatically by docker-compose and ignored in `.gitignore`. 

It can be domains, IPs directly, Tailscale nodes, whatever. One host, no port:
the port belongs to Caddy, which publishes 80/443 (`host:port` only works for
the `prod-dev` profile on `:8443`).

Both containers read it, for different reasons: Caddy as the site address (cert
name + which `Host` it answers), the server as the WebAuthn RP ID and expected
origin.

> Full env var reference: [Configuration](./Configuration).

## Custom Caddyfile

Needed for aliases (`www`), [extra instances](./Multi‐instances) or
[on-demand TLS](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile.example).
Two files at the root, both gitignored so `git pull` never conflicts:

`caddy/Caddyfile`, e.g. the `www` example above. The primary site must match
`CAESAR_SITE` and proxy to `caesar:<CAESAR_PORT>`.

`docker-compose.override.yaml`, auto-loaded by `docker compose` and
`podman-compose`:

```yaml
services:
  caddy:
    command: caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
    volumes:
      - ./caddy/Caddyfile:/etc/caddy/Caddyfile:ro
```

Volumes merge with the base file, certs in `caddy_data` stay. Apply with
`docker compose --profile prod up -d caddy`. Later edits reload live:
`docker compose --profile prod exec caddy caddy reload --config /etc/caddy/Caddyfile`.

## Starting the container

Once this is done you can simply run:

- Prebuilt: `docker compose --profile prod pull && docker compose --profile prod up -d`
- From source: `./up.sh` (builds, tags the result as `ghcr.io/h8d13/caesar:latest` locally)

This runs the prod variant on port `443`. Access at: `https://yourdomain.ext` or with `www` depending on how you set it up.

Then `docker logs caesar` on first run will give you a unique one-time use UUID.

Login through the main entry page: First user is always allowed without an invite.

Go to DevTools > Console: `useToken("UUID")` this sets you as the server owner.

# Keeping it updated

- Prebuilt: `docker compose --profile prod pull && docker compose --profile prod up -d`
  (pin a release instead of `latest` by setting `image:` on the `caesar` service)
- From source: `./up.sh --pull` (add `--clean` for a cold rebuild)
> Optionally remove the previous docker cache `docker system prune`