# Tailscale bump playbook (fork-local)

Everything learned while bumping Tailchrome's native helper from the pinned
`tailscale.com v1.103.0-pre.0.20260819151608` to **v1.104.7** (2026-12-01), **v1.106.4**
(2026-12-07) and **v1.106.6** (2026-12-15). Facts below were verified with commands shown
in this file; re-verify numbers, they drift.

**Status:** upstream landed its own migration in PR #213 (v1.106.5, 2026-12-11), so the
fork's own port (retired, dropped from the branch when it was rebased) is history only —
sections 2–3 document it because it is the same design upstream converged on. Since #213
a bump is `go get` + `go mod tidy` unless upstream Tailscale breaks something new; §9
records what each bump actually needed.

Branch layout: `chore/tailscale-bump` = `upstream/main` + the pin bump + this doc.
The branch name is version-agnostic — the pin inside moves. `origin` is the fork,
`upstream` is `dantraynor/tailchrome`.

## 1. Which version to target

```bash
curl -s https://pkgs.tailscale.com/stable/?mode=json   | head -c 200   # shipped stable
curl -s https://pkgs.tailscale.com/unstable/?mode=json | head -c 200   # unstable track
gh api repos/tailscale/tailscale/releases --jq '.[] | "\(.tag_name) \(.published_at)"' | head
go list -m -versions tailscale.com | tr ' ' '\n' | tail
```

Do not read the Go module version list as "releases": tagged-but-unreleased builds sit
there too. History: 2026-12-01 stable 1.104.7 / unstable 1.107.38 · 2026-12-07 stable
1.106.4 · 2026-12-15 stable **1.106.6** / unstable 1.107.93.

`go-version-file: host/go.mod` in CI means raising the `go` directive is safe — CI installs
the toolchain the module asks for.

## 2. What broke, and why the pin was stuck

Bumping `tailscale.com` to any v1.104+ fails:

```
status.go:48:88:  undefined: ipn.NotifyInitialNetMap
status.go:*:      n.NetMap undefined (type ipn.Notify has no field or method NetMap)
```

Upstream removed the network map from the IPN bus:

- `ab4262680b` — `ipn, ipn/ipnlocal: remove Notify.NetMap, size initial status to subscription`
- `1b0f7b3c6c` — `ipn, ipn/ipnlocal: remove legacy runtime Notify.NetMap emission`

Both landed 2026-09-11. `ObsoleteNotifyInitialNetMap` still exists as a constant but
`ipn.ValidateNotifyWatchOpt` **rejects** the bit at runtime, so it cannot be kept "harmlessly".

Last commit whose tree still compiles with the old code: `e63c413466ac`
(`v1.103.0-pre.0.20260914153409-e63c413466ac`, parent of `1b0f7b3c6c`). Useful as an
emergency fallback, useless as a target: every security fix is newer
(v1.104.2 TLS intermediate distrust, v1.104.4–.5 SSH/Serve + tsnet stalls on lossy
networks, v1.104.6 Windows Modern Standby, v1.104.7 Go 1.27.4).

Find the ceiling for a future bump with:

```bash
gh api "repos/tailscale/tailscale/commits?path=ipn/backend.go&per_page=25" \
  --jq '.[] | "\(.sha[0:10]) \(.commit.author.date) \(.commit.message | split("\n")[0])"'
```

## 3. What the port changed (and what it deliberately did not)

One production file: `host/status.go` (plus test updates, `go.mod`, `go.sum`).
`host/dns.go`, `host/exit_dns.go`, `host/proxy_policy.go`, `host/host.go`, `host/protocol.go`
and the whole extension are untouched — that is the point: the extension talks JSON, and
the helper keeps feeding its existing consumers.

1. **Watch mask** — `ipn.NotifyInitialNetMap` → `ipn.NotifyInitialStatus`.
2. **Staleness trigger** — `netMapChanged = n.InitialStatus != nil || n.SelfChange != nil`;
   the snapshot is rebuilt on initial status, self change, and peer changes (previously the
   runtime netmap itself was the trigger, and that only ever existed on Windows).
3. **`currentNetworkMap`** — no longer opens a watcher. It assembles a
   `*netmap.NetworkMap` from `LocalClient.Status()` (`SelfNode`, `Peers` via
   `nodeViewFromPeerStatus`) plus `LocalClient.DNSConfig()` (`nm.DNS`).
4. **`nodeViewFromPeerStatus`** — rebuilds `tailcfg.Node` identity + routing fields
   (`ID`, `StableID`, `Key`, `Name = DNSName`, `Addresses` from `TailscaleIPs`,
   `AllowedIPs`, `PrimaryRoutes`). Route policy keeps working because
   `peerStatusFromNode` (`ipn/ipnlocal/local.go`) copies `AllowedIPs`/`PrimaryRoutes`
   into `ipnstate.PeerStatus` — verified in the module source, not assumed.
