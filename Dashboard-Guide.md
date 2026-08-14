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

## GPU utilisation and VRAM

Hosts with an NVIDIA GPU get two extra bars on their card — **GPU** (core
utilisation) and **VRAM** (memory in use, shown in bytes since that is the
number you want when deciding whether a model fits). Hover either for the card's
name, full memory figures and temperature. Machines with more than one card get
a numbered pair of rows each.

Hosts without a GPU show nothing at all: the agent omits the field entirely
rather than reporting zeroes, so the cards stay uncluttered across a mixed
fleet.

**What counts as "has a GPU"** is whether `nvidia-smi` is on the host's PATH,
which the NVIDIA driver installs — the CUDA toolkit is not required. Nothing is
launched on hosts without it, so this costs nothing on the rest of the fleet. A
machine that gains a GPU or a driver later starts reporting on its next sample
without restarting the agent.

Only NVIDIA is supported today; AMD and Intel report nothing.

## Rebooting a host

Open a host and use **Reboot** in the detail panel's action row. It asks for
confirmation by hostname first — the card grid is a lot of near-identical tiles
and restarting the wrong machine cannot be undone.

- **Windows** gives whoever is signed in a **15-second warning** naming autormm
  as the cause, so unsaved work has a chance.
- **Linux and macOS** restart immediately.

The request is routed through the **elevated helper** when one is installed. An
ordinary user-session agent often is not permitted to reboot at all; when that
happens the host says so and the dashboard reports *cannot reboot* rather than
claiming success for something that did not happen. On Linux a desktop session
is frequently allowed via polkit even unprivileged, so it is tried first.

Every reboot is written to the hub's log as an `AUDIT reboot` line.

(There is a second **Reboot** in the **Patches** row. That one is the same
action but is only offered on platforms autormm can patch, and tells the user at
the keyboard that it is finishing updates.)

## Waking a host (Wake-on-LAN)

An offline host's detail panel shows **Wake**. The hub asks every online agent
on the target's LAN segment to broadcast the standard magic packet for it (and
broadcasts once itself, which covers the case where the hub shares the
segment). The MAC comes from what the host reported while it was last online,
so a machine must have enrolled at least once before it can be woken.

"Sent" is all Wake-on-LAN can ever confirm — the machine is off and cannot
acknowledge anything. The real signal is the host's card going green a minute
or so later.

If it never comes up, the machine itself is almost always why:

