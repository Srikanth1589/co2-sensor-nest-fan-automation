# IKEA ALPSTUGA CO2 → Nest fan automation

Drive a Nest thermostat's HVAC fan from an IKEA ALPSTUGA air-quality sensor's
CO2 reading, using a Raspberry Pi as the Matter controller and a Seeed XIAO
ESP32-C6 as the Thread border router — all local, no cloud, no Home Assistant
Cloud, no subscription.

**What it does:** when a room's CO2 rises above 1000 ppm, that room's Nest fan
turns on; when it falls below 800 ppm, the fan turns off. (The fan only
recirculates air — it does not lower CO2 by itself. Fresh air does that. The
point is circulation and a visible, automatic response to stuffy air.)

![CO2 dashboard](images/co2-dashboard.svg)

*Example dashboard view (room names genericized). Each room card shows the
live CO2 reading against the 800 / 1,000 ppm fan thresholds and whether that
room's fan is running.*

## Architecture

```
ALPSTUGA sensor (Matter over Thread, battery-free, mains USB-C)
        │  Thread (channel 25)
        ▼
XIAO ESP32-C6  ── Thread border router (ESPHome / OpenThread)
        │  IPv6 over Wi-Fi
        ▼
Raspberry Pi 3 ── matter-server (matter.js) + Bluetooth for commissioning
        │  WebSocket (port 5580)
        ▼
Home Assistant ── Matter + Thread integrations, automations
        │  Smart Device Management API
        ▼
Nest Learning Thermostat (3rd gen) ── fan on / off
```

Why three boxes instead of one? Each piece does the job the others can't:

- **The Pi** is the Matter controller. It needs real Bluetooth for
  commissioning and a Linux network stack that can route to the Thread
  network. A VM can't do this (its sandbox blocks the multicast discovery
  the final commissioning step needs), and macOS refuses the BLE connection
  ("UUID not allowed").
- **The C6** is the Thread border router. It has an 802.15.4 radio, which
  neither the Pi nor a Wi-Fi/BLE-only board has.
- **Home Assistant** owns the automations and the Nest integration. It does
  not need to be on the same LAN as the Pi — it reaches the Matter server
  over a WebSocket.

## Hardware

| Piece | What we used |
|---|---|
| Matter controller | Raspberry Pi 3 Model B, Raspberry Pi OS 64-bit, Wi-Fi |
| Thread border router | Seeed Studio XIAO ESP32-C6 |
| Sensors | IKEA ALPSTUGA air-quality monitor (E2495), Matter 1.3 over Thread — CO2, PM2.5, temperature, humidity |
| Thermostats | Nest Learning Thermostat (3rd gen), via the Smart Device Management API |
| Home Assistant | Core 2026.11, on its own machine/VM |

## Part 1 — The Pi (Matter server)

### 1. Flash Raspberry Pi OS 64-bit

Use Raspberry Pi Imager: 64-bit OS, SSH enabled, Wi-Fi configured. Give the
Pi a few minutes on first boot — it can look dead on the network for a while
before it settles.

### 2. Install Node 24 and matter-server

matter-server needs **Node ≥ 22.13**. The OS's default apt ships Node 18,
which is too old — do not use plain `apt install nodejs`. Use NodeSource:

```bash
uname -m            # expect aarch64 (confirms 64-bit OS)

curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs
node --version      # expect v24.x

mkdir -p ~/matter-server && cd ~/matter-server && npm install matter-server
```

Test it in the foreground first:

```bash
./node_modules/.bin/matter-server --storage-path ~/.matter-server --port 5580 --bluetooth-adapter 0
```

Expect `Matter Controller started`, `Found 0 nodes`, and
`Webserver listening on http://0.0.0.0:5580`. Ctrl+C, then make it
auto-start — a foreground terminal process will die overnight.

### 3. Systemd service

`/etc/systemd/system/matter-server.service` (see `pi/matter-server.service`):

```ini
[Unit]
Description=Matter Server (matter.js)
After=network-online.target
Wants=network-online.target

[Service]
User=pi
WorkingDirectory=/home/pi/matter-server
ExecStart=/home/pi/matter-server/node_modules/.bin/matter-server --storage-path /home/pi/.matter-server --port 5580 --bluetooth-adapter 0
Restart=on-failure
RestartSec=10
AmbientCapabilities=CAP_NET_RAW

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now matter-server
sudo systemctl status matter-server
```

`AmbientCapabilities=CAP_NET_RAW` is the durable form of a permission the
server needs: it opens a raw Bluetooth HCI socket, and as a non-root user it
can't without it. The quick-and-dirty form is
`sudo setcap cap_net_raw+eip $(which node)`, but that is silently lost when
Node is upgraded. Prefer the systemd line.

