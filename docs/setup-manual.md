# Habitat Safety Device Setup Manual

Last updated: December 2026. The editable copy lives in the project's Claude Docs; regenerate this file from it.

## Overview

This manual takes a Habitat Safety Device from loose parts to a node that reports to the dashboard on battery power, in about 90 minutes. The device samples the air once a minute for fine particles (PM1, PM2.5, PM10), temperature, humidity, pressure and gas resistance. It checks each sample against its own learned baseline and sends readings over the cellular network every 20 minutes, or immediately when it detects smoke. Between samples the processor sleeps, which is what makes a battery last.

This manual covers the bench prototype only: the circuit board, the two sensors, the cellular modem and a 12 V battery pack. It does not cover the enclosure or solar charging.

If the project does not show readings on the dashboard yet, a project lead first completes the one-time Notehub setup. Then, for each device, you will:

1. Assemble the board.
2. Connect the two sensors.
3. Prepare the battery lead.
4. Install the software on your computer.
5. Power it up and initialize the Notecard.
6. Give the device its own identity.
7. Load the node firmware.
8. Confirm it is reporting.

## What you need

Lay everything out before you start and tick it off.

**Parts**

| Part | Notes |
| --- | --- |
| Fire Detection Device board, rev A | 70 × 52 mm once the side rails are snapped off |
| Arduino Nano ESP32 | With headers |
| Blues Notecard (NOTE-NBGLWX) and its retaining screw | Has a built-in SIM with data included |
| LTE antenna with a u.FL connector |  |
| SparkFun BMV080 particulate sensor (Qwiic), in its white housing |  |
| SparkFun BME688 environmental sensor (Qwiic) | 1 × 1 inch board |
| 7-pin JST-XH to Qwiic cable | For the BMV080 |
| 6-pin JST-XH to Qwiic cable | For the BME688 |
| 12 V battery pack with a 5.5 × 2.1 mm DC output | 3-cell lithium, 9 to 12.6 V. 10 800 mAh recommended |
| DC plug to bare-wire lead, 5.5 × 2.1 mm | Plugs into the battery's output jack |
| Inline fuse holder with a 3 A fuse | The board has no fuse of its own |
| USB-C data cable | Must carry data, not charge only |

**Tools and accounts**

- Computer with Windows, macOS or Linux, and internet access
- Small Phillips screwdriver for the Notecard screw
- Small flat screwdriver for the screw terminal
- Wire strippers
- Multimeter
- The project's Notehub product UID, from the project lead
- A free Bosch account, to download the BMV080 software kit
- For the one-time Notehub setup only: the Notehub account that owns the project, and admin access to the project dashboard

## Before you start

Four rules prevent almost every damaged board.

- **Check battery polarity with a multimeter before connecting it.** Rev A of the board has no fuse and no reverse-polarity protection beyond a clamp diode. A reversed battery shorts through that diode. The inline fuse in Step 3 limits the damage, but only if it is fitted.
- **Attach the antenna before the first power-up.** A cellular modem that transmits with no antenna can damage its radio.
- **Plug and unplug only with the power off.** That means the battery disconnected and the USB cable out, for the Notecard, the Nano and both sensor cables.
- **Push Qwiic connectors straight in, gently.** Their pins bend easily. A bent pin gives an intermittent connection that looks like a software fault and is hard to find later.

Work on a clean, non-metallic surface, and touch a grounded metal object before handling the boards. Keep the battery pack away from anything sharp or hot.

## One-time Notehub setup

A project lead does this once for the whole project. After it, every new device joins on its own, so skip this section if the project already shows readings on the dashboard.

**Create the project**

1. Sign in at notehub.io and click **Create Project**. Name it after the deployment.
2. Open the project's **Settings** and copy its **ProductUID**. It looks like `com.example.you:biobot`. Every device needs it, in Steps 5 and 6.

**Make an ingest key on the dashboard**

3. In the project dashboard, open **API Keys**, click **New key** and choose the scope **Notehub ingest**. Copy the key when it is shown; it is only shown once. This key can deliver sensor data and nothing else.

**Create the route**

A route is how Notehub forwards each device's messages to the dashboard.

