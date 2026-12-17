# Troubleshooting

## `IPv4 forwarding is enabled. No changes made.`

The relay is not running in router mode. Check the process environment:

```sh
cat /proc/$(pidof python3)/environ | tr '\0' '\n' | grep PORTAL_BITRATE
ubus call service list '{"name":"portal-bitrate"}' | grep -A3 env
```

For the procd service, `env` must be passed in **one** list:

```sh
procd_set_param env PORTAL_BITRATE_ROUTER_MODE=1 PYTHONUNBUFFERED=1
```

Two separate `procd_set_param env ...` lines overwrite each other (only the last
one survives). For manual runs use `PORTAL_BITRATE_ROUTER_MODE=1 python3 ...`.
The `portal-bitrate` CLI exports the variable for you.

## `ERROR: ` with `_queue.Empty` in the log

The guardian child did not report `GUARD_READY` in time. On small routers a cold
Python + scapy start needs 40–60 s. The port already raises the timeout to 90 s;
if it still happens, run `python3 -m compileall -q /usr/lib/portal-bitrate/`
and check available RAM (`free -m`).

## Two relays at once, or `portal-bitrate session` does not stop the service

Do not mix a manual `run`/`session` with the procd service. On conflict, clean up:

```sh
/etc/init.d/portal-bitrate stop
for p in $(ps w | grep '[p]ortal_auto' | awk '{print $1}'); do kill -TERM $p; done
sleep 20
rm -f /var/run/portal-lab-capture.lock
nft delete table inet portal_bitrate_guard
/etc/init.d/portal-bitrate start
```

## Portal cannot reach the PS5 at all (mid-session freeze, then no connection)

The relay was killed without running its recovery handler, so the Portal's ARP
entry for the PS5 still points at the relay host.

```sh
portal-bitrate repair      # corrective ARP + guard table removal
```

ARP entries also expire by themselves (tens of seconds). A leftover guard table
only blocks the `Portal → PS5` direction and never affects `PS5 → Portal` video.

## Downlink wedged at MCS0 while the uplink is fine (client firmware)

Symptom: the stream drops to 720p/360p, the client's uplink rate stays at MCS9
(hundreds of Mbit/s) but its **downlink** shows `TX: 15.0 MBit/s, VHT-MCS 0,
40MHz`, and `iwpriv <iface> stat` counts hundreds of `Tx fail` per second. The
Portal also shows its globe/network warning because its connectivity check
fails on the lossy link.

Observed on a PlayStation Portal after a system update; reproducible with the
relay disabled, so it is not the relay. Restarting the console, disconnecting and
reconnecting the client, and `wifi reload` did not clear it — on the MTK driver
even `wifi down/up` is a no-op. Only **changing the channel (or HT mode) and
changing it back** re-initialises the radio.

Mitigation shipped in this repo: [`openwrt/portal-wifi-watchdog`](../openwrt/portal-wifi-watchdog)
samples every 5 s. A sample counts as bad only when the station's downlink is
below 100 Mbit/s **and** the AP is actually sending data (≥150 KB per 5 s), so an
idle Portal is never mistaken for a stuck one. Six consecutive bad samples
trigger a channel toggle (`36↔40` or `149↔157`, then back); if that does not
help, the next trigger falls back to an HT-mode toggle. Cooldown 5 min, every
recovery is logged:

```sh
/etc/init.d/portal-wifi-watchdog enable
/etc/init.d/portal-wifi-watchdog start
cat /var/lib/portal-bitrate/wifi-watchdog.log   # recovery history
logread | grep portal-wifi-watchdog             # syslog
```

Each recovery costs ~30–40 s of reconnection.

## The device cannot see the Wi-Fi network at all (5 GHz channel support)

Some PlayStation hardware only scans **UNII-1/2A (channels 36–64)**. If the router
advertises 5 GHz on **UNII-3 (149–161)**, those devices show no SSID at all, sit
without an IP, and the console appears "connected but no internet" in its network
settings. Move the AP back to a 36–64 channel before debugging anything else:

```sh
iwinfo rax0 info | grep Channel      # what the AP uses now
uci set wireless.<5g-iface>.channel='36'
uci commit wireless && wifi reload
```

Changing the channel drops every client, including the Portal; reconnect it.

## Strong neighbouring AP on an adjacent channel

A quiet-looking channel can still be destroyed by a loud neighbour. Measure the
retransmission counters while the network should be idle:

```sh
iwpriv rax0 stat | grep -E "Tx fail|Rx with CRC"
# sample twice, 10 s apart:
c1=$(iwpriv rax0 stat | awk -F'= ' '/Rx with CRC/{print $2}' | cut -d, -f1); sleep 10
c2=$(iwpriv rax0 stat | awk -F'= ' '/Rx with CRC/{print $2}' | cut -d, -f1); echo $((c2-c1))
```

- under ~100 per 10 s: fine
- several hundred: noticeable jitter
- thousands: the airtime is being flushed

Find the offender with `iwinfo rax0 scan` (look at `Signal` next to `Channel`).
Fix by moving the router's channel ≥500 MHz away from the strong neighbour, or by
narrowing the link from 80 MHz to 40 MHz (fewer MHz exposed to the neighbour, at
the cost of PHY rate: 433 → 200 Mbit/s on a 1-stream Portal — still ample for a
65 Mbit/s stream).