### 4. Accept the route to the Thread network (the root cause of our hardest bug)

The border router announces a route to the Thread network (a `fd00::/64`
ULA prefix) via router advertisements. By default the Pi **ignores** that
route, so matter-server can pair a sensor over Bluetooth but can never reach
it over Thread afterward. Commissioning then fails at the very last step
("operative reconnection failed") even though everything before it worked.

Fix — `/etc/sysctl.d/60-thread.conf` (see `pi/60-thread.conf`):

```ini
net.ipv6.conf.all.accept_ra_rt_info_max_plen = 64
```

This persists across reboots. It was the single root cause behind two
failed commissioning attempts that otherwise looked identical to the
successful BLE half of the same attempts.

Also set `accept_ra = 2` (all + wlan0) so the Pi keeps accepting router
advertisements while IPv6 forwarding is on — see §6.

### 5. Bluetooth gotchas

- If `hciconfig` shows `hci0` DOWN or `rfkill` reports a soft block:
  `sudo rfkill unblock bluetooth && sudo hciconfig hci0 up`.
- npm 11 blocks install scripts by default, so the BLE native binding
  (`@stoprocent/bluetooth-hci-socket`) may never build — the server then
  fails commissioning with an instant "Unknown error". If the binding is
  missing, the durable fix is to install a compiler toolchain
  (`sudo apt install -y build-essential python3`) and rebuild it; a
  hand-copied prebuild works but is lost on the next `npm install`.

### 6. Keep IPv6 alive across Wi-Fi reconnects (the Dec 16 outage)

Symptom: both sensors go stale at the same moment and stay stale for
hours, while the border router, Thread network and sensors are all
healthy. Home Assistant still shows the last values, so it looks like
clean, stable air.

Root cause in our build: the Pi's Wi-Fi dropped and reconnected, and
IPv6 on `wlan0` stayed **off** afterwards. With no IPv6, matter-server
could not reach either sensor over Thread. Nothing was wrong with the
sensors — the controller had lost the road to them.

Fixes, in order:

1. Make the Wi-Fi connection manage IPv6 automatically
   (NetworkManager `ipv6.method auto`, EUI-64 addressing; in netplan
   terms `dhcp6: true` on the Wi-Fi connection). Back up
   `/etc/netplan/`, NetworkManager connections and `/etc/sysctl.d/`
   before editing.
2. Turn Wi-Fi power saving **off** on the Pi's connection
   (`802-11-wireless.powersave 2` in NetworkManager terms — verify in
   the kernel log that power saving is actually off). A border-routing
   controller should not nap its only network link.
3. Keep the sysctl settings from §4 (`accept_ra_rt_info_max_plen=64`,
   `accept_ra=2`) so the Thread route is re-learned after reconnects.

Verify by forcing the failure: disconnect and reconnect the Pi's Wi-Fi,
then confirm IPv6 addresses and the Thread route (`ip -6 route`) come
back on their own and sensor values start changing again. Then soak:
log sensor freshness every 15 minutes for 48 hours. Judge freshness by
**values changing**, not by entities existing — after a Home Assistant
restart, stale values are re-asserted with fresh timestamps and will
fool a naive watchdog.

## Part 2 — The C6 border router

Flash with ESPHome (`esphome run c6-border-router.yaml`). The full config is
in `esphome/c6-border-router.yaml`; the essentials:

- **Custom partition table** (`esphome/c6-partitions.csv`): the default app
  slots are too small for a Thread build. Each OTA slot is grown and SPIFFS
  shrinks to compensate.
- **Thread network:** pick a name, channel, PAN ID, and let ESPHome generate
  (or set your own) network key, extended PAN ID, PSKc, and mesh-local
  prefix. `force_dataset: true` makes the C6 always boot onto exactly this
  network — that matters, because the dataset Home Assistant hands to a
  sensor during commissioning must match the network the border router is
  actually running.
- **Channel choice matters.** Thread channel 15 sits inside Wi-Fi channel 5
  (2.425 GHz vs 2.432 GHz). Our sensor's Thread scan came back empty a foot
  from the border router on channel 15. Moving to channel 25 fixed it.
  Check which Wi-Fi channel your 2.4 GHz network uses and pick a Thread
  channel well clear of it.
- **Drive the antenna switch pins.** The XIAO ESP32-C6 routes its radio
  through an RF switch (FM8625H) between the onboard ceramic antenna and
  the U.FL external-antenna connector. **GPIO3 LOW powers the switch**
  (a boot pull-up leaves it unpowered) and **GPIO14 LOW selects the
  ceramic antenna** (HIGH selects U.FL). The Arduino core drives these
  pins automatically; ESP-IDF and ESPHome do not. Without them the board
  still works — Wi-Fi and Thread both come up — but at badly reduced
  range, which presents as both sensors flapping together while the
  border router itself looks reachable. Add the `on_boot` block and
  GPIO outputs from `esphome/c6-border-router.yaml` (priority 800,
  GPIO3 low, 100 ms, GPIO14 low for ceramic / high for external).