4. In Notehub, open the project, then **Routes**, then **Create Route**. Choose **General HTTP/HTTPS Request/Response**.
5. Give it a name, for example `Dashboard ingest`.
6. **URL:** `https://<your API host>/ingest/notehub`. Ask the dashboard administrator for the host name.
7. **HTTP headers:** add a header named `Authorization` with the value ` Bearer  ` followed by the ingest key, with one space after `Bearer`.
8. **Notefiles:** choose **Select Notefiles** and tick the files in the table below. Leave everything else unticked.
9. **Data:** leave it on **JSON** with the default transform, which sends the whole event. Do not switch to body only or a custom transform: the server reads the device, time and location from the full event.
10. Make sure the route is enabled, then save it.

| Notefile | What the device sends in it | Tick it? |
| --- | --- | --- |
| `device.qo` | Registration, once each time the device starts | Yes, required |
| `data.qo` | A batch of readings every 10 minutes | Yes, required |
| `alert.qo` | Smoke alerts, updates and all-clears, sent immediately | Yes, required |
| `_health.qo` | The board's supply voltage, sent by the Notecard itself | Optional, shows voltage on the dashboard |

Ticking all Notefiles also works, because the server acknowledges and ignores files it does not use. Selecting only these keeps Notehub's route logs readable.

**Check the route**

11. After the first device sends its `device.qo` (Step 8), open the route's logs in Notehub. Each delivery should show status **200**. A **401** means the `Authorization` header is wrong. A **404** or a connection error means the URL is wrong.

## Step 1: Assemble the board

The board is a carrier: the Nano ESP32 is the brain, the Notecard is the cellular modem, and the board connects them to power and the sensors.

1. **Remove the side rails.** If the board still has its two narrow strips along the long edges, bend each one gently along its groove until it snaps. Smooth any rough edge with a file.
2. **Fit the Nano ESP32.** It plugs into the two 15-pin headers marked P3 and P4. Put its USB-C connector at the end marked "USB" on the board. Check every pin is in a socket and none hangs off the end, then press down evenly until the Nano sits flat.
3. **Fit the Notecard.** Slide its gold edge into the socket marked J1 at about 30 degrees, label side up, until no gold shows. Press the free end down so its notch sits over the mounting post, then fit the retaining screw. Do not overtighten it.
4. **Connect the antenna.** The Notecard has two small round u.FL sockets. Press the antenna's connector straight down onto the one marked MAIN until it clicks. Leave the other one empty. Lay the antenna cable flat and away from the sensor cables.

The board's external SIM holder (J2) stays empty. The Notecard uses its built-in SIM.

## Step 2: Connect the sensors

Each sensor has its own white connector on the board, and the two take different cables, so they cannot be swapped by mistake.

| Sensor | Board connector | Cable |
| --- | --- | --- |
| BMV080 particulate sensor | P5, 7 pins | 7-pin JST-XH to Qwiic |
| BME688 environmental sensor | P6, 6 pins | 6-pin JST-XH to Qwiic |

1. Push the JST-XH end of each cable into its connector on the board. It only fits one way round; the latch faces the ridge on the connector.
2. Push the small Qwiic end into either Qwiic socket on the sensor. The two sockets on each SparkFun board are connected together, so either one works.
3. Keep both cables as short and direct as you can, and away from the antenna cable.

If you made the cables yourself, check them against the pinout table in the Reference section before powering up. The Qwiic wire colours are black for ground, red for 3.3 V, blue for SDA and yellow for SCL.

## Step 3: Prepare the battery lead

Power enters through the green two-way screw terminal marked P7, labelled 12V and GND on the board. Build the lead now, but do not connect the battery until Step 6.

1. **Find the positive wire.** Plug the DC lead into the battery's output jack. Set the multimeter to DC volts and touch the red probe to one bare wire and the black probe to the other. A reading between +9 and +12.6 V means the red probe is on the positive wire. A negative reading means it is the other wire. Mark the positive wire with tape, then unplug the lead from the battery.
2. **Fit the fuse.** Cut the positive wire about 10 cm from its end. Strip 7 mm from each cut end and join them to the two leads of the inline fuse holder. Crimp, or twist, solder and cover each joint with heat-shrink tubing. Put the 3 A fuse in the holder.
3. **Prepare the ends.** Strip 7 mm from the end of each wire and twist the strands tight. Tin them with a little solder if you can, so loose strands cannot short across.
4. **Connect to the board.** Open both screws on P7. Put the positive wire, through the fuse, into the side marked 12V and the negative wire into GND. Tighten both screws and tug each wire gently to check it is held.
5. **Check once more.** With the battery still disconnected, confirm the positive wire goes to 12V. Getting this right is what keeps the board alive.