- **Wake-on-LAN must be enabled in the BIOS/UEFI** (often "Power On By
  PCI-E/PCI" or "Wake on LAN").
- **The NIC driver must allow it**: on Windows, Device Manager → the adapter →
  Power Management → *Allow this device to wake the computer* + *Only allow a
  magic packet*; on Linux, `ethtool eth0` should show `Wake-on: g` (set with
  `ethtool -s eth0 wol g`).
- **Windows fast startup** (hybrid shutdown) leaves some NICs in a state that
  ignores wake packets after a full Shut Down. Disabling fast startup fixes it.
- Wi-Fi adapters mostly cannot be woken; this is a wired-NIC feature.
- The packet is a broadcast frame, so it does not cross routed segments — which
  is why peers on the host's own LAN do the sending.

## Drive health (S.M.A.R.T.)

Hosts whose agent can read S.M.A.R.T. list every physical drive in the detail
panel — model, health verdict, temperature, wear (NVMe) and power-on years — and
a failing drive raises a red **`/dev/sdX failing`** chip on the card plus an
alert notification, immediately and without a sustain window: sector counts do
not come back down, and this is the alert that has to arrive while the data is
still readable.

**"Failing" deliberately distrusts the drive's own PASSED verdict.** Firmware
routinely reports PASSED right up to the end; reallocated, pending or
uncorrectable sectors (or NVMe media errors / a critical warning) fail the drive
here regardless of what it claims about itself.

Requirements, and why some hosts show nothing:

- **smartmontools installed** (`smartctl` on PATH) — `apt install smartmontools`
  or the Windows installer from smartmontools.org.
- **Privilege to read drives**: the headless/system agent (root) can; a
  user-session desktop agent generally cannot, and reports nothing rather than
  guessing. Storage boxes run the system agent, which is where this matters.

Drives are sampled every **ten minutes**, and queries use smartctl's standby
mode so a **spun-down disk is never woken** for a health check — a sleeping
drive keeps its last reading instead of flapping out of the list overnight.

## Apps

**＋ App** in the header adds anything self-hosted with a web interface —
Jellyfin, Proxmox, a NAS, whatever you run. Name it, give it a URL, and it
appears in an **Apps** strip with a reachability dot. Click the card to open it.

**A full `https://` or `http://` URL is used exactly as written.** Give a bare
hostname instead and the scheme is worked out: **https is tried first**, falling
back to http, and the card links to whichever actually answered. That order
matters — an app serving only https fails outright over http, while one serving
only http usually redirects, so guessing https costs a retry at worst and
guessing http can report a working app as down.

Apps are checked over **HTTP**, not by opening a socket, because "the port is
open" says very little about whether an application is actually serving. Two
consequences worth knowing:

- **Any answer counts as reachable**, including **401** and **403** — an app
  behind a login is running and asking for credentials, and calling that "down"
  would mark most of a homelab as broken. Only a connection that fails outright
  means unreachable.
- A response that is not a success shows its code, so **`HTTP 502`** on a green
  card tells you the proxy is up and whatever sits behind it is not — which a
  bare dot would hide.

**Self-signed certificates are accepted.** They are the norm for self-hosted
things, and refusing them would report every such app as down while proving
nothing: this is a liveness check and none of what it receives is trusted or
shown. Redirects are not followed either — a 302 to a login page is a healthy
app, and chasing it only risks wandering off to an identity provider.

## How the dashboard arranges itself

Hosts and network devices — the two lists that grow, and whose cards get
taller as they report more — share the wide column, stacked. Apps run down a
narrow column beside them: a fixed set of small identical cards that neither
need the width nor change much. Below about 1180px the sidebar drops underneath and everything stacks; on a
phone it is one column throughout.

Column counts are also **capped**, because "as many as fit" stops being right on
a very wide screen: eight hosts across a 4K display would otherwise become one
row of eight cards at their minimum width, which is a lot of sideways scanning
to read one fleet.

**The host grid picks a column count that fills its rows evenly.** An ordinary
grid packs as many cards per row as fit and leaves the remainder on the last
one — eight hosts in a five-wide grid gives five and then three next to a void.
Spreading the same cards over the same number of rows uses that width instead:
eight become four and four, six become three and three.

**Card details are collapsed.** Uptime, memory, network and per-filesystem usage
sit behind **Details** on each card, because that is reference read
occasionally, not at a glance, and showing it always was most of a card's
height. What stays visible is the state dot, name, CPU/memory (and GPU) bars,
the trace, and any alert chips. Expanding is remembered per card while the page
is open, and does not open the host panel.

## Network devices (agentless)

**＋ Device** in the header monitors anything that cannot run an agent —
switches, printers, appliances, the zero-trust connector. The hub probes each on
an interval and shows it in a **Network devices** strip below the host grid,
with alerting through the same notifier as hosts.

Give it a hostname or IP; the port is optional. With no port the hub tries a
handful of common ones (80, 443, 22, 9100, 445, 8006) and the first to **accept
a connection** wins, which covers most management interfaces and printers
without you looking anything up. A port that actively refuses does not end the
scan — it proves the host is alive, but an https-only firewall refusing 80 is
exactly the case where the interface is on a port further down the list.

**When something shows unreachable, the card says why** — `refused`, `timed
out`, `name not found`, `no route` — with the full error in its tooltip. Those
mean different things: *refused* is a live host with nothing on that port (try a
different one), *timed out* usually means a firewall in the way, and *name not
found* is DNS. Remember the probe runs **from the hub**, so it has to be able to
reach the device from where the hub sits — a device on a network the hub cannot
route to will time out however reachable it is from your desk.

**Devices and apps can be edited.** The ✎ on a card reopens the form with its
current settings, and saving updates that entry rather than creating a second
one — which matters for adding SNMP to devices you already monitor.

**Click a device to open its control panel.** The hub works out the link by
**asking the device**, not by reading its port number: once a device answers, it
is fetched over https and over http, and the card links to whichever actually
served. That matters because port numbers lie — an appliance serving TLS on 8080
was previously linked over http and opened a blank page. Self-signed
certificates are fine; they are the norm on appliances and are not verified.

Ports that are not web interfaces (SSH, raw printing, SMB, RDP) give no link at
all rather than opening a browser error, and their cards stay inert.

Where the guess is wrong — a device that answers on one port but serves its
interface on another, or needs a path — set the **control panel URL** when
adding it and that is used verbatim.

**A device on DHCP can be tracked by MAC instead of address.** Its IP is not a
fact you can write down — the lease changes and the entry silently starts
watching whoever inherited the address. Put its **MAC address** in the ＋ Device
form (the hostname/IP field can then be left blank) and the hub finds it on the
network each round and probes wherever it currently sits. The card's subtitle
shows the address it was found at, so it doubles as "what IP did that thing get".

**The hub fills MACs in by itself.** A device watched by address alone has its
MAC recorded the first time it is successfully checked — probing it is what puts
it in the hub's ARP table, so no extra traffic is involved. From then on it
survives its address changing.

A **learned** MAC is a hint rather than a rule. If it cannot be found the device
is still checked at its recorded address, because it was being monitored fine by
address before the hub got clever. A MAC you **typed in** is authoritative, and
not finding it means the device is reported down — that is the protection
against checking whoever inherited an old address. Opening a device's form and
saving adopts a learned MAC as a typed one.

MACs are only learned from devices that **answered**. The ARP entry for an
address that is not responding may belong to whoever holds it now, and binding a
check permanently to the wrong machine is worse than not binding it at all.

This works because the hub shares a LAN with the device: its own ARP table
already knows anything it has spoken to recently, and when a tracked MAC is
missing the hub sweeps the local networks to provoke an entry. Two consequences
worth knowing. It only sees devices on **networks the hub itself is on** — ARP
does not cross a router, so a MAC on another VLAN cannot be found this way. And
when the MAC is nowhere to be found the device is reported **down**, never
checked at its old address, because whatever answers there now is a different
machine.

## SNMP

A TCP check can only say "something answered on port 443", which for a switch,
a printer or a UPS is nearly no information — the switch is reachable while half
its ports are down, the printer is reachable with no toner, and the UPS is
reachable *precisely while* it is running the rack off its battery.

Put a **community string** in the ＋ Device form (usually `public`, and the port
defaults to 161) and the hub polls the device on its normal check interval and
shows what it reports:

- **Switches and appliances** — how many **physical ports** are up out of the
  total. Physical only: a 24-port switch reports ninety-one interfaces once its
  CPU interface and a link aggregate per port are counted, and a firewall adds
  loopback and pflog. Counting them all reported "5 of 53 up" for a switch with
  four things plugged into it. Also
  and **PoE draw against the switch's budget** where it reports it (RFC 3621 —
  note that UniFi switches do not, so their wattage is not read yet).
  A 250W switch quietly filling up is the failure that takes cameras and phones
  down one at a time, so that gets a bar and turns amber at 85%
