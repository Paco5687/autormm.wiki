# autormm

Lightweight, self-hosted **RMM + remote-desktop** for a homelab — a hub, a host
agent, and a browser-based client, in three small Go binaries with no runtime
dependencies.

Start here:

- **[Installation](Installation)** — stand up the hub in one command
- **[Onboarding Hosts](Onboarding-Hosts)** — add machines with a single copy-paste
- **[Dashboard Guide](Dashboard-Guide)** — find your way around
- **[Terminal & Remote Desktop](Terminal-and-Remote-Desktop)** — shell into and view hosts
- **[Scripts & Scheduling](Scripts-and-Scheduling)** — run and schedule scripts fleet-wide
- **[Remote Access (Zero-Trust)](Remote-Access)** — reach your lab from anywhere, safely
- **[Troubleshooting](Troubleshooting)**

## How it fits together

```
  browser ─────►  hub (autormm-server)  ◄───── agents dial out (autormm-agent)
  dashboard        metrics · dashboard          one per monitored host
  & viewer         relay · REST API             (Linux / Windows)
```

- **Agents dial out** to the hub over a single WebSocket — no inbound ports or
  port-forwards on the hosts.
- The **dashboard is your client**: screen sharing and terminals run in the
  browser. A CLI (`autormm-client`) is optional.
- Keep the hub on your LAN (`IP:port`) and reach it remotely through a
  zero-trust overlay — **never put it on the open internet.**