## Step 4: Install the software

This is done once per computer. Later devices set up on the same computer skip it.

**Arduino IDE and board support**

1. Install Arduino IDE 2 from arduino.cc.
2. Open Tools, Board, Boards Manager. Search for and install **Arduino ESP32 Boards** (by Arduino). Do not use the similarly named "esp32 by Espressif" package for this board.

**Libraries**

3. Open Tools, Manage Libraries. Install each of these by its exact name, accepting any extra libraries it offers to install with it:
   - Adafruit BME680 Library
   - Adafruit Unified Sensor
   - SparkFun BMV080 Arduino Library (accept the SparkFun Toolkit when asked)
   - Blues Wireless Notecard

**Bosch BMV080 software kit**

The BMV080 library needs files from Bosch that cannot be shared through the project, so each computer downloads them once. Without them, the build stops with `bmv080.h not found`.

4. Download the BMV080 SDK from Bosch Sensortec's BMV080 product page, under Documents. You need to sign in with a Bosch account.
5. Unzip it. Then open your Arduino libraries folder: Documents/Arduino/libraries on Windows and macOS, \~/Arduino/libraries on Linux. Inside it, open SparkFun\_BMV080\_Arduino\_Library.
6. Copy `bmv080.h` and `bmv080_defs.h` from the SDK's `api/inc/` folder into the library's `src/sfTk/` folder.
7. Copy the two `.a` files from the SDK's `api/api/lib/xtensa_esp32s3/xtensa_esp32s3_elf_gcc/release/` folder into the library's `src/esp32s3/` folder.

**Firmware**

8. Download the firmware repository, github.com/wildfirealarm-org/firmware, as a ZIP (green Code button, Download ZIP) and unzip it.
9. You will use two folders from it: `Firmware/diagnostics/notecard_console` in Step 5, and `Firmware/Notecard_LowPower` in Step 7. Keep each folder's contents together and do not rename it: the Arduino IDE needs each `.ino` file to sit in a folder of the same name, next to its other files. Ignore `Firmware/Notecard`; it is the same firmware without sleep, for bench use.

## Step 5: Power up and initialize the Notecard

The Notecard is told which Notehub project it belongs to, then makes its first connection to the cellular network. Doing this before the main firmware proves the modem and antenna work on their own.

The board does not bring out the Notecard's own USB port, so Blues' web terminal cannot reach it. Instead, a small console sketch passes each command you type in the Serial Monitor to the Notecard.

1. **Connect the battery.** Plug the DC lead into the battery's output jack. LEDs on the Nano and the Notecard light up. If the fuse blows, disconnect at once and recheck polarity.
2. **Connect the computer.** Plug the USB-C cable into the Nano and your computer. USB powers the Nano, but only the battery powers the Notecard's modem, so keep both connected from here on.
3. **Load the console.** In the Arduino IDE, open `Firmware/diagnostics/notecard_console/notecard_console.ino`. Choose Tools, Board, Arduino ESP32 Boards, **Arduino Nano ESP32**, then the Nano's port under Tools, Port. Click Upload.
4. **Open the Serial Monitor.** Set it to **115200 baud** and the line ending to **Newline**. Wait for `Notecard console ready`. If it does not appear, press the Nano's reset button once.
5. **Run the commands below in order.** Type or paste each one exactly, then press Enter. In command 2, use your project's product UID.

