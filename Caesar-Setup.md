Step by step, deploy your own servers.

It is very simple really:

# Prerequisites: 

```shell
git bash docker-compose
```

This can be installed on any linux server.

> You can also achieve this with [rootless-docker](https://docs.docker.com/engine/security/rootless/) or `podman` equivalents.

## Firewall 

Recommended: install `ufw` and disable your VPS provider built-in firewall. Reason being that a lot of cheap VPS providers do not support HTTP/3-Quic protocol. 

Setting up the firewall locally:

```shell
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp # SSH adjust if you moved sshd off 22
ufw allow 443 # caddy: https (tcp) + http/3 (udp)
ufw allow 80/tcp # caddy ACME http-01 + http->https redirect
ufw allow 40000 # enable tcp/udp for mediasoup
ufw enable && ufw status
```

The catch is to not expose the `CAESAR_PORT: "4991"` as this is our reverse proxy through `caddy`.

You can test this by `curl -v` this port directly, it should hang at Trying...

> Note: `docker` publishes ports through its own `iptables` chain that bypasses `ufw`. So ufw protects against accidental host listeners, not against the ports compose publishes. The real surface is `docker-compose.yaml` `ports:` blocks.

--

## vCPUs depending on VPS

Docker uses ranges for mediasoup workers. On a cheap 4vCPUs server:
```yaml
    ports:
      - "40000-40003:40000-40003/tcp"
      - "40000-40003:40000-40003/udp"
    environment:
      CAESAR_PORT: "4991"
      CAESAR_WEBRTC_WORKERS: "4"
```

> Adapt these ports according to number of CPUs (your hardware becomes the limit) if you modified [docker-compose.yaml](https://github.com/h8d13/caesar/blob/master/docker-compose.yaml)

See also [net-buffers](https://github.com/h8d13/caesar/blob/master/net-buffers.sh) helper. This increases memory for media-soup in case you plan to run multiple screen-share/webcams at the same time.

---

## Domains

Caddy: [caddy/Caddyfile](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile)

This file can be edited to work with domains, IPs directly, Tailscale nodes, whatever. 

> If you do not want a domain or have something running main domain. Can also use `tls internal` altho that will give you a browser warning and port `8443` for example. Example here [caddy/Caddyfile](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile.prod-dev)

If you have a domain + a VPS, you can point to it by adding a A record:

```
www IN A XX.XX.XX.XXX
@ IN A XX.XX.XX.XXX
```

You can also setup a wildcard to intercept subdomains (say you want to host several instances): `foo.bar.com` and `baz.quux.com`

```
* IN A XX.XX.XX.XXX
```
For each extra community, add a service to `docker-compose.yaml` with its own data volume and `CAESAR_WEBRTC_PORT` (e.g. 40001), publish that port in compose, allow it in ufw/iptables. Mostly one copy-paste.

Now to wire it up to Caesar simply: 

```shell
echo 'CAESAR_DOMAIN=sub.example.com' >> .env
```

> This is sourced automatically by docker-compose. 

---