- **Access points** — how many wireless clients they are carrying. No standard
  MIB carries this, so it comes from Ubiquiti's own and appears on their gear
- **Anything counting octets** — throughput in and out, worked out from the
  interface counters between two polls. It needs two readings, so it is absent
  the first time a device is polled
- **Firewalls, NAS units, anything with Host Resources or UCD** — CPU, memory
  and the fullest filesystem, plus load average. pfSense runs FreeBSD's
  `bsnmpd`, which does not implement the Host Resources processor table, so its
  CPU and memory come from the **UCD** module instead — enable both and the
  readings appear. On pfSense,
  enabling the **MibII**, **Host Resources** and **UCD** modules is what makes
  those appear; **PF** adds the state table, which is the thing a firewall runs
  out of before it runs out of anything else. A state table over 80% full is
  promoted to the front of the card and coloured, since by the time it is full
  it is dropping connections
- **Printers** — the lowest consumable, shown figure-first as `8% Black Toner`
  so the number survives when the name is truncated, plus lifetime page count
  and anything the printer says is wrong with it: jammed, out of paper, door
  open. Some models report levels in units of *percent* with a maximum of -2
  ("no defined limit") rather than as a count out of a capacity; both are read
- **UPSes** — battery charge, estimated **runtime remaining** and **output
  load**, and **ON BATTERY** when it is carrying the load. Interface counts are
  suppressed here: a UPS management card reports a loopback and an ethernet
  port, so "2/2 up" is two words of nothing beside the battery state
- Anything else — system name and uptime

A device's own **Location** field is shown when it is set — "Rack 1 U12" beside
a switch is what tells you which cupboard to walk to. It is optional on every
device that offers it, so a blank one simply shows nothing rather than an empty
row. On UniFi gear, Location and Contact are the two per-device SNMP fields; the
community string is set for the whole site, not on the device page.

