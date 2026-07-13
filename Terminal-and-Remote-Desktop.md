# Terminal & Remote Desktop

Both run through the agent's existing outbound tunnel — no SSH daemon, no keys,
no inbound ports, no VNC/RDP server. Both are gated by the admin token and honor
a host's `--allow-exec=false` setting.

## Terminal (great for headless boxes)

A real PTY shell on the host, streamed to a browser terminal.

- **From the dashboard:** click a host → **Terminal**. Or use the **Terminal**
  button on the host card.
- **From the CLI:**
  ```bash
  autormm-client shell <host>
  ```
  This behaves like SSH — raw mode, window-resize support — and ends when the
  remote shell exits.

Supported on **Linux and macOS** agents. (Windows agent terminal is not yet
available — it needs ConPTY.)

## Remote desktop

The host's live screen with mouse and keyboard control.

- Click a host → **Remote** (or the card's **Remote** button). It opens a viewer
  in a new tab.
- The agent captures the screen and streams changed tiles; your clicks and
  keystrokes are sent back.
- Use the quality slider and the **Ctrl+Alt+Del** button in the viewer bar.

**Requirements:** the target must be a **desktop** host (installed with the
`&desktop=1` command) with a graphical session. Headless servers have the Remote
button disabled. Screen capture uses **X11** on Linux (use Xorg or Xwayland —
native Wayland isn't supported) and **GDI** on Windows.

## Running one-off commands

You don't need an interactive shell for a quick command:

```bash
autormm-client exec <host> uname -a
autormm-client exec <host> --shell powershell "Get-Process"
```

Every command is written to the hub's log as an `AUDIT exec` line. To disable
remote command execution and terminals on a host entirely, install/run its agent
with `--allow-exec=false` (or `AUTORMM_NO_EXEC=1`).
