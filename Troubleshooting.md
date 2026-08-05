# Troubleshooting

## A host doesn't appear on the dashboard

- Check the agent is running:
  `systemctl status autormm-agent` (headless) or
  `systemctl --user status autormm-agent` (desktop).
- Check its logs: `journalctl -u autormm-agent -f`.
- Verify it can reach the hub: `curl http://<hub-ip>:8765/healthz` from the host.
- Confirm the **enroll token** matches the hub's.
- Firewall: the host must be able to reach the hub on its port (default 8765).

## No graphs in the host detail view

Time-series graphs need the history database. It's on by default; if you started
the hub with a custom setup, ensure `--db <path>` is set and writable. Sparklines
and current values work without it — only the historical charts need it.

## The "Remote" button is greyed out

That host has no graphical session to stream (it's headless, or the agent was
installed as a system service instead of the `&desktop=1` desktop variant).
Screen sharing needs a desktop agent. Terminal, metrics, exec, and scripts still
work.

## Remote desktop is black on a locked Windows host

When Windows is locked (or at the sign-in screen, or showing a UAC prompt) it
switches to a separate *secure desktop* called `Winlogon`. An ordinary
user-session agent runs on the `Default` desktop and is denied access to that
one, so it captures nothing.

**Install the elevated helper (v0.5.20+) to fix this.** From an administrator
PowerShell, run the **Add host → Windows elevated helper** command. As well as
enabling admin actions, the helper now launches a SYSTEM **console worker** into
the active session that follows whichever desktop has input — including the
secure one. Remote desktop then works through a lock screen, the sign-in screen,
and UAC prompts, and you can type your password to sign in remotely. The host
detail panel shows **Lock screen: capturable ✓** once the worker is attached.

Without the helper, the viewer shows a banner explaining the host is locked
(rather than a black canvas), and the picture returns on its own when someone
signs in at the machine.

Notes:
- The worker runs as **SYSTEM**, so clipboard sync and a few user-context
  details can differ from a normal signed-in session.
- It relaunches automatically across sign-out, reboot, and fast user switching.
- If **Lock screen** never shows *capturable* on a host with the helper
  installed, check `%LOCALAPPDATA%\autormm\agent.log` on the service side for
  `console worker:` lines.

## Remote is greyed out while the host shows as online

If a Windows host has the **elevated helper** installed, it stays online through
a logoff or reboot — the SYSTEM service is still connected even with nobody
signed in. Screen sharing needs the user-session agent, so **Remote** is
correctly disabled until someone logs in. Terminal, exec, services, and patching
keep working meanwhile.

(Before v0.5.19 the button stayed enabled in this state and opened a black
screen.)

## Remote desktop is black / doesn't update

- Linux screen capture is **X11-only** — use Xorg or Xwayland, not native
  Wayland.
- The agent needs access to the X session (`DISPLAY` / `XAUTHORITY`); the
  desktop installer sets this up. Running the agent as a system service (no
  session) won't capture the screen.

## Windows agent (system-tray app)

On v0.4.1+ the Windows install is a **tray app** that needs **no admin** — it
starts at logon via a per-user registry Run key. If you don't see the tray icon
after installing, check the log at `%LOCALAPPDATA%\autormm\agent.log`, or run it
in the foreground to watch it connect:
```powershell
& "$env:LOCALAPPDATA\autormm\autormm-agent-tray.exe" -server http://<hub-ip>:8765 -token <enroll>
```
Right-click the tray icon for **Refresh status** (reconnect now) and **Update to
latest** (pull the current agent from the hub and restart). The agent also
**auto-updates at logon** to match the hub's version, so hosts stay current
without re-running the install command.

To remove it: delete the `autormm-agent` value under
`HKCU\Software\Microsoft\Windows\CurrentVersion\Run` and end the
`autormm-agent-tray` process (there is no Quit in the tray by design).

Older builds (≤ v0.4.0) used a scheduled task and could fail with
`Access is denied` (0x80070005, needed an elevated PowerShell) or
`The parameter is incorrect` (0x80070057, a bare-username bug). Update the hub
to v0.4.1+ to switch to the no-admin tray installer.

## Service control fails on a Windows host

The tray agent runs as the logged-in user, which can't stop or start system
services. Install the **elevated helper** once from an *administrator*
PowerShell — the command is in **＋ Add host → Windows elevated helper** — and
the hub will route admin actions to it as SYSTEM:

```powershell
iwr -useb "http://<hub-ip>:8765/install-elevated.ps1?token=<enroll>" | iex
```

