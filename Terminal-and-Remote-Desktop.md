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
- The viewer bar along the top holds only what you reach for mid-session. On the
  left: **⌨** on-screen keyboard and the quick actions — **⧉ Copy**, **📋
  Paste**, **☰ Menu** (context menu), **Alt+Tab** and **Task Mgr**. On the
  right: **ⓘ**, fullscreen and close.
- **The bar adapts to the screen.** On a tablet, a desktop, or a phone in
  landscape every button sits in the bar (labels abbreviate below ~900px). On a
  phone in portrait there is no room for nine buttons and a status pill, and the
  bar clips rather than wraps — so the quick actions collapse behind **⋯** into
  a tray, leaving the keyboard, the tray and the session controls always
  visible. Touching the remote screen puts the tray away.

  The tray deliberately *stays* open after a tap, because **Alt+Tab** needs
  several taps in succession to cycle windows.

  **⧉ Copy** copies on the host and puts the result on *this* device. Writing a
  device's clipboard requires a user gesture and the host's text only arrives a
  round trip later, so the write is started inside your tap and handed a promise
  for the text — the browser holds the permission open until it settles. Where
  that is unsupported the button **arms** instead: tap it a second time to
  place the text.

  **☰ Menu** opens the context menu for whatever is selected, without moving the
  pointer. For selected text this beats a right click, which has to move the
  pointer to the click and can disturb the selection on the way.
- **ⓘ** opens a panel with everything else — live figures (resolution,
  framerate, bandwidth, per-frame timings) plus the display picker, resolution
  controls, codec toggle and the **quality** slider. Touching the remote screen
  puts the panel away.

  **Alt+Tab is a button** because a physical Alt+Tab never reaches the viewer —
  the OS switches your *local* windows before the page sees it. Tap it and pause
  to switch to the previous window; tap it several times quickly to cycle
  further, then pause to commit — the same rhythm as holding Alt and tapping Tab
  on a real keyboard.

  **Task Mgr** sends Ctrl+Shift+Esc. Ctrl+Alt+Del can't be injected at all —
  Windows reserves it as a secure-attention sequence no application can
  synthesise.

  The live readings are in the panel rather than the bar for a reason: a figure
  that changes width shifts everything beside it, which on a phone means the
  keyboard button keeps moving out from under your thumb.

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
| **Double tap** | Double click |
| **Two-finger tap** | **Right click** (opens the context menu) |
| **Press and hold, then move** | Grab and drag — this is how you move windows |
| **One-finger drag** | Move the pointer without pressing anything |
| **Two-finger drag** | Scroll (drag up to scroll down) |

Press-and-hold gives a short vibration on devices that support it, so you know
the grab took before you start moving.

**Right click is a two-finger tap** (v0.5.80+), not a double tap. A double tap
could not work: a tap has to send its left click immediately — waiting out a
double-tap window would put a quarter second of lag on every ordinary tap — so
the first tap of the pair always landed as a real click first. Select text,
double tap for the menu, and the selection was gone before the right click
arrived. Two fingers on the glass is unambiguous from the first touch, so
nothing is delayed and no stray click is sent.

That also makes **double tap a genuine double click**, which touch could not do
at all before — desktop icons open normally now.