**Zero is a reading.** A UPS with nothing plugged into it is at 0% load and a
quiet firewall is at 0% CPU; both draw a bar. A device that did not report a
figure at all shows no bar for it, which is a different thing.

Readings worth acting on are coloured: amber under 25% on a consumable, red
under 10%, red for a UPS on battery or with a low battery, red for a device
reporting every interface down, amber for a state table over 80% full and red
over 90%, amber for a filesystem over 90% or memory over 95%.

**A device that reports readings gets a taller card**, with a bar per
percentage — CPU, memory, disk, state table, battery, each consumable — and a
line underneath for the figures that are not percentages: load average, runtime
remaining, interface counts, uptime. Devices with nothing more to say than "it
answered" stay a single compact row.

**Devices that answer SNMP are listed first** — those with readings at the very
top, then the rest that answer, then everything that only proves it is switched
on. Every card is the same width, and **devices with readings are listed first** so
that each row holds cards of the same shape. A grid stretches every card in a
row to match the tallest, so mixing them would inflate a one-line device to the
height of a firewall reporting four readings.

Hovering any device still gives everything the poll returned.

**v1, v2c and v3 — all read-only.** Pick the version in the ＋ Device form:

- **v2c falling back to v1** (the default when SNMP is on) suits most gear. The
  two are indistinguishable from outside — a v1-only agent simply does not
  answer a v2c request, which looks exactly like a wrong community string — so
  the hub tries both rather than making you find out which it is.
- **v3** replaces the community string with a username and passphrases, and is
  worth choosing where the device offers it. Newer APC network management cards,
  for instance, offer v1 and v3 but not v2c.

For v3 the **security level follows from what you fill in**: both passphrases
means authPriv, auth only means authNoPriv, neither means noAuthNoPriv. It is
not a separate setting, because a poller set to one level and a device set to
another is a failure that reports as "no response". A blank protocol defaults to
SHA and AES rather than the weakest options.

Writing to a device is not possible at all, and polling is off until you
configure it — a community string or a passphrase is a credential, and nothing
should be sending one anywhere it was not told to.

**Credentials are not sent back to the browser.** The device list is fetched
every few seconds by a page that stays open all day, so community strings and
passphrases come back as `••••••`. Leaving that placeholder alone when you save
keeps what is stored, which means editing a device's name cannot silently wipe
its credentials. The consequence: a secret cannot be cleared by emptying the
box — choose **SNMP off**, or remove the device.

## Reading values from a device's JSON

Plenty of hardware has no SNMP but does serve its state as JSON over HTTP —
aquarium controllers, solar inverters, 3D printers, weather stations. The ＋
Device form takes a **status URL** and a list of values to pull out of it, one
per line:

    Tank temp | istat.inputs[name=Tmp].value | °F
    pH        | istat.inputs[name=pH].value
    Ink       | supplies[0].level              | %  | 100

A fourth field is **what the reading is a fraction of**, which draws it as a bar
rather than a figure — 100 for a percentage. Leave it off for anything with no
ceiling: a temperature is not a proportion of anything, and a bar needs
something to be a fraction of.

A fifth field, **`high`**, says a full bar is the good news:

    Health | data[mac=..].satisfaction | % | 100 | high

A bar turns red near the end that means trouble, and which end that is depends
on what is being measured — a full disk and a full battery are the same bar and
opposite news. Left off, the alarming end is the top, which is right for
processor, memory and disk. Say `high` for a signal strength, a battery or a
health score, and it turns red near empty instead.

Paths are dotted: `a.b.0.c` walks objects and arrays. A segment can also select
an array entry by a field — `inputs[name=Tmp]` — which **survives the device
reordering its sensors**, where a path written by position would quietly start
reading a different one.

Values that are numbers are read as numbers even when the device quotes them,
which small hardware routinely does. A reading whose path stops matching is
reported rather than silently dropped, because a probe that broke should not
look like a device that is fine.

**APIs that need a sign-in** are supported too: HTTP basic, a bearer token, or
a sign-in request whose cookies are kept and reused until they stop working. All
three ask for a **username and password** in ordinary fields — the sign-in posts
`{"username":…,"password":…}` and keeps whatever cookies come back. There is a
box for a different body, for an API that names its fields something else; it is
used only when no username is given, and it has to carry the credentials itself.
That last one is how appliance controllers usually work — a UniFi controller
holds the only copy of a smart PDU's per-outlet power and will not part with it
unauthenticated, since those PDUs have no usable SNMP agent of their own.

