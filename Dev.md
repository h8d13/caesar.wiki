## Setting up dev

Hot-reload via [dev.sh](.../dev.sh) runs `pnpm dev` in `apps/client` (Vite) and `apps/server` (tsx watch).

Migration from `bun` to `pnpm` was done for two reasons: 
- Allows better handling of deps/conf files. 
- Package manager `bun` was segfaulting/sigill during dev.

Main command: `./dev.sh`

---

All your host needs is `pnpm` and `nodejs` installed. 

On first launch it will download `mediasoup` release from github so that you do not need to build it manually.

We also have the same setup inside docker through `caesar-dev` profile. 