The host detail panel shows **Admin helper: installed ✓** once it's attached.
Check on it with `Get-Service autormm-elevated`. It's a separate connection from
the tray, so screen sharing and terminals keep working through the tray agent
either way.

## Windows updates won't install

**"install the elevated helper to apply updates"** — Windows Update runs through
the OS's own update agent, which needs SYSTEM. *Checking* for updates works with
the ordinary tray agent; installing needs the
[elevated helper](Onboarding-Hosts#windows-elevated-actions-optional).

Other things worth knowing:

- **Driver updates are skipped on purpose.** Only software updates are offered
  and installed, so the count here can be lower than what the Settings app
  shows. A driver pushed to a machine nobody is sitting at can strand it.
- **`install failed: ... 0x80240016`** means another update install is already
  running (often Windows' own scheduled one). Wait and retry.
- **It takes a long time.** A Windows install can run past 30 minutes; the hub
  allows up to an hour. Leave the dashboard tab open — the result appears when
  the host finishes.
- Agents older than **v0.5.18** cap any command at 10 minutes, so a long install
  on a stale agent gets cut off. Let the host self-update first.

## The remote mouse gets stuck or starts dragging on its own

Fixed in **v0.5.17**. Releasing a mouse button outside the remote view (over the
viewer's top bar, or outside the browser) used to leave the button held down on
the host, turning every later move into a drag — and dragging into the top edge
snaps windows on Windows.

The fix ships in the hub's web assets, so update the hub and then **hard-refresh
the viewer tab** (Ctrl+Shift+R) to drop the cached copy. Agents don't need to
update for this one. If a host is still mid-drag, one click inside the remote
view releases it.

## The codec toggle is missing over plain http

**WebCodecs needs a secure context.** Over `http://<hub-ip>:8765` the browser
provides no `VideoDecoder` at all, so the viewer cannot offer H.264 and the
session silently runs on JPEG-tile. Reach the hub over **https** and the toggle
appears.

This is worth knowing when comparing the two: an http session is not "the same
but without TLS", it is a different codec. JPEG-tile sends tiny updates for
small changes, so typing feels crisp, but it retransmits large areas when a
whole window moves — which is why dragging windows is noticeably worse on it.

## Remote desktop is smooth on a LAN but laggy over the internet

Bandwidth, not the host. Check the host's CPU on its dashboard card first: if it
is low (say under 20%) while the session feels slow, encoding is not the
problem and sending *more* data will only make it worse — anything the link
cannot carry simply queues, and queuing is latency.

Two dials, in order of effect:

1. **Fit to a smaller resolution.** Fewer pixels saves more than anything else.
2. **Lower the quality slider.** It sets a constant-quality target and a
   bandwidth ceiling; dropping it from 60 to 30 roughly halves the peak.

## No H.264 toggle in the remote viewer

The **JPEG-tile / H.264** toggle only appears when both ends can do H.264:

- the **host** has `ffmpeg` (with libx264) on its `PATH` — install it, then
  restart the agent so it re-registers its capabilities;
- your **browser** supports WebCodecs — use Chrome or Edge.

If it's still JPEG-only, that's expected and harmless — JPEG-tile is the default
and works everywhere. (If you pick H.264 and it can't decode, the viewer falls
back to JPEG automatically.)

## Terminal doesn't work on a Windows host

The Windows terminal (PowerShell via ConPTY) needs **Windows 10 1809 or newer**
and an agent on **v0.4.7+**. If the host is older, or the agent hasn't updated,
you'll see an error — update the hub and let the host self-update (or use `exec`
for one-off commands).

## Can't reach the dashboard from another machine

- Confirm the hub is bound to a reachable address (`-addr 0.0.0.0:8765`, not
  `127.0.0.1`).
- From outside your LAN, you need a zero-trust overlay or VPN — see
  [Remote Access](Remote-Access). Don't port-forward it to the internet.

## Locked out / resetting credentials

- **Forgot your password, still have the admin token?** Sign in with **🔑 → Use
  an access token**, then open **👤 Accounts** and set a new password. Nothing
  is wiped and no host has to be re-enrolled.
- **Rotating the admin token:** stop the hub, edit
  `~/.config/autormm/autormm.json` (or the env file), and restart. Agents keep
  working as long as the **enroll** token is unchanged.
- **Lost both?** Only then run `autormm-server reset` on the hub. It wipes all
  accounts **and rotates the enroll token, so every host must be re-added** — a
  genuine last resort.