Credentials never come back to the dashboard: the password, the token and the
sign-in body all read as `••••••`, and leaving them keeps what is stored. A
session is held per device rather than established on every poll, and is renewed
automatically when the controller expires it.

### Presets

**Fill these in from a preset…** writes the whole set for a controller API,
which is worth having because the paths are long, they repeat the device's MAC,
and one wrong character shows up as a silent absence a poll later.

Put the status URL in first — the one already known to work, pasted from a
browser. The sign-in URL is derived from it rather than guessed: a controller
behind UniFi OS serves its API under `/proxy/network` and signs in at
`/api/auth/login`, while a self-hosted one does neither, and picking wrong is
the one thing that reliably wastes an afternoon. Then fill in the sign-in,
ideally with a **read-only account** rather than the one you administer with.

The device's MAC is not a nicety here: a controller answers for every device it
has adopted in one document, and the MAC is the only thing that picks one out.

The presets cover smart PDUs, switches and access points. What they write is an
ordinary set of value lines, so extend them freely.

### Reading a whole table

`[*name]` reads **every** entry in a list and labels each one by that field,
instead of picking one out. A PDU has twenty outlets, and the line the PDU
preset writes reads all of them:

    Outlets | data[mac=..].outlet_table[*name].outlet_power | W

They are drawn together as two dense columns, busiest first — twenty outlets
have to cost about as much card as four sensors, or the card stops being worth
glancing at. Entries reporting zero are named on a single line rather than given
a row each: an outlet at zero is worth keeping, because a pump that stopped
looks exactly like that, but it does not deserve the space. Entries that do not
carry the value at all — a PDU's USB outlets report no wattage — are left out.

This also works for anything else that comes as a list: printer supplies, drive
bays, sensor banks — and switch ports, which is where it earns its keep on a
switch that has no PoE to report:

    Ports | data[mac=..].port_table[*name].bytes-r | B/s

**Large figures are shortened.** Device counters are raw — a port's throughput
arrives as bytes per second, its lifetime traffic as a plain count of bytes —
and printed literally that is `622343.54B/s`, which is a wall of digits nobody
reads at ten point. Anything past ten thousand is written with three significant
figures and an SI prefix instead: `622kB/s`, `1.71TB`. A figure that declares a
full scale is left exact, because the number beside a bar is a percentage.

**A UniFi switch reports its PoE draw here and not over SNMP**, whose PoE MIB it
does not implement, so this is the only route to it — per port under
`port_table`, and for the whole switch under `total_used_power`.

For a Neptune Apex the status document is at `/cgi-bin/status.json` on older
firmware and `/rest/status` on newer ApexOS — a tank temperature next to the
fleet CPU is a perfectly good use of a dashboard.

## The network map

**Map**, beside Discover, draws how everything is connected — read from the
network rather than maintained by anyone, so it cannot drift out of date.

A rack is a tree: a way out at the top, switches under it, everything else
hanging off those. It is laid out as one rather than as a cloud of springs,
which means it looks the same every time you open it and matches the shape you
already have in your head.

**Solid lines are facts, dashed lines are inference.** A link both ends report —
LLDP, or a controller's own uplink record — is a fact about a cable. An address
seen on a port only says traffic from it arrived there, which is usually a cable
and is sometimes three switches away. Drawing them the same would be presenting
a guess as a fact.

**Wireless clients hang off their access points**, on dotted lines — read from
the controller's station list, which is fetched alongside the device list using
the same sign-in. The same bargain as the wired side: a client the hub knows (a
monitored device, a host running an agent) is drawn and named; the rest are a
count on the AP. Nineteen phones as nineteen boxes is a map nobody asked for.

**The rest of the dashboard joins the map.** The controller only describes its
own gear, but the switches see everybody — and the hub already knows most of
those addresses: monitored devices carry a MAC, and every agent reports its
interfaces. So a UPS, a printer or a server appears on the port it actually
hangs off, by name, on a dashed line. Ports that carry a link between switches
claim nothing, since a bridge port sees the address of everything beyond it.

The numbers on a line are the port at each end, which is what turns the picture
into something you can act on at the rack. **+n** on a device counts what was
seen on its ports and matched nothing the hub knows — the ▤ button on its card
lists those too. End devices pack into a grid under their switch; devices that
feed others get the width their subtree needs.

**The map is something you move around in.** Scroll or pinch to zoom — the spot
under your pointer stays under your pointer — drag to pan, double-tap to put the
whole map back. Tap a switch to open its port list. A drag that happens to end
on a box is a drag, not a request.

