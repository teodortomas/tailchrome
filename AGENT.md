# AGENT.md — read me first (fork-local)

This repository is a **personal fork** of [`dantraynor/tailchrome`](https://github.com/dantraynor/tailchrome)
used for one purpose: run Tailchrome's native helper with a **newer Tailscale library**
than upstream pins in `host/go.mod`.

- `upstream` = `dantraynor/tailchrome` (never push there; PRs there need an issue first).
- `origin` = `teodortomas/tailchrome` (this fork, safe to push).
- Working branch: **`chore/tailscale-bump`** = upstream `main` + the port of the
  removed IPN-bus netmap API + this documentation. The branch name is version-agnostic;
  the pin inside it moves.
- Current pin: `tailscale.com v1.106.4` (newest **stable** release at 2026-12-07), `go 1.27.4`.

## The 60-second version

Upstream pins `tailscale.com v1.103.0-pre.0.20260819151608`. Bumping it to any v1.104+
release fails to compile because upstream Tailscale deleted `ipn.Notify.NetMap` and
`ipn.NotifyInitialNetMap`. `host/status.go` was ported to the replacement API
(`Notify.InitialStatus` + `LocalClient.Status()`/`DNSConfig()`/`PeerByID()`) so that the
helper keeps working **without touching the browser extension or the JSON protocol**.
Everything else in `host/` (DNS routing, proxy policy, exit DNS) is unchanged and still
consumes a `*netmap.NetworkMap`, which is now synthesised from the LocalAPI status.

Read **[docs/agent-notes/tailscale-bump.md](docs/agent-notes/tailscale-bump.md)** for the
full playbook: what changed line by line, how to verify, how to bump again, and the
pitfalls that already cost time once (registrations that move, Windows firewall prompts,
missing gcc for `-race`).

## Build + install (Windows, per-user, no admin)

```bash
cd host && mkdir -p out
CGO_ENABLED=0 GOOS=windows GOARCH=amd64 go build -trimpath \
  -ldflags "-X main.version=v0.1.15+ts1.106.4 -X tailscale.com/version.shortStamp=1.106.4 -X tailscale.com/version.longStamp=1.106.4" \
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