**If a client cannot see the channels you would move to** (for example a PS5 that
only scans 36–64), move the *other* router instead of this one: put the loud
neighbour on 149–161 and keep this AP on 36–48. Measured on a real deployment:
`Rx with CRC` went from 2423 per 10 s to **1 per 10 s** after moving the
neighbouring router from ch64 to ch149, without touching the client.

## Portal shows a "network warning" icon although streaming works

A small warning icon in the Portal's top-right corner can appear while the stream
itself is fine. Check the relay first (`portal-bitrate status`): if the relay is
not running, it cannot be the cause.

The most common non-relay cause is **half-open IPv6 on the LAN**: the router
advertises IPv6 addresses to clients (ULA prefix / router advertisements) but has
no IPv6 uplink or default route. Clients prefer IPv6, their reachability checks
fail, they fall back to IPv4 — and the device may keep a warning indicator even
though IPv4 works.

Check on the router:

```sh
ip -6 addr show dev br-lan | grep 'inet6'      # a 2xxx/3xxx or fd.. address?
ip -6 route show default                        # empty = no IPv6 uplink
uci show network | grep -E 'ula_prefix|ip6assign'
uci show dhcp.lan | grep -E "\.ra=|\.dhcpv6="
```

If an address is advertised but there is no IPv6 default route, disable IPv6 on
the LAN (it only adds fallback noise when the WAN is IPv4-only):

```sh
uci -q delete network.globals.ula_prefix
uci -q delete network.lan.ip6assign
uci set dhcp.lan.ra='disabled'
uci set dhcp.lan.dhcpv6='disabled'
uci set dhcp.lan.ndp='disabled'
uci commit network; uci commit dhcp
ip -6 addr del <advertised-prefix>::1/60 dev br-lan 2>/dev/null
/etc/init.d/dnsmasq restart; /etc/init.d/odhcpd restart
```

Then toggle Wi-Fi on the Portal so it drops the stale IPv6 address. `detect.sh`
reports this as a warning (`ipv6_half_open: true`).

Other causes worth checking, in order: CPU saturation on the router (see the
stutter section above), a 20 MHz Wi-Fi fallback on the Portal, and a weak PS5
RSSI.

## Service fails after a reboot: "Run a successful baseline with this config/version first"

`/var` is tmpfs on OpenWrt, so the runtime copy of the baseline receipt is lost on
every reboot. This port keeps a second copy in
`/etc/portal-bitrate/auto-baseline.json`, and the init script refuses to start
(returns non-zero instead of crash-looping) when neither copy exists.

If both copies are gone — after a firmware upgrade, a `--purge`, or after editing
`module/*.py` (the fingerprint changes) — simply re-run the baseline:

```sh
portal-bitrate baseline --seconds 240
```

## `modified_packets_including_retransmits` stays 0

The captured startup packet does not match the recorded layout. Upstream
verified one Portal firmware layout (7.1.7); other firmware may differ. Nothing
is corrupted, but no bitrate change is applied. Options: try a different
`--profile`, or wait for upstream layout reports.

## `run` refuses to start: "Previous relay recovery is unconfirmed"

A previous crash left `recovery-required` in the runtime dir. Run:

```sh
portal-bitrate repair
```

## Baseline receipt is rejected after editing the code

The receipt (fingerprint) covers `portal_auto.py`, `portal_auto_platform.py`,
`portal_active_probe.py`, `portal_windows_network.py`, `protocol.py`. Any edit
invalidates it — re-run `portal-bitrate baseline` after modifying these files.

## Portal resolution drops to 720p/360p and stutters

Work through these in order — the relay is usually **not** the cause:

1. **CPU saturation on the router.** On OpenClash routers:
   - disable streaming auto-select: `uci set openclash.config.stream_auto_select=0 && uci commit openclash && /etc/init.d/openclash restart`
   - close any open LuCI **OpenClash** page in a browser (it spawns periodic
     network checks that push CPU to 80–100 %),
   - verify: `cat /proc/loadavg` should be well under 1.0 when idle, and
     `ps w | grep -c '[c]url'` should be small.
2. **Wi-Fi negotiation.** Check the Portal's negotiated rate on the AP:

   ```sh
   iwinfo rax0 assoclist
   ```

   A rate of ~78 Mbit/s (`20MHz`, `NSS 1`) means the Portal fell back to a
   narrow channel — disconnect/reconnect its Wi-Fi, or reboot the Portal.
3. **Weak PS5 signal.** The PS5 is the video sender; a PS5 RSSI of −65 dBm or
   worse plus a busy 2×2 radio (Portal + phone + …) caps the stream. Wire the
   PS5 to the router LAN if possible.
4. **Continuous relay overhead.** Prefer `portal-bitrate session` (bounded)
   over the permanent service on weak CPUs.

## Check that the scoped table is gone after stopping

```sh
nft list table inet portal_bitrate_guard   # expect: No such file or directory
ls /var/run/portal-lab-capture.lock        # expect: not found
```

If present after a hard kill, `portal-bitrate guard` removes the table and
`portal-bitrate repair` resets everything.