A device with **no link reported** is one the controller has adopted but nothing
has seen: switched off, unplugged, or on a cable that is not carrying. It sits
in a row of its own and says so, rather than appearing to hang off the row above.

## What is plugged into which port

A device that reads through a controller — a managed switch — gets a **▤**
button on its card. It lists every port with what has been seen on it.

The switch already knows: a managed one keeps a table of which MAC address it
saw on which port, and the controller keeps that alongside the port names its
operator typed. So this is a read rather than an inventory anybody maintains,
and it cannot drift out of date.

Each address is named as well as the hub can manage — the device it is, if it is
one being monitored; the manufacturer otherwise; and the current address either
way. An unnamed port is then genuinely unknown rather than merely unlabelled,
which is the interesting case.

**A port whose device has gone is not an empty port.** The switch remembers what
was last there, and that reads differently from one that never had anything —
the last occupant is shown in italics as a memory rather than an occupant.

Needs the device's **MAC** as well as its controller URL: the controller answers
for everything it manages at once, and the MAC is what picks this switch out.

## Certificate expiry

Any check that reaches a device over **https** — a control panel, an app URL, a
controller API — has its certificate's expiry read off the handshake the hub is
already making. Nothing to configure: the date appears as a note on the card
inside 30 days, becomes a ⚠ inside 14, and stays visible after it passes —
"expired while unplugged" is exactly the surprise this exists to prevent.

Self-signed certificates are reported as such, because "expiring" and "expiring
and self-signed" are fixed by different people. Verification stays off: the
question is the date, not trust. The certificate is read every few hours, not
every check.

## Traffic

**Traffic**, beside Map, ranks every port on every controller-read switch by
what it is carrying right now, with what is on the end of each. Ports carrying
a link to another switch or the gateway are marked **uplink** — their rate is
everything beyond them, not one machine. SNMP-only devices appear as a
whole-device figure, said as such.

This is ports and bytes, not applications: it answers "which link is busy and
what is plugged into it", not "what is the traffic". That half needs flow
export and classification, which this deliberately does not attempt.

## Device logs

**Logs**, beside Map, shows what the devices are saying over syslog — the
firewall, the switches, the NAS: exactly the machines that cannot run an agent
and have the most to announce.

Off unless configured: start the hub with `-syslog :5514` (or
`AUTORMM_SYSLOG=:5514`) and point each device's remote syslog at the hub.
Sources are named from the dashboard's own cards, errors and warnings are
coloured, and the view refreshes while open. Storage is a bounded ring — twenty
thousand messages, a week — because an unbounded log store on a small disk is a
way to lose the hub.

UDP syslog is unauthenticated and trivially spoofed: keep the listener on the
LAN, and read a message as what a device said rather than proof of who said it.
Both the hub's receive time and the device's claimed time are kept — device
clocks are wrong often enough that the difference is itself a finding.

## Browsing what a device exposes

Editing a device that has SNMP configured reveals a **Browse SNMP** section.
Pick a subtree — system, printer, Host Resources, PoE, UPS, Ubiquiti — or type
an OID, and it walks the device and shows what came back.

**Map it** walks much further and reports *columns* rather than every value. A
vendor subtree runs to thousands of entries, and a plain listing gives you the
first four hundred — which is usually a table of interface indices and no help
at all. The map shows each column once, with a count and a few sample values,
which is what tells you where an undocumented reading lives.

This is the tool for "the card shows nothing". It answers the only question that
matters: did the device not reply, or did it reply with something the hub does
not read yet? The second is fixable, and the walk output is what makes it
fixable. Read-only, one subtree at a time, and capped at 400 values.

**A failed poll does not mark the device down.** The device answered its TCP
check; it is SNMP that did not. The card keeps its last good reading and shows a
⚠ beside the name — usually a wrong community string or SNMP not enabled on the
device.

**Tap the ⚠ to see why.** One mark however many things are wrong, and it lists
all of them: a device can have an SNMP failure and a broken reading at once, and
they are separate problems with separate fixes. It stays open until you close
it, and does not open the device. The printer MIB's "will not say"
values are reported as unknown rather than as 0%.

Probes are **TCP, not ICMP**. Raw ping needs privileges the hub should not hold,
and "port 443 answers" says more about a device than "it replies to ping".

**A refused connection counts as reachable.** Something answered — the host is
up and simply not listening on that port. Only silence means gone. Without that
distinction every wrong port guess would page you.