5. **Exit peer enrichment** — the selected exit node is re-fetched with
   `LocalClient.PeerByID()`, because `Status()` carries no `Hostinfo`/`Cap`, and exit DNS
   (`peer.Cap() >= 26`, `Hostinfo().Services()`) plus restricted DNS routes need them.
6. **"no netmap yet"** — `Status().Self == nil || !Self.InNetworkMap` returns `(nil, nil)`
   so a logged-out backend does not wipe cached split-DNS routes. `InNetworkMap` is the
   only available signal here; it is an inference about upstream semantics — keep the
   comment if you touch it.

## 4. Verification that was actually run

```bash
cd host && mkdir -p out
CGO_ENABLED=0 go build -trimpath -ldflags "-X main.version=v0.1.15+ts1.104.7 \
  -X tailscale.com/version.shortStamp=1.104.7 -X tailscale.com/version.longStamp=1.104.7" \
  -o out/tailscale-browser-ext.exe .
CGO_ENABLED=0 go vet ./...
CGO_ENABLED=0 go test -count=1 ./...     # baseline before any edit: ~9 s, also green after
./out/tailscale-browser-ext.exe version  # v0.1.15+ts1.104.7
```

Functional probe without side effects (native messaging = 4-byte LE length + JSON;
`ping` does **not** start tsnet, `init` does and would register a device):

```python
send {"cmd":"ping"}  ->  {"cmd":"procRunning", proxyAuth.version == 1, version: "v0.1.15+ts1.104.7"}
                     ->  {"cmd":"pong"}
```

`proxyAuth.version == 1` is the capability the extension gates on (`helper-incompatible`
fires only without it). The version string mismatch only produces a dismissible notice.

`go test -race` **cannot** be run on this Windows box: `-race requires cgo` and there is no
gcc. CI runs it on Ubuntu (`host-build` job); treat it as unverified until CI or a Linux box
confirms it.

## 5. Known behaviour deltas vs. upstream v0.1.15

- **DNS routes refresh lazily.** `ipn.Notify` has no DNS field and a DNS-only netmap change
  produces no notification, so `dnsRoutes`/`splitDNSDomains` update on session start, self
  change or peer change only. The old code caught these on Windows through runtime netmaps.
  If this matters, hook a snapshot refresh into the extension's keepalive `ping`
  (`KEEPALIVE_INTERVAL_MS`) — cheap, one LocalAPI call per interval. Not implemented.
- VIP service addresses are absent from `SelfNode.Addresses` (`Status.TailscaleIPs` holds
  single-IP addresses only). No consumer depends on them.
- Each snapshot rebuild costs 1–2 extra LocalAPI calls (status + dns-config, + peer-by-id
  when an exit node is selected). Local HTTP, negligible.

## 6. Deploying on Windows (per-user, no admin) — the part that bit once

