# Dashboard Guide

The dashboard at `http://<hub-ip>:8765` is your main interface — and your
client. Screen sharing and terminals run right in the browser.

## Signing in

A **fresh hub** shows a setup screen — create your admin username and password
and you're in. After that, sign in with those credentials; a login lasts 12
hours.

You can also sign in with the **admin token** (printed by the hub on first run,
or in `~/.config/autormm/server.env`) via **🔑 → Use an access token**. That's
the fallback if you forget your password — see
[Installation](Installation#forgot-your-password).

## Install it as an app (PWA)

The dashboard is installable, which is mainly worth doing on a laptop or tablet
where browser chrome eats real estate. In Chrome/Edge use the install icon in
the address bar (or **⋮ → Install**); on iOS Safari use **Share → Add to Home
Screen**.

**This needs a secure context** — `https://…` or `localhost`. Browsers refuse to
install a PWA served over a plain-http LAN address, so if you reach the hub at
`http://10.0.0.5:8765` the option will not appear. Putting the hub behind your
zero-trust overlay or a TLS reverse proxy is what unlocks it; see
[Remote Access](Remote-Access).

Once installed, opening **Remote** behaves differently on purpose: instead of
spawning a browser window with its own toolbars, the viewer takes over the app
window and goes **fullscreen**, so the remote desktop gets the entire screen.
**✕** in the viewer bar returns to the dashboard. The **⛶** button toggles
fullscreen manually and works in an ordinary browser tab too.

Nothing is cached offline: the hub updates itself often, and a cached copy of
the dashboard would strand you on an old build.

## The host grid

Each host is a card showing:

- **Status dot** — green (online) or red (offline).
- **CPU / memory bars** and a CPU **sparkline**.
- **Alert chips** — e.g. `high CPU`, `disk / almost full`, `offline`.
- **Terminal** and **Remote** buttons (enabled when available for that host).

The header shows how many hosts are online and a **⚠ alerts** badge when
something is firing.

## Host detail

**Click a card** to open its detail view:

- **Device info** — IP + MAC address, CPU model and core count, total RAM,
  OS / kernel version, virtualization (e.g. kvm/vmware), and the agent version.
- **Time-series graphs** — CPU, memory, disk, and network over a selectable
  range (1h / 6h / 24h / 7d). Requires the history DB (on by default).
- **Top processes** — by CPU / memory, each with **⟳ restart** (stop and
  relaunch it with the same command line — best-effort; service-managed
  processes are better handled with the service controls) and **✕ force-kill**.
- **Patches** — **Check for updates** (counts available + security updates and
  whether a reboot is pending), **Install updates**, and **Reboot**. Uses
  `apt`/`dnf` on Linux and the built-in Windows Update agent on Windows (no
  extra PowerShell module to install). Windows hosts need the **elevated
  helper** to install — checking works without it. Only **software** updates are
  installed; driver updates are left to whoever is sitting at the machine, since
  a bad remote driver push can strand a host. A Windows install can run for
  30+ minutes; leave the tab open.
- **Service control** — enter a service name and **Start / Stop / Restart**
  (`systemctl` on Linux, `Start/Stop/Restart-Service` on Windows). On Linux
  headless hosts the agent is root, so this just works. On Windows the tray
  agent runs as the logged-in user and can't stop system services — install the
  **elevated helper** (see [Onboarding Hosts](Onboarding-Hosts#windows-elevated-actions-optional))
  and the hub routes these actions to it as SYSTEM. The detail panel shows
  **Admin helper: installed ✓** when it's attached.
- **Software inventory** — click *Load software inventory* to list installed
  packages (dpkg/rpm on Linux, installed programs on Windows, brew on macOS)
  with a filter box.
- **Terminal** and **Remote** buttons for that host.

## Top-bar actions

| Button | What it does |
|--------|--------------|
| **＋ Add host** | Copy-paste install commands per OS — see [Onboarding Hosts](Onboarding-Hosts) |
| **📜 Scripts** | Manage, run, and schedule scripts — see [Scripts & Scheduling](Scripts-and-Scheduling) |
| **⟳ Updates** | Check for a newer release, **update the hub** in place, and **push updates to all hosts** |
| **👤 Accounts** | Add an account, change a password, or remove one |
| **🔑** | Set / change your access token |

### Updates

**⟳ → Check for updates** asks GitHub for the latest release. If one exists,
**Update hub** downloads it, verifies its checksum, smoke-tests the binary, then
swaps it in and restarts — the dashboard reconnects on its own and you stay
signed in. **Push update to all hosts** tells every online agent to update now
rather than waiting for its periodic check.

## Remoting into a host

- **Terminal** → a full shell in the browser (see [Terminal & Remote Desktop](Terminal-and-Remote-Desktop)).
- **Remote** → the host's live screen with mouse + keyboard (desktop hosts only).
