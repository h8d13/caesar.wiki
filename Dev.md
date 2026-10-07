## Setting up dev

Main command: `./dev.sh` runs Vite (client) and `tsx watch` (server) directly, no `pnpm` wrapper.

Migration from `bun` to `pnpm` was done for two reasons: 
- Allows better handling of deps/conf files. 
- Package manager `bun` was segfaulting/sigill during dev.

Main command: `./dev.sh` and `useToken("dev")` in DevTools Console.

To nuke local dev data: `rm -rf ./apps/server/data/` 
 
---

## Requirements

All your host needs is `pnpm` and `nodejs` installed. (I assume linux. But you can just use docker on Winslows/MacOS)

On first launch it will download `mediasoup` release from [mediasoup-github](https://github.com/versatica/mediasoup) so that you do not need to build it manually.

We also have the same setup inside docker through `caesar-dev` profile. 

---

## Prod-dev testing

Docker has a variant for `tls internal` on `8443` in case you have another site on `443` and want to test prod build:

> Self-signed cert from Caddy's local CA, so https://localhost:8443 works without DNS or a public CA. Can also go to DevTools look out for `alt-svc` to say h3 (HTTP3 working).

`./up.sh --prod-dev`

**Trust the local CA once.** Clicking through the warning loads pages, but
service workers (`sw.js`, push) refuse untrusted certs:
`SecurityError: Failed to register a ServiceWorker ... SSL certificate error`.
The CA lives in its own volume, so it survives restarts and the per-run data
wipe:

```shell
podman cp caesar-caddy-prod-dev:/data/caddy/pki/authorities/local/root.crt caddy-prod-dev-root.crt
sudo trust anchor --store caddy-prod-dev-root.crt # p11-kit (Arch, Fedora)
```

Restart the browser after. `docker` works the same as `podman` here. Undo with
`sudo trust anchor --remove caddy-prod-dev-root.crt`; removing the volume
(`down -v`) creates a new CA that needs trusting again.

**Data** lives in the `caesar-prod-dev-data` named volume. Its ownership is
copied from the image (uid 1000), so rootless podman needs no chown. Podman
equivalent of `./up.sh --prod-dev`:

```shell
P="podman-compose -p caesar-prod-dev --profile prod-dev"
$P down && podman volume rm -f caesar-prod-dev-data
$P build && $P up
```

Poke at the data: `podman volume inspect caesar-prod-dev-data` for the path,
`podman unshare ls -la <path>` to list it as the container sees it.

---

## Stack

[tRPC](https://trpc.io/)
[Mediasoup](https://mediasoup.org/)
[Drizzle ORM](https://orm.drizzle.team/)
[React](https://react.dev/)
[Radix UI](https://www.radix-ui.com/)
[ShadCN UI](https://ui.shadcn.com/)
[Tailwind CSS](https://tailwindcss.com/)

---

## Pre-commit

Useful to run `prettier` on commit [.pre-commit-config.yaml](https://github.com/h8d13/caesar/blob/master/.pre-commit-config.yaml)

