Step by step, deploy your own servers.

It is very simple really:

Prerequisites: 

```shell
git bash docker-compose
```

This can be installed on any linux server.

> You can also achieve this with [rootless-docker](https://docs.docker.com/engine/security/rootless/) or `podman` equivalents.

Recommended: install `ufw` and disable your VPS provider built-in firewall. Reason being that a lot of cheap VPS providers do not support HTTP/3. 

Make sure no services are running on the following:
```shell
ufw enable
ufw allow 443 # enable tcp/udp on https default port
ufw allow 80/tcp # needed for caddy 
ufw allow 4000 # enable tcp/udp for mediasoup
ufw deny incoming
ufw reload
```
> Adapt these ports if you modified [docker-compose.yaml](https://github.com/h8d13/caesar/blob/master/docker-compose.yaml)

