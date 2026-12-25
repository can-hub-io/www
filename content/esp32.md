+++
title = "ESP32 agent"
description = "Ready-made can-hub agent firmware for ESP32-S3 and ESP32-C5: download, flash, set up from a phone, update."
template = "esp32.html"
+++

A board that puts a CAN bus on your hub over Wi-Fi: flash it, give it your
network and hub from a phone, done.

**Experimental.** It runs in an emulator (ESP32-S3) and has not been tried on a
real board yet. [Tell us how it goes](https://github.com/can-hub-io/can-hub/issues).

## Download

<div id="firmware">

Get the firmware of your chip from the
[latest release](https://github.com/can-hub-io/can-hub/releases/latest).

</div>

| File | When | Settings on the board |
|---|---|---|
| `can-hub-agent-<chip>.bin` | first time | erased |
| `can-hub-agent-<chip>-update.bin` | from then on | kept |

## What you need

- An ESP32-S3 (classic CAN) or ESP32-C5 (classic CAN and CAN FD) board with 4 MB of
  flash or more.
- A CAN transceiver with **3.3 V logic**, rated for CAN FD if the bus uses it.
- [esptool](https://docs.espressif.com/projects/esptool/): `pip install esptool`.

| Board | Transceiver |
|---|---|
| GPIO 4 | TXD |
| GPIO 5 | RXD |
| GND | GND |

CANH and CANL go to the bus, which needs 120 ohms at each of its two ends and
nowhere else. For other pins,
[build the firmware](https://github.com/can-hub-io/can-hub/blob/main/esp-idf/README.md)
yourself.

Do not connect an ESP32-S3 to a bus that carries CAN FD frames: it takes them for
errors and disturbs the bus.

## Flash it

Connect the board over USB. This erases what it had:

```sh
esptool --chip esp32s3 write-flash 0x0 can-hub-agent-esp32s3.bin
```

For the other chip, write `esp32c5` in both places.

## Set it up

1. The board opens the Wi-Fi network `can-hub-xxxxxx`. Join it with a phone: the
   setup page opens by itself, or at `http://192.168.4.1`.
2. Choose your Wi-Fi, and give the address of the hub and a name for the agent.
3. Save. The board restarts and shows up on the hub.

That network is open and the page is not encrypted, so set the board up where nobody
else is around. To change something later, hold the BOOT button for 5 seconds and
let go.

The bus starts at 500 kbit/s and in **listen-only**: it sends nothing, so a wrong
bitrate cannot disturb it. Set the right one and, once frames arrive, let it send:

```sh
can-hub-cli interface set <name>/can0 bitrate 250000
can-hub-cli interface set <name>/can0 listen-only off
```

## Update it

The version a board runs is on its setup page, in the Agents tab of the web panel and
in `can-hub-cli peers`. If it is older than the one above, download the
`-update` file and write it at `0x20000`:

```sh
esptool --chip esp32s3 write-flash 0x20000 can-hub-agent-esp32s3-update.bin
```

The board keeps its network, hub, name and identity. The hub and its agents should run
the same version.
