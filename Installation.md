# Installation

You only install the **hub** once. Everything else (agents) is added from the
dashboard — see [Onboarding Hosts](Onboarding-Hosts).

## Requirements

- One always-on Linux box for the hub (a NUC, Pi, spare PC, or VM).
- The `autormm-server` binary — from a [release](https://github.com/Paco5687/autormm/releases)
  or built with `make build`.

## 1. Run the hub

```bash
autormm-server
```

On first run it:

- generates and **saves** its admin + enroll tokens (so they survive restarts),
- turns on the history database,
- prints a banner with the **dashboard URL** and **admin token**.

```
┌───────────────────────────────────────────────────────────┐
│  autormm is ready                                           │
│  Dashboard:   http://<hub-ip>:8765                          │
│  Admin token: ••••••••••••••••••••••••••                    │
└───────────────────────────────────────────────────────────┘
```

Copy the admin token — you'll paste it into the dashboard.

## 2. Keep it running

Use the provided systemd **user** service so it starts on boot:

```bash
./deploy/install-server.sh --bin dist/autormm-server
# installs the binary + systemd unit, generates tokens, enables the service
```

Or wire it up manually with `deploy/systemd/autormm-server.service` and
`deploy/systemd/server.env.example`.

## 3. Open the dashboard

Browse to `http://<hub-ip>:8765`, click the **🔑** icon, and paste the admin
token. See the [Dashboard Guide](Dashboard-Guide).

## Where should the hub live on the network?

Run it as plain **`IP:port` on your LAN** — no reverse proxy needed. It grants
full control of every enrolled host, so **never expose it directly to the
internet**. To reach it from outside your network, use a zero-trust overlay —
see [Remote Access](Remote-Access).

## Data & config locations

| What | Path |
|------|------|
| Tokens / config (auto) | `~/.config/autormm/autormm.json` |
| History + scripts DB | `~/.config/autormm/autormm.db` (or `--db <path>`) |

## Useful flags

| Flag | Purpose |
|------|---------|
| `-addr` | listen address (default `:8765`) |
| `-db` | SQLite path for history + scripts (on by default) |
| `-alert-cpu` / `-alert-mem` / `-alert-disk` | alert thresholds (percent) |
| `-notify-webhook` / `-notify-ntfy` / `-notify-discord` | alert destinations |
| `-tls-cert` / `-tls-key` | optional built-in TLS |
