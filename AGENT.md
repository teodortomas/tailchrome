# AGENT.md — read me first (fork-local)

This repository is a **personal fork** of [`dantraynor/tailchrome`](https://github.com/dantraynor/tailchrome)
used for one purpose: run Tailchrome's native helper with a **newer Tailscale library**
than upstream pins in `host/go.mod`.

- `upstream` = `dantraynor/tailchrome` (never push there; PRs there need an issue first).
- `origin` = `teodortomas/tailchrome` (this fork, safe to push).
- Working branch: **`chore/tailscale-bump`** = upstream `main` + the current
  `tailscale.com` pin bump + this documentation. The branch name is version-agnostic;
  the pin inside it moves.
- Current pin: `tailscale.com v1.106.6` (newest **stable** release at 2026-12-15), `go 1.27.5`,
  helper code from upstream `v0.2.1` (`e757948`).
- **Keep the helper in step with the store extension.** The browser updates the extension on its
  own: on 2026-12-17 Edge jumped 0.1.15 -> 0.2.1 while the helper was still built from the
  v0.1.16-prep code, and exit-node routing silently died (LAN via subnet router worked, internet
  did not). Before any bump check
  `%LOCALAPPDATA%\Microsoft\Edge\User Data\Default\Extensions\bhfeceecialgilpedkoflminjgcjljll\`
  (and the Chrome/other Chromium equivalents) — if the installed version is newer than the
  branch's code base, rebase onto the matching upstream tag first.
- **Upstream now maintains this migration itself**: PR #213 (`v1.106.5`, 2026-12-11) removed
  the obsolete netmap API usage upstream. The port this fork originally carried (v1.104.7,
  2026-12-01) is retired — the branch sits on `upstream/main` and only bumps the pin.

## The 60-second version

Upstream's old pin (`tailscale.com v1.103.0-pre.0.20260819151608`) could not be bumped to
any v1.104+ release: upstream Tailscale had deleted `ipn.Notify.NetMap` and
`ipn.NotifyInitialNetMap` from the IPN bus. This fork carried the port to the replacement
API (`Notify.InitialStatus` + `LocalClient.Status()`/`DNSConfig()`/`PeerByID()`, with a
`*netmap.NetworkMap` synthesised from the LocalAPI status) from 2026-12-01 until upstream
landed its own migration (#213). **Since 2026-12-11 the fork adds nothing but the pin
bump** — everything below is history plus the deployment playbook.

Read **[docs/agent-notes/tailscale-bump.md](docs/agent-notes/tailscale-bump.md)** for the
full playbook: what changed line by line, how to verify, how to bump again, and the
pitfalls that already cost time once (registrations that move, Windows firewall prompts,
missing gcc for `-race`).

## Build + install (Windows, per-user, no admin)

```bash
cd host && mkdir -p out
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath \
  -ldflags "-X main.version=v0.1.15+ts1.106.6 -X tailscale.com/version.shortStamp=1.106.6 -X tailscale.com/version.longStamp=1.106.6" \
  -o out/tailscale-browser-ext.exe .
CGO_ENABLED=0 go vet ./... && CGO_ENABLED=0 go test ./...
```

Then replace **the file the native-messaging manifest names** (read it — it is not always
`installer\`) and restart the browser:

```
reg query "HKCU\Software\Microsoft\Edge\NativeMessagingHosts\com.tailscale.browserext.chrome"
```

Keep a `*.backup.exe` next to it. Never run `init` against a test build unless you want a
new Tailscale device registration in the tailnet.
