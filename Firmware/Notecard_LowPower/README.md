# Notecard_LowPower

The firmware for nodes on battery or solar: `Firmware/Notecard` with the
power work applied. Bench-verified on 2026-10-17 (sampling, batching and the
Victron BLE battery readout) and running on node 3. Light sleep has not yet
been measured on hardware; `SLEEP_MODE 2` is the way to confirm it.

On a battery-only node with no charge controller, set `VICTRON_BLE_ENABLED 0`
in `config.h` so the node does not spend a Bluetooth scan every 10 minutes
looking for one.

## What changed

| | Main firmware | This sketch |
| --- | --- | --- |
| Sample interval | 30 s | **60 s** |
| Batch send | every 10 min, 20 readings | **every 20 min**, 20 readings |
| BMV080 duty period | 20 s | **30 s** |
| Between tasks | `delay(100)`, always awake | **light sleep in 5 s ticks** |
| Battery | not measured | **read from the Victron over BLE** every 10 min: `batteryVoltage`, `chargeCurrent`, `solarPower`, `chargerState` |
| Detector | warmup 20 samples, alpha 0.005 | warmup 10, alpha 0.01 - same minutes |

Expected draw drops from ~24 Wh/day to roughly 6, with the charge controller's
own 3 Wh/day now the largest single item.

## Setting it up

1. Copy `config.example.h` to `config.h`, fill in the usual identity, and set
   `NOTEHUB_MODE "periodic"`.
2. In VictronConnect, open the SmartSolar, gear icon, **Product info**, turn
   on **Instant readout via Bluetooth**, then **Show encryption data** and
   copy the 32-character key into `VICTRON_BLE_KEY`.
3. Leave `SLEEP_MODE 1` and `VICTRON_BLE_VERBOSE 1` for the first run.
4. Upload with the serial monitor open.

## What the first run should show

```
Sleep mode:    1 (unless the serial monitor is open)
Battery:       Victron BLE readout
...
[PM] ready - duty cycling, one sample every 30 s
[BATT] scanning for the Victron for up to 4 s...
[BATT] victron adv from c0:..:.. rssi -61: product 0xa05f record 0x01 nonce 1234 raw e1021...
[BATT] 12.43 V, +0.3 A, PV 6 W, today 0.02 kWh, bulk, rssi -61
[SENS] T:21.4°C H:38.2% P:975.1hPa Gas:31.2kΩ PM2.5:2.1 Batt:12.43V 2026-...
[STATUS] up 120 s | ... | batt 12.43V bulk | ... | asleep 0% (0 ticks)
[SEND] Sending 3 readings...
[NC] note.add data.qo: ok, 1 note(s) waiting in that file
[SEND] Queued 3 readings
[NC] sync requested
[NC] sync status: completed {sync-end} | completed 12 s ago | requested 40 s ago
```

The first batch leaves after three readings (about five minutes from boot, as
the two warm-up samples are not buffered), so a `data.qo` event should appear
in Notehub within six or seven minutes of flashing. After that batches go out
every 20 minutes. The boot banner also prints `Last reset:`; anything marked
CRASH or BROWNOUT means the node restarted on its own, which is worth
reporting along with what it was doing just before.

With the monitor open the node does not sleep (`asleep 0%`), which is the
point of mode 1: everything else is exactly as it will run in the field.

**To prove sleep works**, set `SLEEP_MODE 2` once. The serial port drops at
every sleep; reopen the monitor after a minute or two and the status line
should read `asleep 90%` or better. Then put it back to 1 for deployment.

## If something is wrong

| Log says | Meaning |
| --- | --- |
| `key mismatch: advert says the key starts 0x..` | the key in config.h is not this controller's |
| `decoded to nonsense` | key is the right length but wrong; re-copy it |
| `no readout decoded` and no `victron adv` lines | Instant Readout is off, or the node is out of BLE range (~10 m) |
| `not a solar charger record` on every advert | another Victron product nearby; the solar charger will also show |
| `light sleep rejected` | the core refused light sleep; the node falls back to delay and keeps running |
| `asleep` stays at 0% in mode 2 | sleep is being entered and left instantly; report the ticks count |
| `note.add data.qo: ` followed by an error | the Notecard refused the batch; the text is its reason |
| `sync status: ... ALERT: last sync failed` | the modem could not reach Notehub; check the antenna, signal and the product UID in config.h |
| `device.qo` reaches Notehub but `data.qo` never does | the node is restarting before its first batch; see `Last reset:` in the boot banner |

## What to report back

The first ~3 minutes of serial output, plus one status line from later on.
That is enough to see the battery readout, the sample cadence and whether
sleep is happening.

## Motion alert (experimental)

Off by default; set `MOTION_ALERT_ENABLED 1` in `config.h` to try it. Not
yet tested on hardware.

The Notecard's built-in accelerometer counts motion events and reports which
way up it is. Once a minute the node asks. Ten minutes after power-up it
learns its resting orientation and arms. A change of orientation, or
`MOTION_EVENTS_THRESHOLD` motion events within one minute, raises a tamper
alert.

| Moment | Note sent | Severity and signals |
| --- | --- | --- |
| Node moved | `alert.qo`, event `raised` | `fault`, `device_moved` |
| Still moving, every 15 min | `alert.qo`, event `updated` | `fault`, `device_moved` |
| Still for 30 min | `alert.qo`, event `cleared` | the new resting orientation is learned |

These go through the same path as smoke alerts, so the server opens an
incident and sends the incident email with no server change. Each note's
Notehub envelope carries the node's best known location. The `cleared` note
says where the node came to rest. If a smoke or sensor event is already open,
the tamper note is sent as an `updated` carrying the open event's severity,
and no `cleared` is sent, so the tamper note cannot downgrade or close a
real alarm. Each note also carries a `motion` object with the event counts
and the old and new orientations.

`LOCATION_GPS_ENABLED 1` puts the Notecard's GPS in periodic mode. The GPS
then only switches on after the accelerometer sees motion: at most hourly
normally, every 5 minutes while the node is being moved. This needs a GPS
antenna on the Notecard's second u.FL connector. Without it, location comes
from cell towers only, which is often off by a kilometre or more.

Things to watch when testing:
- Wind on a flexible mount may produce motion events. Raise
  `MOTION_EVENTS_THRESHOLD` if it causes false alerts. A change of
  orientation always counts.
- The first `card.motion` reading after arming discards anything counted
  during installation.
