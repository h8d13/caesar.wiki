Which ports Caesar needs open, which firewall actually covers them, and how
to protect the voice/video ports. Part of the [Guide](./Guide) setup
walk-through.

## Ports to open

What has to be reachable from the internet:

| port | proto | for |
|---|---|---|
| 22 | tcp | SSH (adjust if you moved sshd) |
| 80 | tcp | caddy: ACME http-01 + http->https redirect |
| 443 | tcp + udp | caddy: https, and HTTP/3 (QUIC) on udp |
| 40000-40002 | tcp + udp | voice/video, one port per mediasoup worker (`CAESAR_WEBRTC_WORKERS`, default 3) |

Keep your VPS provider's firewall and open exactly those. Many cheap providers
cannot allow UDP 443 (HTTP/3) or a UDP range (voice): only then disable it,
and read the note below first.

Then `ufw` on the host:

```shell
ufw default deny incoming
ufw default allow outgoing
ufw allow 22/tcp # SSH adjust if you moved sshd off 22
ufw allow 443 # caddy: https (tcp) + http/3 (udp)
ufw allow 80/tcp # caddy ACME http-01 + http->https redirect
ufw allow 40000:40002/tcp # voice, widen with CAESAR_WEBRTC_WORKERS
ufw allow 40000:40002/udp
ufw enable && ufw status
```

> [!NOTE]
> Which firewall covers the published ports depends on the engine.
>
> - Rootful `docker` (the default install) publishes ports through its own `iptables` chain, evaluated before `ufw`. `ufw` only covers what runs on the host itself (sshd, accidental listeners). Without a provider firewall, the `ports:` blocks of `docker-compose.yaml` alone decide what is public: 80, 443 and the voice range. Any port you add there is public, whatever `ufw status` says.
> - Rootless `podman` (and rootless docker) publish through a userspace forwarder (regular host sockets), so `ufw` applies: without the two voice rules above, calls do not connect.

Do not expose `CAESAR_PORT` (`4991`): only `caddy` reaches it, inside the compose network.

To test, `curl -v` that port from another machine: it should hang at `Trying...` or be refused. That is because `4991` is in no `ports:` block, not because of `ufw`.

You can also do the same with any firewall equivalent: `firewalld` ...

---

## Media ports

The voice range is the one thing Caddy is not in front of: WebRTC media
cannot be reverse-proxied, so `40000-40002` reach the server directly.

- **UDP**: packets that do not belong to a call are dropped one by one,
  nothing is kept per sender.
- **TCP** (same ports, the fallback for networks that block UDP): every
  connection is held by the server, so a flood of connections that are
  opened and left idle ties up memory and file descriptors.

Pick one:

**Turn TCP off**, if your users do not need the fallback (it only matters
on networks that block outgoing UDP: some offices, hotels, VPNs):

```shell
# .env
CAESAR_WEBRTC_TCP=false
```

Then `docker compose up -d`. The server binds no TCP socket on the media
ports. You can also remove the `40000-40002/tcp` line from
`docker-compose.yaml` and the `ufw allow 40000:40002/tcp` rule.

**Keep TCP and limit new connections per source** with `nftables`. `ufw
limit` is not enough: with rootful Docker, published ports never reach `ufw`
(note above). The table below is its own table, hooked before Docker's port
forwarding, so it applies under any engine and is left alone by `ufw` and
Docker reloads.

`/etc/caesar-media.nft` (adjust `40000-40002` to your published range):

```
#!/usr/sbin/nft -f
# Caesar: per-source limit on new TCP connections to the media ports.

table inet caesar_media
delete table inet caesar_media

table inet caesar_media {
	set new4 {
		type ipv4_addr
		flags dynamic,timeout
		timeout 1m
		size 65536
	}

	# IPv6 is counted per /64: one host usually owns a whole one
	set new6 {
		type ipv6_addr
		flags dynamic,timeout
		timeout 1m
		size 65536
	}

	chain prerouting {
		type filter hook prerouting priority raw; policy accept;

		tcp dport 40000-40002 tcp flags syn / fin,syn,rst,ack add @new4 { ip saddr limit rate over 30/minute burst 30 packets } drop
		tcp dport 40000-40002 tcp flags syn / fin,syn,rst,ack add @new6 { ip6 saddr and ffff:ffff:ffff:ffff:: limit rate over 30/minute burst 30 packets } drop
	}
}
```

Load it now, and at boot with `/etc/systemd/system/caesar-media-limit.service`:

```ini
[Unit]
Description=Caesar media ports: per-source TCP connection limit
Wants=network-pre.target
Before=network-pre.target

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/sbin/nft -f /etc/caesar-media.nft
ExecStop=/usr/sbin/nft delete table inet caesar_media

[Install]
WantedBy=multi-user.target
```

```shell
systemctl daemon-reload && systemctl enable --now caesar-media-limit
nft list table inet caesar_media
```

Do not put it in `/etc/nftables.conf`: on Debian/Ubuntu that file starts
with `flush ruleset`, which wipes Docker's and `ufw`'s rules when loaded.

A voice join over TCP opens 2 connections (send + receive), so 30 per
minute leaves room for several people behind one address; raise it for a
large shared network. `nft list set inet caesar_media new4` shows the
sources being counted. This bounds how fast one address opens connections,
not a flood spread over many addresses: for that, turn TCP off.
