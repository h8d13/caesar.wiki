## Subdomain wildcard

Set up a wildcard DNS record so subdomains like `foo.bar.com` and `baz.bar.com` all point to the same server:

```
* IN A XX.XX.XX.XXX
```

---

## Adding an instance

Each instance needs its own port range (one port per mediasoup worker), its own data directory, and a Caddy site block.

**1. Add the service to `docker-compose.yaml`**

Copy the `caesar` prod block. Change the container name, bump the port range, and set `CAESAR_WEBRTC_PORT` to match the new base port:

```yaml
  caesar-foo:
    build:
      context: .
      dockerfile: Dockerfile.prod
      args:
        CAESAR_BUILD_VERSION: ${CAESAR_BUILD_VERSION:-}
    container_name: caesar-foo
    restart: unless-stopped
    stop_grace_period: 2s
    profiles: ["prod"]
    ports:
      - "40004-40007:40004-40007/tcp"
      - "40004-40007:40004-40007/udp"
    environment:
      CAESAR_PORT: "4991"
      CAESAR_WEBRTC_PORT: "40004"
      CAESAR_WEBRTC_WORKERS: "4"
    volumes:
      - ./data-foo:/home/node/.config/caesar
```

Port math: primary uses `40000-40003` (4 workers), next instance starts at `40004`, then `40008`, etc. `CAESAR_WEBRTC_PORT` must match the base of the published range.

**2. Add a Caddy site block**

Append to `caddy/Caddyfile`:

```
foo.example.com {
    reverse_proxy caesar-foo:4991
}
```

Caddy handles TLS automatically. No other Caddy config needed.

**3. Start the new instance**

```shell
docker compose --profile prod up -d --build caesar-foo
```

This builds and starts only the new container. Existing instances keep running.

**4. Reload Caddy**

```shell
docker compose --profile prod exec caddy caddy reload --config /etc/caddy/Caddyfile
```

No downtime. Caddy picks up the new site block live.

---

## Handling unknown subdomains

Add a catch-all after your instance blocks. Caddy matches specific blocks first, so existing instances are unaffected.

```
*.example.com {
    redir https://example.com 301
}
```
