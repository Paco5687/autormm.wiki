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

## Remote is greyed out on a Linux desktop

The agent is connected, so it registered with `can_stream=false`. There are two
causes, and the first one is not a fault.

**Is anyone logged in at that machine's screen?** On Linux the X session *is* the
login session: a desktop sitting at its greeter, or one that has just rebooted,
has no display to capture and the agent is right to say so. A graphical session
shows up in `loginctl list-sessions` as `Type=x11`; if none does, either log in
at the machine or re-run the desktop install command with `&autologin=1` so it
logs itself in at boot. (From v0.7.12 the agent notices a display appearing
within about 15 seconds and re-registers on its own, so you no longer have to
restart it after logging in.)

Otherwise it is pointed at the wrong X display or the wrong authority file.
Compare what it was given with what the session actually uses:

```bash
systemctl --user show -p Environment autormm-agent
journalctl --user -u autormm-agent -n 20 --no-pager | grep -o 'stream=[a-z]*'
loginctl show-session "$(loginctl show-user "$USER" -p Display --value)" -p Type -p Display
ls -l /run/user/$(id -u)/gdm/Xauthority ~/.Xauthority
```

Under GDM the authority file is `/run/user/<uid>/gdm/Xauthority`, not
`~/.Xauthority`, and a session that was not the first on its seat is on `:1`.
Re-running the desktop install command detects both and tells you what it found;
to fix it by hand, edit `~/.config/systemd/user/autormm-agent.service` and then
`systemctl --user daemon-reload && systemctl --user restart autormm-agent`.

Two agents on one machine look the same from the dashboard: a headless system
service and a desktop user service both register under the same agent id (the
hostname) and claim the same slot on the hub, so whichever reconnected last
decides whether the host appears streamable. On a desktop, keep the user one:

```bash
sudo systemctl disable --now autormm-agent
```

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

## A console window keeps flashing on a Windows host

Fixed in **v0.5.71**. The agent is a windowless tray application, so every
console program it started got a console window of its own on the user's
desktop. The GPU probe runs `nvidia-smi` every five seconds, which made this
impossible to ignore on a machine with a GPU; ffmpeg did the same for every
H.264 session, as did remote commands and the software inventory.

Every subprocess the agent starts is now created with `CREATE_NO_WINDOW`. Output
is captured exactly as before. A test walks the source and fails if any spawn is
added without it — the fault is invisible on Linux and macOS, where this is
built, so review alone will not catch it.

## The viewer bar shifts around, or scrolls sideways

Fixed in **v0.5.70** (hub-side; hard-refresh the viewer tab). The bar used to
hold the live figures alongside the controls, so every framerate or bandwidth
update changed a pill's width and nudged its neighbours — on a phone that walks
the **⌨** button out from under your thumb. There were also more controls than
fit, so reaching some of them meant swiping the bar sideways.

The bar now holds only what is reached for mid-session (keyboard, fullscreen,
close and **ⓘ**), anchored to the right so nothing on the left can move them.
Everything else — all the readings and the set-once settings — is behind **ⓘ**.

## The viewer bar spills over the screen on a phone

Fixed in **v0.5.66** (hub-side; hard-refresh the viewer tab). The bar is
positioned assuming a fixed height, so once it had enough controls to wrap it
overlapped the remote picture instead of making room. It now scrolls sideways on
a narrow screen rather than growing taller — swipe the bar to reach the controls
that do not fit.

## The remote picture looks squashed after a resolution change

Fixed in **v0.5.66**. On H.264 the canvas was resized to the new resolution but
laid out using the *previous* one, so the picture was scaled to the wrong aspect
ratio until something else triggered a re-layout — which is why resizing the
browser window appeared to fix it.

## Smooth for a few seconds, then blocky and stays blocky

Fixed in **v0.5.65** (hub **and** agents).

The bitrate estimator was cutting itself the moment the session got busy. It
compared the rate the viewer reported receiving against the rate the host was
currently sending — but a receiver always trails a sender, and that gap is data
in flight, not congestion. So the instant output climbed, which is exactly what
happens when someone starts moving a window, the lagging figure fell behind the
leading one and looked like a bottleneck. The estimate dropped and then recovered
at only 8% per second, far slower than anyone dragging a window will wait.

It now compares **totals** rather than rates: everything sent that has not yet
arrived is what is queued, which is the actual question. A backlog only counts
once it has stayed deeper than half a second of the current ceiling for several
seconds running.

