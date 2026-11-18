Domains, DNS records and Caddy config. Part of the [Guide](./Guide) setup
walk-through.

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

> Full env var reference: [Configuration](./Configuration).

## Custom Caddyfile

Needed for aliases (`www`), [extra instances](./Multi‐instances) or
[on-demand TLS](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile.example).
Two files next to `docker-compose.yaml` (gitignored if you run from a clone):

Can also use `tls internal` for quick tests.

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
`docker compose up -d caddy`. Later edits reload live:
`docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile`.