Two copies exist under `%LOCALAPPDATA%\Tailscale\BrowserExt\`:
`installer\tailscale-browser-ext.exe` and `tailscale-browser-ext.exe` (one level up).
**The helper registers whichever path it ran from**: installing/self-installing from the
root copy rewrites *both* manifests (Chrome and Firefox) to the root path. Replacing only
`installer\` then changes nothing the browser will ever load — symptom: the popup footer and
the admin console's client-version column keep showing the old build while the replaced file
reports the new one.

Correct sequence:

```bash
reg query "HKCU\Software\Microsoft\Edge\NativeMessagingHosts\com.tailscale.browserext.chrome"   # -> manifest json
grep -i '"path"' "$LOCALAPPDATA/Tailscale/BrowserExt/com.tailscale.browserext.chrome.json"      # -> live exe
powershell -NoProfile -Command "Get-CimInstance Win32_Process -Filter \"Name='tailscale-browser-ext.exe'\" | %{ \$_.ProcessId, \$_.ExecutablePath }"
# close the browser, back up, replace THAT file (replace both copies to be safe), restart
```

A running helper keeps serving the old image (the popup reports the *running* process's
version), so kill leftovers before judging the result.

**Windows firewall prompts** come from `tsnet.Server.Start()` (called from the `init`
handler, not at process start) binding a wildcard UDP socket for WireGuard. The
HTTP/SOCKS proxy listens on `127.0.0.1:0` and never triggers a prompt, so a `ping`-only
smoke test is silent. Rules are profile-scoped (`Dir=In`, `Action=Block`, `Profile=Public`
is what a cancelled prompt leaves behind), so a network-profile change can re-prompt even
for an unchanged binary. Without admin you cannot add an allow rule — cancelling is
harmless: loopback is not filtered and losing inbound UDP only disables direct p2p
(traffic relays over DERP). Replacing the file at the manifest's path reuses the rules.

## 7. Bumping again (recipe)

1. Read the stable channel (§1). Never target `-pre`/unreleased tags.
2. `cd host && go get tailscale.com@vX.Y.Z && go mod tidy && go build ./...`
3. If it compiles, run `go vet ./...` **before** trusting it — `go build` never compiles
   `_test.go` files, so a test-only API break stays invisible until CI (v1.106.4 changed
   `resolver.Query` to return `*resolver.Response` instead of `[]byte`, and only the tests
   noticed). Then `go test ./...`, build with the version stamps, deploy (§4, §6).
4. If symbols are gone, repeat §2: find the removal commit, read the tombstone comments in
   `$(go env GOMODCACHE)/tailscale.com@vX.Y.Z`, port the call sites, keep the JSON protocol
   and the extension frozen, re-run baseline-vs-after tests.
5. `git diff --check`, then commit on a branch in this fork: `chore(host): bump tailscale.com
   to vX.Y.Z …`. Do not force-push `main`; keep the port in a branch so the next bump is a
   rebase onto a fresh `upstream/main`.

## 8. Why this is not an upstream PR (yet)

Kept here on purpose, but a PR is close. Gaps a reviewer would raise:

- `docs/DOCUMENTATION.md` still describes the watcher as monitoring "netmap"
  (lines ~102 and ~396) — must be updated.
- The DNS-freshness delta (§5) is a real regression vs. the old Windows behaviour; either
  fix it or argue for it explicitly.
- `go test -race` (CI, Ubuntu) has never run against this port.
- The synthesis approach resurrects `*netmap.NetworkMap`, which upstream removed on purpose;
  their own consumers migrated to `Status()`/`PeerByID()`. Expect a design discussion —
  `docs/CONTRIBUTING.md` asks for an issue **before** a PR.
- No manual smoke on a real tailnet (login, exit node, subnet routing, split DNS, Taildrop).

## 9. Bump log

| date | target | production code | tests |
| --- | --- | --- | --- |
| 2026-12-01 | `tailscale.com v1.104.7` (stable) | port of the removed IPN netmap API in `host/status.go` (initial status + `Status()`/`DNSConfig()`/`PeerByID`, synthesised `*netmap.NetworkMap`) | fake LocalAPI drives `/localapi/v0/status` + `/dns-config`; `tailcfg.DERPMap.Regions` became `map[tailcfg.DERPRegionID]*tailcfg.DERPRegion`; missing test-only modules added via `go mod tidy` |
| 2026-12-07 | `tailscale.com v1.106.4` (stable) | **none** — the v1.104.7 port carried over unchanged | `resolver.Query` now returns `*resolver.Response` (wire bytes in `Response.Bs`); `dns_forwarder_test.go` adapted |
| 2026-12-15 | `tailscale.com v1.106.6` (stable) | **none** — branch rebased onto `upstream/main`, which had migrated itself in PR #213 (v1.106.5); the fork's own port commits were dropped | none |
| 2026-12-17 | helper code rebased to upstream `v0.2.1` (`e757948`, go 1.27.5) + `tailscale.com v1.106.6` | store extension auto-updated 0.1.15 -> 0.2.1 at 07:08; the v0.1.16-prep helper broke exit-node routing with it (symptom: subnet-router LAN traffic fine, no internet, no DNS reaching the exit node). Rebase onto the matching upstream release fixes it — no manual edits | none |

**Lesson (2026-12-17): the extension updates itself, the helper does not.** A helper built from
older `main` than the store extension's version is a real failure mode, not just a version
notice: exit-node routing died with extension 0.2.1 + v0.1.16-prep helper. Check the installed
extension version directory before debugging anything else:

```bash
ls "$LOCALAPPDATA/Microsoft/Edge/User Data/Default/Extensions/bhfeceecialgilpedkoflminjgcjljll/"
# Chrome: .../Google/Chrome/User Data/Default/Extensions/<same id>/
```

If it is newer than the branch's code, `git rebase` the branch onto that upstream tag, rebuild,
deploy (§6), then bump the pin on top.

Bumps before 2026-12-15: `go vet` clean, `go test ./...` green, stamped binary answers
`procRunning` (`proxyAuth.version == 1`) + `pong`, deployed to
`%LOCALAPPDATA%\Tailscale\BrowserExt\tailscale-browser-ext.exe` (the path the manifests
name) with a `*.backup.exe` of the previous build kept next to it. The 1.106.6 bump passed
the same checks (vet clean, `ok … 19.593s`).

Note after rebasing: upstream `main` carries v0.1.16 work whose protocol adds opt-in
`PeerRoutePage`/`acceptPeerRoutePages` frames — additive, so a main-based helper still
talks to the store extension 0.1.15; the popup just shows the extra "helper differs" notice.
