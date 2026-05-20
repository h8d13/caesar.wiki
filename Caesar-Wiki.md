Step by step, deploy your own servers.

It is very simple really:

Prerequisites: 

```shell
git bash docker-compose
```

This can be installed on any linux server.

> You can also achieve this with [rootless-docker](https://docs.docker.com/engine/security/rootless/) or `podman` equivalents.

Recommended: install `ufw` and disable your VPS provider built-in firewall. Reason being that a lot of cheap VPS providers do not support HTTP/3-Quic protocol. 

Make sure no services are running on the following:
```shell
ufw enable
ufw allow 443 # enable tcp/udp on https default port
ufw allow 80/tcp # needed for caddy 
ufw allow 40000 # enable tcp/udp for mediasoup
ufw default deny incoming
ufw default allow outgoing
ufw reload
```
> Adapt these ports if you modified [docker-compose.yaml](https://github.com/h8d13/caesar/blob/master/docker-compose.yaml)

The catch is to not expose the `CAESAR_PORT: "4991"` as this is our reverse proxy through Caddy.
You can test this by `curl -v` this port directly, it should hang at Trying...

---

Caddy: [caddy/Caddyfile](https://github.com/h8d13/caesar/blob/master/caddy/Caddyfile)

This file can be edited to work with domains, IPs directly, Tailscale nodes, whatever. 

If you have a domain + a VPS, you can point to it by adding a A record:

```
www IN A XX.XX.XX.XXX
@ IN A XX.XX.XX.XXX
```

You can also setup a wildcard to intercept subdomains (say you want to host several instances): 

```
* IN A XX.XX.XX.XXX
```
For each extra community, add a service to `docker-compose.yaml` with its own data volume and `CAESAR_WEBRTC_PORT` (e.g. 40001), publish that port in compose, allow it in ufw/iptables, then add a `subdomain.example.com` or top level domain `reverse_proxy caesar-beta:4991` block in the `Caddyfile`.



