# AGENTS.md

This is a StartOS service-package repository — it builds a `.s9pk` for StartOS.

Develop it inside a StartOS packaging workspace created by `start-cli s9pk init-workspace`,
which provides the packaging guide and agent context one level up. If you're reading this in a
bare clone with no workspace, the full guide is at <https://docs.start9.com/packaging>.

## This repo

- **Don't grow the `Dockerfile` to get a helper script in.** It exists only to strip the emSign roots from the JVM's `cacerts`; package logic goes in `startos/`; read the image's `entrypoint.sh` and `api_app.conf` (`UPDATING.md` has the commands) rather than assuming what it does.
- **Don't add an interface to `startos/interfaces.ts`, and don't re-encode the pairing blob to get one.** Bisq Connect takes its endpoint from inside the pairing code, so an interface is a second live path to the API that nothing dials, and re-encoding reimplements `PairingQrCodeFormat` out of tree.
- **Keep the stale-pairing-code delete inside the daemon's `exec`, not in a oneshot.** The restart loop re-runs only the daemon command, so a oneshot would leave a spent code on disk after a crash-restart; it is also why the entrypoint path is spelled out instead of `sdk.useEntrypoint()`.