## Removing a host

An offline card carries a **✕**. It forgets the machine and everything keyed to
it — stored samples, alert thresholds, mute window, watched services, alert
state. Left behind, those would be silently reapplied to whatever next took the
same agent id, and a machine inheriting another's thresholds is a bad way to
find that out.

**The agent on the machine is not touched.** Removing a host from a dashboard is
not a request to uninstall software, and on a decommissioned machine there is
nothing left to uninstall. If the agent is still installed somewhere and runs
again, the host reappears — which is the correct behaviour for a machine that
was unplugged rather than retired.

**A connected host cannot be removed**, which is why the ✕ is only on offline
cards. Removing one would be a no-op with a delay on it: the agent re-registers
within seconds. Stop its agent first.

## Fleet actions

**⚡ Fleet** runs one operation across many hosts. Pick who — every online host,
every host of one OS, everything carrying a tag, or a single machine — then
what: check for updates, install updates, or reboot. The selector is resolved by
the hub **at the moment you run it**, so a machine enrolled later is already
covered without anyone revisiting a list.

**Results are per host, failures first.** A fleet action that reported one
verdict would hide the two machines that did not do it, so every host is named
with its own output — including the host that could not get the dpkg lock, which
is the one you actually needed to see.

Only hosts that are online and allow commands can be targeted. Rebooting a
selection asks first, because that is not something to discover you have done.

## Activity (the audit trail)

The **🕘** button lists every privileged act the hub has performed: sign-ins
(including refused ones), shell commands with the command itself, reboots, fleet
actions, and service or process control. Each row names who, what, which host,
and the address they came from.

Actions taken with the standing admin token are attributed to **"admin token"**
rather than to a person, because that token does not identify one — putting a
name there would be inventing it. Requests arriving through a reverse proxy use
the forwarded address, so events are not all attributed to the proxy.

This needs the hub started with `--db`; without one, events are still written to
the hub's log but nothing is kept to browse.

## Watched services

A host's **Alerting** tab takes a comma-separated list of services to watch —
`sshd, docker, plexmediaserver`. When one stops, it raises an alert like any
threshold, and the line under the box shows what the hub last observed.

States are polled from the hub about once a minute over the same channel that
runs commands, so this works with agents already deployed and needs no upgrade
on the host. Two consequences: a service that has **never been polled** raises
nothing, because "not checked yet" must not read as "down"; and an **offline**
host reports no service alerts at all, since it already raises its own and one
problem should not arrive as five.

The same list can be set for a group in the **⚡ Fleet** dialog. Unlike
thresholds, watch lists **union** rather than override — a policy watching
`docker` on every server plus a host watching `plexmediaserver` gives that host
both, because a watch list is a set of independent wants rather than one number
with a single right answer.

## Auto-fix (remediation)

A host's **Alerting** tab can pair a condition with a script: *when docker
stops, run "Restart docker"*. The condition fires, the hub runs the script,
re-checks, and **only alerts if it is still true**. A fix that works produces no
alert at all rather than an alert immediately followed by a resolution, which is
the noise this exists to remove.

Only conditions the host can actually raise are offered — its watched services
plus the CPU, memory and disk thresholds — because a rule that cannot fire here
is a setting that silently never does anything.

**Attempts are bounded**: three per condition per hour. A service crashing in a
loop would otherwise have its restart script run every ten seconds forever. When
the budget runs out the hub stops trying and lets the alert through, and says so
in the trail — silently giving up looks exactly like never having tried. A
condition that recovers gets its budget back, so something misbehaving once a
week is fixed every week.

Every attempt is recorded in **Activity** as `auto-remediation`, with the script
that ran and whether it succeeded. Policies can set a fix for a whole group, and
the host's own setting wins over a policy.

## Finding devices on the network

**Discover** in the Network devices header sweeps the hub's own networks and
lists everything answering, with a name where one can be found, the MAC's vendor,
and the open ports as a hint at what each thing is.

**Naming a device is attempted four ways**, because reverse DNS alone mostly
fails on a homelab — it needs a router registering its DHCP leases and a hub
resolving through that router:

- **reverse DNS**, which is right when it is available
- **mDNS**, which is how Apple devices, printers, Chromecasts and anything
  running Avahi answer for themselves
- **NetBIOS**, which is how Windows and Samba do
- the **MAC's vendor**, which is not a name but makes a device identifiable —
  "Ubiquiti" or "Raspberry Pi" beside an address is something you can go and
  look for, and it needs no network at all