- **Don't run the Bluetooth proxy on the C6** if the Pi handles Bluetooth.
  The C6's single radio doing Wi-Fi + Thread + BLE scanning at once is a
  real contention risk, and the proxy is unnecessary once the Pi is the
  commissioning host. (Our BLE proxy attempts failed 8 times before we
  retired that path.)

```yaml
openthread:
  border_router: {}
  channel: 25
  network_name: <your-thread-network-name>
  network_key: <generate-your-own>
  pan_id: <generate-your-own>
  ext_pan_id: <generate-your-own>
  pskc: <generate-your-own>
  mesh_local_prefix: <generate-your-own>
  force_dataset: true
```

Keep `secrets.yaml` (Wi-Fi password) and any dataset file with the network
key out of version control — see `.gitignore`.

## Part 3 — Home Assistant

### Point Matter at the Pi

Add a Matter integration entry pointing at the Pi:
`ws://<pi-ip>:5580/ws`. Verify with a `matter/set_thread` call (or by
commissioning a device) — a "loaded" entry alone doesn't prove a live
connection.

### Thread dataset: the duplicate-discard trap

Home Assistant stores Thread datasets keyed by extended PAN ID and ordered
by active timestamp. If you change only the channel (same network, same
keys, same timestamp), HA treats the new dataset as a **duplicate and
discards it** — `thread/add_dataset_tlv` returns `{"result": "discarded"}`.
Meanwhile HA keeps pushing the old channel to the Matter server, which
overwrites the new one.

If you hit this: stop Home Assistant, back up
`.storage/thread.datasets`, replace the channel in the stored TLV in place
(keeping the same entry ID), and start HA again. Verify with
`thread/list_datasets` — the preferred dataset should show the new channel
and the old one should be gone. After that, HA can no longer push the old
channel back.

### Pairing the sensors

- Factory-reset the sensor first (hold the system button until the red LED
  stops blinking, then the white LED pulses for a 15-minute pairing window).
  A sensor half-paired to a previous Matter fabric must be reset — a new
  fabric will not adopt it.