| # | Command | What it does | A good reply |
| --- | --- | --- | --- |
| 1 | `{"req":"card.version"}` | Checks the Notecard answers | A line containing `"version":"notecard-` and `"device":"dev:` |
| 2 | `{"req":"hub.set","product":"com.example.you:biobot","mode":"periodic"}` | Assigns the Notecard to your Notehub project and lets the modem sleep between syncs | `{}` |
| 3 | `{"req":"hub.get"}` | Confirms the setting was saved | Your product UID and `"mode":"periodic"` |
| 4 | `{"req":"hub.sync"}` | Starts the first connection to Notehub | `{}` |
| 5 | `{"req":"hub.sync.status"}` | Reports progress. Repeat it every 30 seconds | A `"completed"` number and no `"alert":true`, usually within 5 minutes and up to 15 the very first time. Example: `{"mode":"{modem-off}","time":1794104549,"completed":800}` |
| 6 | `{"req":"card.wireless"}` | Shows signal strength | `"bars"` of 2 or more inside `"net"` |

A good reply to `card.wireless` looks like this. The SIM and modem numbers are shortened here; yours will be full length.

```json
{"status":"{modem-off}","mode":"auto","count":2,"net":{"iccid":"8901170427…","imsi":"3101704545…","imei":"8620630701…","modem":"BG95S5LAR08A03_A0.300.A0.300","band":"LTE BAND 12","rat":"emtc","ratr":"\"eMTC\"","internal":true,"rssir":-59,"rssi":-60,"rsrp":-87,"sinr":1,"rsrq":-14,"bars":2,"mcc":302,"mnc":720,"lac":…,"cid":…,"modem_temp":29,"updated":1794104543}}
```

The fields that matter are `"bars"`, with 2 or more being enough, and `"rat":"emtc"`, meaning it is on LTE-M. `{modem-off}` again just means the modem is resting between syncs.

6. **Write down the `dev:` number** from the `hub.get` reply. It is the Notecard's permanent ID, and Notehub lists the device under it.

While a sync is still running, `hub.sync.status` names the step it is on, such as `{modem-wait}`. That is normal. Once it finishes, the reply shows `"completed"`: the number of seconds since the last successful sync. `{modem-off}` just means the modem is resting between syncs, as periodic mode intends. A reply containing `"alert":true` means the sync failed; see Troubleshooting.

The node firmware sends the same `hub.set` every time it starts, and prints what the Notecard saved in a `[NC] product … | mode … | device …` line (Step 7). So a Notecard swapped in later configures  itself, and this step can be skipped once the hardware is trusted. Its value is proving the modem reaches Notehub before anything else is in the way.

## Step 6: Give the device its identity

Each device needs a small settings file that tells it which project to report to and what it is called.

1. In the `Firmware/Notecard_LowPower` folder, make a copy of `config.example.h` and name the copy `config.h`. Keep both files in the same folder.
2. Open `config.h` in any text editor and set these six lines:

```c
#define NOTEHUB_PRODUCT_UID "com.example.you:biobot"   // from the project lead
#define NOTEHUB_MODE "periodic"                          // leave as is on battery
#define DEVICE_ID "biobot-002"                           // unique to this device
#define DEVICE_NAME "Knox Mountain trailhead"           // shown on the dashboard
#define SLEEP_MODE 1                                     // sleep unless the Serial Monitor is open
#define VICTRON_BLE_ENABLED 0                            // 0: no solar charge controller
```

- **NOTEHUB\_PRODUCT\_UID** is the project's ID in Notehub. Ask the project lead for it and copy it exactly. Every device in the project uses the same one.
- **NOTEHUB\_MODE** must stay `"periodic"` on battery. It lets the modem sleep between transmissions, and alerts still go out immediately. `"continuous"` keeps the modem connected all the time and cuts battery life by about a third.
- **DEVICE\_ID** must be different for every device. Two devices with the same ID merge into one on the dashboard. Ask the project lead for the next free number.
- **DEVICE\_NAME** is the name people see on the dashboard. Use the place the device will stand.

* **SLEEP\_MODE 1** lets the processor sleep between samples whenever the Serial Monitor is closed, and keeps it awake while you watch the log. Leave it at 1.
* **VICTRON\_BLE\_ENABLED** must be `0` on this battery-only prototype. The value 1 is for solar nodes, where the device reads battery state from the charge controller over Bluetooth; with nothing to find, it would waste a Bluetooth scan every 10 minutes.

Leave the other lines as they are. Save the file.

## Step 7: Load the node firmware

