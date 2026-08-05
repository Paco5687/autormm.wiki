# Terminal & Remote Desktop

Both run through the agent's existing outbound tunnel — no SSH daemon, no keys,
no inbound ports, no VNC/RDP server. Both are gated by the admin token and honor
a host's `--allow-exec=false` setting.

## Terminal (great for headless boxes)

A real PTY shell on the host, streamed to a browser terminal.

- **From the dashboard:** click a host → **Terminal**. Or use the **Terminal**
  button on the host card. It opens in a compact popup window.
- **From the CLI:**
  ```bash
  autormm-client shell <host>
  ```
  This behaves like SSH — raw mode, window-resize support — and ends when the
  remote shell exits.

Runs `bash`/`$SHELL` on **Linux/macOS** and **PowerShell** on **Windows**
(Windows 10 1809+, via ConPTY). **Copy/paste:** select text and press
**Ctrl+Shift+C** to copy; **Ctrl+V** (or right-click) to paste.

## Remote desktop

The host's live screen with mouse and keyboard control.

- Click a host → **Remote** (or the card's **Remote** button). It opens a viewer
  in a new tab.
- The agent captures the screen and streams changed tiles; your clicks and
  keystrokes are sent back.
- The viewer bar (always visible along the top) has the display picker,
  resolution controls, codec toggle, a **quality** slider, the **⌨** on-screen
  keyboard, and **Task Mgr** — which sends Ctrl+Shift+Esc to open Task Manager
  on the host. (Ctrl+Alt+Del itself can't be injected: Windows reserves it as a
  secure-attention sequence that no application can synthesise.)

**Requirements:** the target must be a **desktop** host (installed with the
`&desktop=1` command) with a graphical session. Headless servers have the Remote
button disabled. Screen capture uses **X11** on Linux (use Xorg or Xwayland —
native Wayland isn't supported) and **GDI** on Windows.

### Multiple monitors

If the host has more than one display, the viewer bar shows a display picker:
**Display 1**, **Display 2**, … (the primary is marked ★). You can switch live
during the session.

**One display is streamed at a time.** Capturing every monitor as a single frame
was offered previously and removed: two 4K panels is a ~21-megapixel frame per
update, which is far too much to encode and ship smoothly. Switching is instant,
so use the picker to move between them.

### Touch gestures

A touch device has no buttons and no wheel, so the whole mouse comes from
gestures:

| Gesture | Does |
|---|---|
| **Tap** | Left click |
| **Double tap** | **Right click** (opens the context menu) |
| **Press and hold, then move** | Grab and drag — this is how you move windows |
| **One-finger drag** | Move the pointer without pressing anything |
| **Two-finger drag** | Scroll (drag up to scroll down) |

Press-and-hold gives a short vibration on devices that support it, so you know
the grab took before you start moving.

**Note:** because a double tap is a right click, you cannot double-*click* from
touch — so opening desktop icons that need one is awkward. Use the context menu
(**Open**) instead. If you would rather have double-click back, right-click can
move to a two-finger tap instead; ask and it is a one-line change.

**Tapping the screen also dismisses the on-screen keyboard**, so the input never
sits focused in the background where the OS would keep re-raising it.

### On-screen keyboard (touch devices)

Remoting from a phone or tablet? The remote screen is a canvas, so tapping it
won't raise your device's keyboard. Tap the **⌨** button in the viewer bar — an
input bar appears (and your device keyboard pops up); what you type there is sent
to the host, Enter/Backspace/arrows included. Typed text uses Unicode injection,
built in on both Windows and Linux (X11) — no extra packages needed.

### Display resolution

The viewer bar has a resolution dropdown (next to the display picker) listing the
modes the host reports for the active display. Pick one to change the host's
resolution live — handy for dropping a 4K workstation to 1080p for a larger,
smoother remote view. It targets whichever display is currently selected.
Needs `xrandr` on Linux hosts; Windows is built in.

**The host goes back to its original resolution when you disconnect.** Anything
a session changes — by hand, with **Fit**, or by auto-fit — is restored on
disconnect, so shrinking a 4K workstation to suit a phone does not leave it that
way for whoever sits down at it next. What gets restored is the mode from before
the session's *first* change, not any intermediate size you passed through.

Two limits worth knowing: if the agent is killed outright (rather than the
session ending) there is no chance to put it back, and if two people are
remoted into the same host at once the second one's "original" is whatever the
first had already set.

**Fit** picks the mode that best matches your current browser window, so the
remote desktop fills the view without scaling blur. If the host is already at
the best mode the status pill says so rather than appearing to do nothing.

Tick **auto** next to it to fit on connect **and re-fit whenever you resize the
browser window** (debounced, so dragging an edge doesn't thrash the display).
The setting is remembered **per host** and is off by default, since you won't
want it changing resolution on a machine someone is sitting at.

### One session at a time

A host serves **one screen session**. Opening Remote from somewhere else takes
the host over, and the previous viewer says *taken over* rather than silently
fighting for it — reload there to take it back.

This is not just tidiness: every session is a full capture-and-encode pipeline,
so a second one doubles the host's CPU and halves the bitrate each gets, usually
for a picture nobody is watching (a tab left open, a phone still connected from
this morning). Terminals and file transfers are unaffected — several of those at
once are cheap and useful.

### Framerate

Sessions run at **30 fps** by default (up to 60 if a client asks for it). That is
affordable because capture is damage-driven: on Windows, DXGI reports which
rectangles changed, and the encoder only examines those tiles instead of hashing
the whole frame. At 4K a typing-sized change costs ~0.2 ms to encode rather than
~23 ms — the difference between a framerate ceiling and none.

Linux/X11 has no equivalent damage reporting, so it still scans the full frame
and is correspondingly heavier at high resolutions.

### Remote cursor

The host's mouse pointer is drawn as an overlay in the viewer. Screen capture
doesn't include the hardware cursor, so the agent streams its position
separately — this is normal and needs no configuration.

### H.264 codec (optional)

The default codec is **JPEG tile-deltas**, which works everywhere. For smoother
motion and lower bandwidth on video, the viewer bar offers a **JPEG-tile /
H.264** toggle — but only when **both** ends support it:

- the **host** has `ffmpeg` (with libx264). The easiest way is the dashboard:
  **⟳ → Install H.264 encoder on all hosts** downloads it onto every online
  streaming host in one click (~30 MB each). No agent restart is needed — the
  next remote session picks it up. You can also install it yourself
  (`apt install ffmpeg`, or any ffmpeg on `PATH`); the agent additionally looks
  for one sitting beside its own binary;
- your **browser** supports WebCodecs (Chrome or Edge).

**H.264 is now chosen automatically** when both ends support it — the viewer
advertises it, the hub negotiates it, and the toggle shows which one is live.
If neither condition is met you stay on JPEG-tile, and if the browser fails to
decode mid-stream the viewer **falls back to JPEG-tile automatically** — the
remote desktop never breaks.

**Why it is not bundled:** an ffmpeg built with libx264 is GPL, and shipping it
inside these MIT binaries would impose that licence on them. So the hub fetches
it from upstream onto your own machines instead. Point `-ffmpeg-url` (or
`AUTORMM_FFMPEG_URL`) at a pinned build or an internal mirror if you would
rather not fetch from the public default.

### Clipboard (copy/paste)

Text copies both ways during a remote session:

- **Local → host:** press **Ctrl/Cmd+V** in the viewer — your local clipboard is
  sent to the host and pasted. This works even over plain `http`.
- **Host → local:** copy on the host and it syncs back to your machine. This
  direction writes your local clipboard via the browser Clipboard API, which
  needs a **secure context** (https, or a zero-trust overlay terminating TLS,
  or localhost) — over plain `http` the browser blocks it.

### File transfer

From a host's detail panel, click **Files**:

- **Upload:** pick a file and send it — it lands in **`autormm-incoming`** in the
  host user's home folder.
- **Download:** enter a path on the host and it downloads to your browser.

File access uses the same permission as the terminal, so a host installed with
`--allow-exec=false` also blocks file transfer. (Phase 1 is single-file up/down;
a folder browser is planned.)

## Running one-off commands

You don't need an interactive shell for a quick command:

```bash
autormm-client exec <host> uname -a
autormm-client exec <host> --shell powershell "Get-Process"
```

Every command is written to the hub's log as an `AUDIT exec` line. To disable
remote command execution and terminals on a host entirely, install/run its agent
with `--allow-exec=false` (or `AUTORMM_NO_EXEC=1`).