- Commission through the Matter server (in our case via Home Assistant's
  `matter/commission` with the sensor's setup code from its label).
- **Restart matter-server before each pairing.** Every factory reset gives
  the sensor a new Bluetooth address, and the server keeps trying the old,
  dead address — which looks like a BLE timeout. This is a habit, not a
  config change.
- The border router must be powered and on the Thread network during
  pairing, or commissioning fails at the last step (the sensor joins Thread
  and the controller can't find it there).

## Part 4 — The automations

`home-assistant/automations.yaml` has one automation per room. The pattern:

```yaml
- id: <uuid>
  alias: <Room> CO2 fan control
  description: 'CO2-driven HVAC fan: on at 1000 ppm, off at 800 ppm'
  triggers:
  - trigger: numeric_state
    entity_id: sensor.<your-co2-sensor>
    above: 1000
    id: co2_high
  - trigger: numeric_state
    entity_id: sensor.<your-co2-sensor>
    below: 800
    id: co2_low
  actions:
  - choose:
    - conditions:
      - condition: trigger
        id: co2_high
      sequence:
      - target:
          entity_id: climate.<your-thermostat>
        data:
          fan_mode: 'on'
        action: climate.set_fan_mode
    - conditions:
      - condition: trigger
        id: co2_low
      sequence:
      - target:
          entity_id: climate.<your-thermostat>
        data:
          fan_mode: 'off'
        action: climate.set_fan_mode
  mode: single
```

Two things to know:

- **Hysteresis is the point.** On at 1000, off at 800 — not a single
  threshold — so the fan doesn't chatter as CO2 wobbles around one number.
- **A restart can trip the off-leg.** When a sensor comes back from
  `unavailable` with a value already below the off-threshold, the
  numeric-state trigger fires. Harmless if the fan was already off, but
  don't restart the Matter server while you're watching for a genuine
  off-transition — it muddies the test.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| No commissionable device discovered | `hci0` down / rfkill soft-blocked | `rfkill unblock bluetooth`, `hciconfig hci0 up` |
| Instant "Unknown error" on commission | BLE native binding never built (npm 11 blocks install scripts) | Install toolchain, rebuild the binding |
| BLE adapter "unknown" instead of "poweredOn" | No permission to open the HCI socket | `AmbientCapabilities=CAP_NET_RAW` in the systemd unit |
| BLE pairing works, then "operative reconnection failed" | Pi ignores the Thread route; or border router unplugged | `accept_ra_rt_info_max_plen=64` (see Part 1 §4); check the border router is powered |
| BLE PASE connect timeout, every time | Server is trying a stale Bluetooth address from before a factory reset | Restart matter-server before each pairing |
| Thread scan empty, sensor next to the border router | Thread channel overlapping your Wi-Fi channel | Move Thread to a clear channel (we went 15 → 25) |
| HA keeps pushing the old Thread channel | Same ext PAN + same timestamp = HA discards the new dataset | Replace the TLV in `.storage/thread.datasets` in place (see Part 3) |
| `climate.set_fan_mode` accepted but fan stays off | First call sometimes doesn't take | Retry the call; then confirm `fan_mode` in the state |
| Both sensors stale for hours, border router reachable | Pi lost IPv6 after a Wi-Fi reconnect; controller can't reach Thread | Re-enable IPv6 on wlan0, set ipv6.method auto / dhcp6, Wi-Fi powersave off (Part 1 §6) |
| Both sensors flap together, border router pings fine | XIAO antenna switch unpowered (GPIO3/GPIO14 not driven) | Add the on_boot GPIO block (Part 2) |
| Sensor values look stable and healthy but never change | Stale values re-asserted after an HA restart | Judge freshness by value change in recorder history, not last_updated |

## What didn't work (and why)

- **Matter server in a VM with a BLE proxy:** BLE commissioning succeeded,
  operative reconnection failed — the VM sandbox blocks the multicast/mDNS
  discovery the final step needs.
- **Matter server on a Mac with local Bluetooth:** macOS refuses the BLE
  connection ("UUID not allowed").
- **BLE proxy on the C6:** the handshake timed out ~20 s eight times even
  with the sensor touching the board — most likely the single radio doing
  Wi-Fi + Thread + BLE at once.
- **A Wi-Fi/BLE-only ESP32 board as Thread hub:** no 802.15.4 radio, so it
  physically cannot be a border router.

## Future upgrades

### Fewer boxes
- **One box instead of three.** Run Home Assistant OS on an always-on machine
  on the home LAN (Home Assistant Green, an N100 mini PC, or a Pi 4/5) with a
  USB Thread radio (Home Assistant Connect ZBT-2). HA OS's built-in Matter
  server and OpenThread Border Router replace the Pi, the C6 and the VM, and
  pairing moves to the HA phone app. Cost: re-pair the sensors once and
  re-create the Nest integration and automations.
- **Or keep the Pi, retire the C6.** A USB Thread dongle on the Pi running
  OTBR gives Thread a dedicated radio instead of one shared with Wi-Fi.

### Reliability
- **Reserve the Pi's IP in the router (DHCP reservation).** HA reaches the
  Matter server at a fixed IP; if the Pi's lease changes, everything stops.
- **Back up `~/.matter-server`.** It holds the Matter fabric. Losing it means
  re-pairing every sensor.
- **Improve the C6's Wi-Fi signal** (it sat around −80 dBm): move it closer
  to the router or use the XIAO's external-antenna connector.
- **Build the Bluetooth binding from source** (`build-essential` + rebuild)
  so an `npm install` doesn't silently remove it, and pin the matter-server
  version you've tested.
- **Health alerts.** Notify when a sensor goes `unavailable`, when its
  value has not changed in 30+ minutes (stale, not stable), or when the
  Matter server stops responding, so a dead link doesn't look like clean air.
- **Watch the Pi's IPv6, not just the sensors.** A 15-minute log of
  `ip -6 addr` / Thread route presence catches the Wi-Fi-reconnect
  failure mode in Part 1 §6 before it eats a night of data.
- **Extend the Thread mesh** with a mains-powered Thread device between
  rooms if a far sensor drops off.

### Smarter automation
- **Actually lower CO2.** Recirculation only spreads the air. Drive a fresh-air
  source instead or as well: an ERV/HRV, a bathroom exhaust fan on a smart
  switch, or a "open a window" notification above ~1200 ppm.
- **Use PM2.5 too.** Unlike CO2, PM2.5 *is* reduced by running air through
  the HVAC filter. Add a PM2.5 trigger (e.g. on above 35 µg/m³).
- **Minimum and maximum runtimes**, so the fan doesn't short-cycle and
  doesn't run all night by mistake.
- **Respect manual control.** Only turn the fan off if the automation turned
  it on, rather than overriding a fan someone switched on by hand.
- **Quiet hours** or a lower fan priority at night.
- **Whole-house logic** across multiple sensors: e.g. fan on if any room is
  over the threshold, off only when all rooms are under.
- **Dashboard and history** for CO2 per room, to tune the thresholds from
  real data.

## License

MIT — see `LICENSE`. Use it, adapt it, and if you hit a failure mode not
listed here, a pull request with the symptom and the fix would be welcome.
