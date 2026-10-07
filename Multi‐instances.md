## Subdomain wildcard

Set up a wildcard DNS record so subdomains like `foo.bar.com` and `baz.bar.com` all point to the same server:

```
* IN A XX.XX.XX.XXX
```

---

## Adding an instance

Each instance needs its own port range (one port per mediasoup worker), its own data directory, and a Caddy site block.
Site blocks mean a [Custom Caddyfile](./Home#custom-caddyfile): set that up first.

**1. Add the service to `docker-compose.override.yaml`**

Same gitignored file as the Caddy override, under its `services:`.

Copy the `caesar` prod block. Change the container name, bump the port range, and set `CAESAR_WEBRTC_PORT` to match the new base port:

```yaml
  caesar-foo:
    image: ghcr.io/h8d13/caesar:latest # from source: `up.sh` tags its build as this
    container_name: caesar-foo
    restart: unless-stopped
    stop_grace_period: 2s
    profiles: ["prod"]
    ports:
      - "40004-40007:40004-40007/tcp"
      - "40004-40007:40004-40007/udp"
    environment:
      CAESAR_PORT: "4991"
      CAESAR_SITE: "foo.example.com"
      CAESAR_WEBRTC_PORT: "40004"
      CAESAR_WEBRTC_WORKERS: "4"
    volumes:
      - ./data-foo:/home/node/.config/caesar
```

Port math: primary uses `40000-40003` (4 workers), next instance starts at `40004`, then `40008`, etc. `CAESAR_WEBRTC_PORT` must match the base of the published range.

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
docker compose --profile prod up -d caesar-foo
```

This starts only the new container. Existing instances keep running.

**4. Reload Caddy**

```shell
docker compose --profile prod exec caddy caddy reload --config /etc/caddy/Caddyfile
```

No downtime. Caddy picks up the new site block live.

---

## Handling unknown subdomains

[Multi-domain redirect](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile.example)
