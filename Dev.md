## Setting up dev

Main command: `./dev.sh` runs Vite (client) and `tsx watch` (server) directly, no pnpm wrapper.

Migration from `bun` to `pnpm` was done for two reasons: 
- Allows better handling of deps/conf files. 
- Package manager `bun` was segfaulting/sigill during dev.

Main command: `./dev.sh`

---

All your host needs is `pnpm` and `nodejs` installed. (I assume linux. But you can just use docker on Winslows/MacOS)

On first launch it will download `mediasoup` release from github so that you do not need to build it manually.

We also have the same setup inside docker through `caesar-dev` profile. 