For a context menu on *selected text* specifically, **☰ Menu** in the viewer bar
(or the **Menu** key on the keyboard's key strip) is better than either: it opens
the menu for whatever is selected without moving the pointer at all.

The **⌨** button highlights while the keyboard bar is open, so its state is
visible rather than guessed. (Before v0.5.66 a tap left a stuck `:hover` on
every button in the bar, so momentary controls like **Fit** looked like toggles
jammed on — and a focused button meant the next space or Enter typed to the host
re-triggered it.)

**Tapping the screen also dismisses the on-screen keyboard**, so the input never
sits focused in the background where the OS would keep re-raising it.

### On-screen keyboard (touch devices)

Remoting from a phone or tablet? The remote screen is a canvas, so tapping it
won't raise your device's keyboard. Tap the **⌨** button in the viewer bar — an
input bar appears (and your device keyboard pops up); what you type there is sent
to the host, Enter/Backspace/arrows included. Typed text uses Unicode injection,
built in on both Windows and Linux (X11) — no extra packages needed.

Backspace deletes host text that was already there before you opened the
keyboard, including text you just pasted — not only characters you typed in this
session. (Before v0.5.76 it silently did nothing on pre-existing text, because
the input bar had nothing of its own to delete.)

#### Special keys and combos

Above the input bar is a scrollable row of the keys a phone keyboard does not
have: **Esc, Tab, Del, Home, End, PgUp, PgDn**, the **arrows** and **F1–F12**,
plus the modifiers **Ctrl, Alt, Shift** and **⊞** (Windows/Super). Scroll the
row sideways to reach the function keys.

The modifiers are **sticky**: tap one and it latches (highlighted), applies to
the *next* key or character you type, then clears. A phone cannot hold a
modifier while pressing another key, so this is the only way combos work at all
from touch:

| To send | Do |
|---|---|
| **Ctrl+C** | tap **Ctrl**, then type `c` |
| **Alt+F4** (close window) | tap **Alt**, then tap **F4** |
| **Win+E** (Explorer) | tap **⊞**, then type `e` |
| **Ctrl+Shift+Esc** | tap **Ctrl**, tap **Shift**, tap **Esc** — or just use **Task Mgr** |
| **F2** (rename), **F5** (refresh) | tap the key directly |

Latch several modifiers before the key for longer chords. Tapping a latched
modifier again unlatches it, and putting the keyboard away clears them all.

**Alt+Tab is not here** — it needs Alt held *across* several Tab presses, so it
has its own button in the **ⓘ** panel.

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

Sessions run at **30 fps** (the protocol allows up to 60). That is affordable
because capture is damage-driven: on Windows, DXGI reports which rectangles
changed, and the encoder only examines those tiles instead of hashing the whole
frame. At 4K a typing-sized change costs ~0.2 ms to encode rather than ~23 ms —
the difference between a framerate ceiling and none.

**Why not 60?** Because on any link that cannot carry both, frames and sharpness
trade directly against each other. The bandwidth ceiling is set by the
connection, so doubling the framerate does not buy more bits — it halves the
bits in each frame. A 60fps session on a constrained link looks smooth *and*
heavily pixelated at the same time. 30 is indistinguishable for desktop work and
looks about twice as good for the same bandwidth.

Linux/X11 has no equivalent damage reporting, so it still scans the full frame
and is correspondingly heavier at high resolutions.

### Bandwidth (adaptive)

The H.264 encoder aims at what **your connection was measured to carry**, not at
a fixed number. The viewer bar shows the current estimate next to the framerate.

This matters more than it sounds. Screen content is cheap when nothing moves and
very expensive when a whole window is dragged — measured at 1680×1050, a drag
wants roughly **21 Mbps**. A hand-picked cap is therefore wrong almost
everywhere: too low and motion goes blocky while the connection sits idle, too
high and the excess simply queues, which is latency. The agent measures instead,
and the figure settles within a few seconds of connecting.

**Sessions start at maximum quality** (v0.5.67+). The slider sets how sharp the
picture is — the encoder's constant-quality target — while the measurement sets
what the connection can carry, and those are separate questions. Since the
measured ceiling now stops a high setting from flooding a slow link, there is no
reason to start anywhere but the top. Turn it down if you would rather have a
softer picture that leaves more headroom.

One exception worth knowing: **JPEG-tile has no rate control**, so on that codec
the slider is the only thing standing between the stream and your bandwidth. If
a host without ffmpeg feels heavy, lower it there.

Two things worth knowing:

- Because CRF governs quality, an **idle desktop costs almost nothing** no
  matter how high the estimate goes — the ceiling only bites during motion.
- The estimate needs traffic to learn from. On a still screen it **holds**
  rather than drifting: a desktop that is sending almost nothing proves nothing
  about the connection either way. It only reaches for more bandwidth while it
  is actually using what it already has.
- Two independent signals feed it: the agent's own writes blocking, and the
  rate the **viewer reports actually receiving**. The second matters because a
  reverse proxy or zero-trust overlay in the path will buffer megabytes and hide
  the first completely — what arrives at the browser is the one figure nothing
  upstream can inflate.

JPEG-tile has no rate control to aim, so this does not apply to it — its
bitrate follows the content. There, quality and resolution are the dials.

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

The aim is one shared clipboard: whatever you copy, on either machine, by any
means, is available on both. How close it gets depends on what the browser
allows, and the two directions are not equal.

**Host → your device.** Copy on the host however you like — Ctrl+C, right-click
→ Copy, an application's own copy button, or **⧉** in the viewer bar. All four
are the same thing: the agent notices the host's clipboard change and sends it.

On a focused desktop tab it lands automatically. On a phone a page may not write
the clipboard without a user gesture, so it is placed at your **next touch
anywhere in the viewer** — usually no wait at all, since browsers keep an
activation valid for a few seconds and the host's copy arrives inside that.
While anything is outstanding, **⧉** glows.

**Your device → host.** This direction is the restricted one: a page cannot read
your clipboard whenever it likes, by design.

- **📋 Paste** always works — it reads the clipboard within your tap, sets the
  host's, and pastes.
- **Automatic sync** happens when the viewer regains focus, so copying something
  elsewhere and switching back puts it on the host's clipboard, ready for the
  host's own Ctrl+V. This needs the browser's clipboard-read permission, which
  is only ever requested by **📋** — so use 📋 once and grant it, and the
  automatic sync works from then on. Browsers without that permission model
  (Safari, iOS) never sync automatically; 📋 remains the way.

Everything needs a **secure context** (https, a zero-trust overlay terminating
TLS, or localhost) for the modern clipboard API. Over plain `http` autormm falls
back to the browser's older copy command, which still works for host → device.

### File transfer

From a host's detail panel, click **Files** to open a browser of the host's
filesystem, starting in the host user's home folder:

- **Click a folder** to open it, **click a file** to download it. **↑** goes up;
  the path bar accepts a typed path (Enter opens it as a folder, **Download**
  fetches it as a file).
- **Upload here** sends the picked files — **several at once** is fine — into
  whichever folder is open. With no folder open they land in `autormm-incoming`
  in the host user's home.

Listings are capped at 2000 entries (a note appears when cut), sorted folders
first. File access uses the same permission as the terminal, so a host installed
with `--allow-exec=false` blocks it entirely — and browsing sees exactly what
the agent's own user can see, nothing more.

Not yet built: downloading a whole folder in one go (it needs zipping on the
host) and drag-and-drop. Say so if either matters.

## Running one-off commands

You don't need an interactive shell for a quick command:

```bash
autormm-client exec <host> uname -a
autormm-client exec <host> --shell powershell "Get-Process"
```

Every command is written to the hub's log as an `AUDIT exec` line. To disable
remote command execution and terminals on a host entirely, install/run its agent
with `--allow-exec=false` (or `AUTORMM_NO_EXEC=1`).

## Driving a terminal from a phone

The **⌨** button brings up the keys a touch keyboard has not got — Escape, Tab,
arrows, Home/End, PgUp/PgDn, Delete, and the control codes worth having to hand:
^C, ^D, ^Z, ^L. It comes up by itself on a touch screen and stays out of the way
on a machine with a real keyboard.

**Ctrl and Alt are one-shots**: tap Ctrl, then type a letter, and it is sent as
the control code. A touch screen cannot hold one key while pressing another, so
holding is not on offer; the modifier lights up while it is armed and clears
after the next key.

**✕** closes the session and returns to the dashboard.

## Games, and anything else that steers the pointer

The **⦿** button captures the mouse. Press **Esc** to give it back.

Without it, a 3D application's mouse-look does not work: it captures the pointer
and warps it back to the centre after every frame, reading the *motion* rather
than the position. Sent absolute positions, that warp turns the next move into a
jump from the centre to wherever your own pointer happens to be, and the camera
spins away. Captured, the browser stops moving the pointer and reports movement
instead — which is what such an application is asking for, and what a physical
mouse gives it.

Buttons pressed while captured carry no position, so a click cannot drag the
host's cursor out from under whatever is aiming it. Anything held when you press
Esc is released.

This is for mouse-look, CAD orbiting, 3D viewports — anything that hides the
cursor and steers it. Ordinary desktop work wants it off, which is the default.

**Mouse speed** is in the ⓘ panel. How far the host pointer moves for a given
movement of yours depends on the application's own sensitivity, so there is no
right constant — set it to taste. It is remembered per browser.

## The pointer you see

The pointer is drawn as an overlay rather than being part of the picture: the
hardware cursor is composited by the display, not painted into the framebuffer,
so screen capture never contains it.

**Its shape is the host's own** — a caret over a text field, a resize arrow on a
window edge, a game's target icons. That is information the picture does not
carry, and on Windows it is sent as a small image the first time each shape
appears and referenced by number after that. Platforms that cannot report a
shape get a generic arrow instead.

## Why input keeps up when the screen is busy

Input travels on its own connection, separate from the video.

They shared one before, and TCP will not let a click overtake the frames queued
ahead of it. So a burst of motion on screen delayed every keystroke behind it,
and the lag tracked how busy the picture was rather than how far away the host
was — worse on a slower link, where a frame takes longer to put on the wire.

It arranges itself: the viewer opens the second socket, the hub asks the host
for its end, and input moves across once both are joined. A host running an
older agent never joins, and input keeps going over the video connection exactly
as it did before — nothing to configure either way.

This does not make the connection lossless. TCP still retransmits and stalls on
a dropped packet, and getting past that means UDP — a much larger change, and
only worth it if this is not enough.
