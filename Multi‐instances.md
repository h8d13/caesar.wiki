## Subdomain wildcard

Optional. A wildcard DNS record makes subdomains like `foo.bar.com` and `baz.bar.com` all point to the same server:

```
* IN A XX.XX.XX.XXX
```

It only saves you one DNS record per instance; plain `foo IN A ...` records work the same. With the wildcard every possible label resolves to your server, so never pair it with a Caddy rule that issues certificates for any `*.bar.com` name: list the names you serve (site blocks as below, or the enumerated `ask` check of on-demand TLS, see [Handling unknown subdomains](#handling-unknown-subdomains)).

---

## Adding an instance

Each instance needs its own port range (one port per mediasoup worker), its own data directory, and a Caddy site block.
Site blocks mean a [Custom Caddyfile](./Guide#custom-caddyfile): set that up first.

**1. Add the service to `docker-compose.override.yaml`**

Same file as the Caddy override: the service under `services:`, its data
volume under a top-level `volumes:`.

Copy the `caesar` prod block. Change the container name, bump the port range, and set `CAESAR_WEBRTC_PORT` to match the new base port:

```yaml
  caesar-foo:
    image: ghcr.io/h8d13/caesar:${CAESAR_IMAGE_TAG:-edge}
    container_name: caesar-foo
    restart: unless-stopped
    stop_grace_period: 2s
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    mem_limit: 2g
    pids_limit: 512
    ports:
      - "40004-40007:40004-40007/tcp"
      - "40004-40007:40004-40007/udp"
    environment:
      CAESAR_PORT: "4991"
      CAESAR_SITE: "foo.example.com"
      CAESAR_WEBRTC_PORT: "40004"
      CAESAR_WEBRTC_WORKERS: "4"
    volumes:
      - caesar_foo_data:/home/node/.config/caesar

volumes:
  caesar_foo_data:
```

Port math: primary uses `40000-40002` (3 workers by default), next instance starts at `40004` (room to grow the primary to 4), then `40008`, etc. `CAESAR_WEBRTC_PORT` must match the base of the published range.

`CAESAR_SITE` is per instance and must match the hostname its Caddy block serves. It is the WebAuthn RP ID: leave it out and the extra instance falls back to `localhost`, so hardware 2FA / passkeys fail there while password login still works. Don't reuse the root `.env` value here, that one belongs to the primary.

**2. Add a Caddy site block**

Append to `caddy/Caddyfile`, next to the primary's block:

```Caddyfile
example.com {
    reverse_proxy caesar:4991
}

foo.example.com {
    reverse_proxy caesar-foo:4991
}
```

Caddy handles TLS automatically. No other Caddy config needed. The `4991` here is each instance's `CAESAR_PORT`, so change both together (a Caddyfile is not wired to `CAESAR_PORT`).

**3. Start the new instance**

```shell
docker compose up -d caesar-foo
```

This starts only the new container. Existing instances keep running.

**4. Reload Caddy**

```shell
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

No downtime. Caddy picks up the new site block live.

---

## Handling unknown subdomains

[Multi-domain redirect](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile.example):
on-demand TLS for alias names that redirect to the main host. Its `ask` check
lists the allowed names one by one. Keep it that way: a check that accepts any
`*.example.com` label, together with the wildcard record above, lets anyone
make your server order an unlimited number of certificates (one per random
label) until the CA rate-limits your domain.
