# Remote Access (Zero-Trust)

**The golden rule:** autormm grants full control of every enrolled host, so the
hub is a crown-jewel target. Keep it on your LAN as plain `IP:port` and **never
expose it directly to the open internet.**

To reach your lab from outside your network, put a zero-trust overlay in front
of it rather than opening a port. autormm is plain HTTP/WebSocket on a port, so
it works with all of these out of the box — no special configuration.

## Safe by default

The hub **refuses to start if you bind it to a public IP** — it grants
root-equivalent control of every host, so this must never be an accident. If it
listens on all interfaces (`0.0.0.0`, the default) and the box has a public IP,
it logs a warning to make sure that port is firewalled. To deliberately bind a
public address anyway (strongly discouraged), pass `-allow-public-bind` (or set
`AUTORMM_ALLOW_PUBLIC_BIND=1`). The right way to reach the hub from outside your
network is a zero-trust overlay:

## Twingate

1. Deploy a Twingate Connector inside your network (if you don't have one).
2. Add a **Resource** pointing at the hub's `IP:port` (or a DNS alias).
3. Assign it to your group.

Now anyone with the Twingate app (and access) can open `http://<hub-ip>:8765`
from anywhere — no inbound ports opened. Hosts that roam off your LAN can also
reach the hub the same way.

### Adding HTTPS (needed to install the PWA)

Installing the dashboard as an app requires a **secure context**, so a plain
`http://<hub-ip>:8765` address will never offer the install option. The trick is
that you do **not** need to expose anything publicly to get a real certificate:
an ACME **DNS-01** challenge proves domain ownership with a TXT record, so it
issues happily for a name that only resolves inside your network.

Terminate TLS **on the hub itself**. It is tempting to reuse an existing reverse
proxy elsewhere, but if that proxy lives in a DMZ it usually cannot reach the LAN
— and punching a hole so it can is exactly backwards: the hub controls every
enrolled host, so an internet-facing proxy should be the *last* thing granted a
route to it.

On the hub:

```bash
sudo apt install -y nginx certbot python3-certbot-dns-<your-dns-provider>
sudo certbot certonly --dns-<provider> \
  --dns-<provider>-credentials /etc/letsencrypt/dns.ini \
  -d rmm.example.com --deploy-hook "systemctl reload nginx"
```

Then proxy `443` to the hub on loopback. The parts that matter:

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
    listen 443 ssl;
    http2 on;
    server_name rmm.example.com;
    ssl_certificate     /etc/letsencrypt/live/rmm.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/rmm.example.com/privkey.pem;
    client_max_body_size 0;                          # file transfer

    location / {
        proxy_pass http://127.0.0.1:8765;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;   # screen + terminal sockets
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host       $host;
        proxy_set_header X-Forwarded-Proto https;    # hub emits https:// install commands
        proxy_buffering off;                          # don't buffer the video stream
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Point the DNS record at the **hub's private IP** (unproxied — if you use
Cloudflare, that is the grey cloud; an orange/proxied record would try to route
the world to a private address and would also make the name public). Then add a
Twingate Resource for that hostname, assigned to your group, and confirm the
**connector can reach the hub** — a connector stuck on the wrong side of a
network boundary is the usual reason this fails.

Agents are unaffected: they keep dialing `http://<hub-ip>:8765` on the LAN, and
only browsers use the HTTPS name. Verify the whole chain before touching DNS:

```bash
curl -sI --resolve rmm.example.com:443:127.0.0.1 https://rmm.example.com/healthz
```

Worth testing with the overlay **disconnected** too — it should fail. If it
still loads, the name is reachable from somewhere it should not be.

## Tailscale / WireGuard

Put the hub, your client devices, and (optionally) roaming agents on the overlay
network. Reach the hub at its overlay address. This is the simplest option if
you also want traveling agents to phone home.

## Reverse proxy (optional)

A reverse proxy is **not required**. If you want a hostname or TLS termination,
Traefik / nginx / Caddy work fine — `deploy/traefik-autormm.yml` is a LAN-only
example. Do **not** use a reverse proxy as your only barrier to the internet;
put a zero-trust layer or VPN in front regardless.

## Transport security

When traffic leaves a trusted link, run behind TLS — either your reverse proxy /
overlay handles it, or use the hub's built-in `-tls-cert` / `-tls-key`. Agents
verify certificates unless started with `--insecure`.

## Treat tokens like root

The admin and enroll tokens are effectively root over your whole fleet. Guard
them, and rotate them if they leak.