## The framerate is stuck around 10 fps

Fixed in **v0.5.64** (hub-side; hard-refresh the viewer tab after updating).

The hub turned any framerate request outside its accepted range into **10 fps**
rather than clamping it, and the dashboard's **Remote** button asked for 60 — so
every session opened from the dashboard ran at a third of the intended rate.
Nothing was logged; the only symptom was a slow picture, which looks exactly
like a slow host or a slow connection and is neither.

If you are on an older hub, the diagnostics pill tells you: capture, encode and
send times that add up to far less than the frame interval mean the host is
idle-waiting on a framerate it was handed, not struggling to keep up.

## The bandwidth pill sits at 25 Mbps and the framerate is low

Fixed in **v0.5.61** (hub **and** agents — update both, and hard-refresh the
viewer tab).

25 Mbps is the hard ceiling, and seeing it pinned there meant the estimate was
never a measurement. Two causes, both fixed:

- It climbed on *every* window where writes did not block, including a still
  desktop that sends almost nothing and proves nothing. It therefore ratcheted
  to the top and stayed.
- The only evidence it used was its own writes blocking, which requires every
  hop in between to apply backpressure. A reverse proxy or a zero-trust overlay
  will happily buffer megabytes, so the writes never blocked however far over
  capacity the stream was pushed.

This made the framerate *worse*, not merely mis-reported: budgeting 25 Mbps of
video per second for a link carrying a fraction of it sends a few very large
frames instead of many small ones, so the picture updates a handful of times a
second.

The viewer now reports what it actually receives, which nothing upstream can
inflate, and the estimate only reaches for more when it is genuinely using what
it already has.

## The picture goes blocky during motion (dragging a window, scrolling)

A still desktop is cheap to encode and a moving one is not: measured at
1680×1050, dragging a window wants around **21 Mbps**. Until **v0.5.60** the
stream was capped at a fixed 3.6 Mbps, so motion got roughly a sixth of what it
needed — worth about 6 dB of quality, which looks exactly like this.

The cap is now **measured per session** rather than picked in advance. Check the
bandwidth pill in the viewer bar next to the framerate:

- **A few Mbps or less** — your connection really is the limit. Use **Fit** to
  drop to a smaller resolution (fewer pixels beats every other dial), or accept
  softer motion.
- **10 Mbps or more, still blocky** — bandwidth is not the constraint; raise the
  **quality** slider, which controls sharpness rather than bandwidth.

The estimate needs traffic to learn from, so it climbs while the screen is still
and settles a few seconds after real motion starts. A brief blocky moment at the
very start of a drag is expected.

## H.264 feels less responsive than JPEG-tile

Fixed in **v0.5.59** (agent-side). If a host is on an older agent, H.264 adds
about **100 ms** of delay before a frame even reaches the network — enough that
JPEG-tile, which has no such delay, feels quicker despite compressing far worse.

None of it was ffmpeg, which encodes a 1680×1050 frame in about 8 ms. It was
three separate stages of the agent's own pipeline each holding a frame:

- the encoder read its output buffer immediately after feeding a frame, so it
  returned the *previous* frame's data and left the new one for the next call;
- each access unit was held until the following frame's delimiter arrived,
  because that is the only point at which it is provably complete;
- a stale wakeup token made the first fix silently no-op.

Measured end to end, the encoder now adds **~41 ms** instead of ~100 ms.

If a host still feels slow after updating, check its codec: the viewer bar shows
which one is live, and the quality slider is the bandwidth dial.

## The picture shatters into blocks every few seconds on H.264

Fixed in **v0.5.58** (agent-side — let hosts self-update, or use
**⟳ → Push update to all hosts**).

H.264 used to emit a full keyframe every 8 seconds. At desktop resolutions a
keyframe wants several hundred KB, which is far more than a low-latency buffer
can hold, so the encoder crushed it to fit the bandwidth ceiling instead of
exceeding it. The result was a picture that visibly shattered and reassembled on
a fixed cycle — and because video and input share one connection, the burst
delayed clicks too, so responsiveness came and went in time with it.

Measured on static desktop content, each of those keyframes was a **~20 dB**
quality collapse. The encoder now uses **intra refresh**, which spreads the same
work evenly across every frame: the same measurement shows a 0.4 dB dip.

The first frame of a session is still one real keyframe — that one is
unavoidable, and the picture sharpens over the following seconds.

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
