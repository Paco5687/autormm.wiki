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

## Remote desktop is black / doesn't update

- Linux screen capture is **X11-only** — use Xorg or Xwayland, not native
  Wayland.
- The agent needs access to the X session (`DISPLAY` / `XAUTHORITY`); the
  desktop installer sets this up. Running the agent as a system service (no
  session) won't capture the screen.

## Terminal doesn't work on a Windows host

The Windows agent terminal isn't available yet (it needs ConPTY). Use the
browser/CLI terminal on Linux/macOS hosts; on Windows, use `exec` for one-off
commands.

## Can't reach the dashboard from another machine

- Confirm the hub is bound to a reachable address (`-addr 0.0.0.0:8765`, not
  `127.0.0.1`).
- From outside your LAN, you need a zero-trust overlay or VPN — see
  [Remote Access](Remote-Access). Don't port-forward it to the internet.

## Resetting the admin token

Stop the hub, edit `~/.config/autormm/autormm.json` (or the env file), and
restart. Agents keep working as long as the **enroll** token is unchanged.