This replaces the console with the firmware the device runs in the field. Keep the battery and USB cable connected from Step 5.

1. **Open the node firmware.** In the Arduino IDE, open `Firmware/Notecard_LowPower/Notecard_LowPower.ino`. The board and port stay as you set them in Step 5.
2. **Upload.** Click the arrow (Upload) button. The first build takes a few minutes. Wait for "Done uploading".
3. **Open the log.** Open Tools, Serial Monitor at **115200 baud**. Press the Nano's reset button once to watch the start-up from the beginning.

**What a healthy start-up looks like**

The log is long, but these lines are the ones to look for, in this order:

```text
Read interval: 60 s
Send interval: 20 min
Sleep mode:    1 (unless the serial monitor is open)
Battery:       off
Last reset:    power on
[SETUP] I2C scan: 0x17 0x57 0x76  (3 devices)
[BME] found at 0x76
[PM] ready - duty cycling, one sample every 30 s
[NC] product com.example.you:biobot | mode periodic | device dev:864475046123456
[NC] Ready
  Setup complete
[REG] Registration queued
[TIME] network time acquired
[SENS] T:21.4°C H:38.2% P:975.1hPa Gas:31.2kΩ PM2.5:2.1 ...
[SEND] Sending 3 readings...
[NC] note.add data.qo: ok, 1 note(s) waiting in that file
[SEND] Queued 3 readings
[NC] sync requested
[NC] sync status: completed {sync-end} | completed 12 s ago | requested 40 s ago
```

- The **I2C scan** must list three addresses: `0x17` is the Notecard, `0x57` the BMV080, and `0x76` or `0x77` the BME688. A missing address points at a loose cable or an unseated board; see Troubleshooting.
- **Network time** usually arrives within a minute, because the Notecard already connected in Step 5. Readings are not stored until it arrives.
- A **`[SENS]` line** then appears every minute, and a **`[STATUS]`** summary every minute.
- A few minutes after network time arrives, the **first batch** goes out with 3 readings. About 45 seconds later a `[NC] sync status:` line should say `completed`. After that, a batch goes out every 20 minutes.

An occasional `BME read failed then succeeded on retry` is expected and handled. It only needs attention if readings stop altogether.

**Running on battery alone**

Once the first batch shows `completed`, unplug the USB cable. The device keeps running on the battery, and from now on its processor sleeps between samples, which is where most of the battery saving comes from. While the Serial Monitor is open it stays awake so the log keeps flowing, so do not leave a laptop attached in the field.

To see the log again, plug USB back in and open the Serial Monitor. Give it up to 10 seconds to reconnect, because the processor may be asleep. The device does not restart, and the `[STATUS]` line shows how much of its time it has spent asleep.

## Step 8: Confirm the device is reporting

The device is set up when its readings appear on the dashboard under its own name. Check in two places, in this order.

**In Notehub**

1. Sign in to notehub.io and open the project.
2. Open **Devices**. The new Notecard appears within a few minutes of its first connection, listed by its `dev:` number. It may already be there from Step 5. It joins the project automatically because of the product UID in `config.h`.
3. Open **Events**. Expect a `device.qo` event first: that is the device registering. A `data.qo` event follows a few minutes after the device acquires network time, then every 20 minutes after that.

**On the dashboard**

4. Open the project dashboard and go to **Devices**. The new device is listed under the `DEVICE_NAME` you chose.
5. Open it. After the first `data.qo`, its charts start to fill: temperature, humidity, pressure, gas resistance and PM1, PM2.5 and PM10.

If events reach Notehub but nothing appears on the dashboard, the device is working. The link between them is the Notehub route. Check it against One-time Notehub setup, or report it to the project lead.

Write the device's `DEVICE_ID`, `DEVICE_NAME` and Notecard `dev:` number on a label and stick it to the battery pack.

## Troubleshooting