A MAC that is **locally administered** shows as `randomised` rather than a
vendor: it was invented by a hypervisor, a container runtime or a phone
randomising its address, so there is no manufacturer to report. The vendor list
covers the assignments that turn up on a homelab rather than the whole IEEE
registry, which runs to tens of thousands of entries.

If you want proper names everywhere, the real fix is at the router: on pfSense,
enable **Register DHCP leases in the DNS Resolver** and point the hub at pfSense
for DNS. Then reverse lookups answer for every device that takes a lease. Devices already monitored, or with
an agent installed, are dimmed and labelled rather than offered again.

Anything new can be monitored in one click, and is added **by MAC** — a device
found this way is almost certainly on DHCP, so the address it holds today is not
a fact worth writing down. See the DHCP section above for what that means.

The sweep reads the ARP table, which does not cross a router, so this finds
devices on the networks the hub is on and nothing beyond them.

## Alerting policies

The same **⚡ Fleet** dialog sets **alerting thresholds for a group**. A policy
is stored against a selector rather than a machine, and the hub resolves it for
every host that matches.

Layers apply narrowest-wins: `all` → `os:…` → `tag:…` → the host's own settings.
They merge field by field, so a policy can set a disk threshold for every server
while one machine keeps its own CPU number, and **a host you tuned by hand never
gets overwritten by a policy written afterwards**. Where two tag policies match
the same host the order is fixed rather than arbitrary, so a threshold cannot
flap between ticks and make an alert fire and resolve at random.

**Muting is not inherited.** Silencing is an act on one named machine during an
incident; a policy that muted a whole tag would need a way to say "except this
one", which the blank-means-inherit convention cannot express. Mute stays on the
host's own **Alerting** tab.

## Alerting per host

The detail panel's **Alerting** tab overrides the thresholds for one
host, and blank means "use the global setting" — so a Proxmox box that
legitimately sits at 90% memory can stop paging without raising the threshold
for everything else.

**Mute 1h / 8h** silences a host completely, including its offline alert, which
is the one you most want quiet while a machine is deliberately down. The mute
expires by itself; there is no cleanup step to forget.

## Tags

Tags entered at enrolment are now used. The header dropdown filters the grid to
one tag, and scripts and schedules can target a **selector** instead of a single
host:

| Target | Runs on |
|---|---|
| `All online hosts` | every connected host |
| `All linux hosts` | by reported OS |
| `Tagged "prod"` | every host carrying that tag |

Selectors resolve **when the script runs**, not when it was saved — so a machine
enrolled next week is already covered by `tag:linux` without editing anything.
Each host gets its own run record, so results show per-host outcomes rather than
one merged verdict that hides the two that failed. Offline hosts are skipped
rather than counted as targeted.

Tags are free text, so matching tolerates how people actually type them —
`prod, linux`, `Prod Linux` and `office;windows` all work, case-insensitively —
but a tag must match whole, so `tag:lin` will not quietly sweep in every Linux
box.

## Recent problems (host logs)

**Load errors & warnings** on the detail panel tails the host's own log —
Windows Event Log (System + Application, last 24 hours) or `journalctl -p 3..4`
for the current boot. Read on demand rather than collected continuously: this is
the question you ask when something already went wrong.

## Restart pending

A host with staged updates shows a **reboot pending** chip naming what is asking
for it, and a matching line in its details — read from the OS itself, not
guessed from uptime. On Windows that means Component Based Servicing and Windows
Update (plus a pending computer rename); on Debian and Ubuntu,
`/var/run/reboot-required`. Pair it with the **Reboot** button.

**`PendingFileRenameOperations` is deliberately not consulted**, though it is the
first registry key most tools reach for. Browser updaters, antivirus definitions
and ordinary installers write it constantly during normal operation, so a chip
driven by it is on permanently — which is no signal at all. Before **v0.5.79**
it was consulted, and freshly-rebooted Windows hosts kept claiming a restart was
due.

## CPU temperature

Hosts that expose a usable sensor show their CPU temperature next to the CPU bar
(`CPU 52°`). Picking the right sensor takes some care — a real machine reports a
dozen, including NVMe drives and the network adapter, and boards expose
unconnected headers reading absurd values — so autormm prefers each vendor's
package sensor, falls back to the hottest core, and discards implausible
readings rather than displaying them. Most VMs and much of Windows report
nothing, and show nothing.