Most faults on the first devices were loose connections or missing files, not broken parts. Find the symptom, then work through the fix.

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Build stops with `bmv080.h not found` | Bosch software kit missing | Repeat Step 4, items 4 to 7. Check the files went into the SparkFun library folder, not the SDK folder |
| Build stops with `anomaly.h: No such file` | Sketch folder split up or renamed | Open `Notecard_LowPower.ino` from a folder named `Notecard_LowPower` that also holds the `anomaly` and `victron_ble` files |
| Build stops with `config.h: No such file` | Settings file not made | Do Step 6. The file must be named exactly `config.h` |
| No port appears under Tools, Port | Charge-only USB cable, or the Nano is stuck | Try another cable. Double-press the Nano's reset button so its LED pulses, then upload again |
| Console prints `! no reply` | Notecard unpowered or not seated | Check the battery lead and fuse. Power off and reseat the Notecard in J1 |
| Console prints `! not valid JSON` | A typing slip, often curly quotes from a word processor | Copy the command again from this manual, or retype it with plain straight quotes |
| A reply contains `"err"` | The Notecard rejected the request | Read the text after `err`. A wrong product UID format is the usual cause in `hub.set` |
| `hub.sync.status` shows `"alert":true`, or never says `completed` after 15 minutes | No cellular signal, or the product UID does not match a Notehub project | Check the antenna is on MAIN and `card.wireless` shows 2 or more bars. Move near a window or outdoors. Recheck the product UID |
| I2C scan is missing `0x57` | BMV080 cable loose, or a bent Qwiic pin | Power off. Reseat both ends of the cable. Look into the Qwiic socket for a pin pushed sideways |
| I2C scan is missing `0x76` and `0x77` | BME688 cable loose | Power off and reseat both ends of the BME688 cable |
| I2C scan is missing `0x17` | Notecard not seated, or the battery is not connected | Check the battery lead and fuse. Reseat the Notecard in J1 |
| `[BME] reads keep failing ... disabling the heater` | The sensor's supply sags when its gas heater fires | Shorten the BME688 cable. Readings continue without gas resistance |
| No `[TIME] network time acquired` after 15 minutes | No cellular signal | Check the antenna is on MAIN. Move the device near a window or outdoors |
| Notehub shows `device.qo` but never `data.qo` | The device restarts before its first batch | Watch the log. If the start-up banner repeats, its `Last reset:` line says why: CRASH or BROWNOUT means the device restarted on its own. Note the lines just before it and report them |
| Events in Notehub but nothing on the dashboard | Route missing or misconfigured | Check the route's logs (One-time Notehub setup, item 11). Confirm `data.qo` is ticked under Notefiles |
| Two devices' readings appear as one | Both use the same `DEVICE_ID` | Give one a new ID in `config.h` and upload again |
| Fuse blows on connecting the battery | Battery lead reversed | Disconnect, recheck polarity with the multimeter (Step 3), replace the fuse |

## Reference

**P5, BMV080 connector (7-pin JST-XH)**

| Pin | Signal | Qwiic wire |
| --- | --- | --- |
| 1 | IRQ | not used |
| 2 | AB0 | not connected |
| 3 | SCL | yellow |
| 4 | SDA | blue |
| 5 | 3.3 V | red |
| 6 | GND | black |
| 7 | AB1 | not connected |

**P6, BME688 connector (6-pin JST-XH)**

| Pin | Signal | Qwiic wire |
| --- | --- | --- |
| 1 | SCL | yellow |
| 2 | SDA | blue |
| 3 | 3.3 V | red |
| 4 | GND | black |
| 5 | CSB | not connected |
| 6 | SDO | not connected |

**P7, power (screw terminal):** pin 1 is 12V (battery positive, through the fuse), pin 2 is GND.

**I2C addresses**

| Address | Device |
| --- | --- |
| 0x17 | Blues Notecard |
| 0x57 | BMV080 |
| 0x76 or 0x77 | BME688, depending on its address jumper |

**Expected battery life**

With this firmware and no charge controller, the device uses an estimated 3.5 to 8.5 Wh per day. The low figure assumes the processor sleeps as designed, which has not been measured yet. The high figure is with it awake all the time. Runtimes use 80 percent of each pack's rated energy.

| Battery | Usable energy | Runtime |
| --- | --- | --- |
| 12 V, 3000 mAh | about 26 Wh | 3 to 7 days |
| 12 V, 10 800 mAh | about 80 Wh | 10 days to 3 weeks |

Recharge the pack with its own charger before it runs flat. The device stops reporting when the pack's protection circuit cuts out, at about 9 V.
