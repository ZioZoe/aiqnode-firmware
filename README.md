# AIQnode firmware

Free firmware that turns an ESP32, ESP32-S3, ESP32-C3 or ESP8266 board into an [AIQnode](https://aiqnode.com) device. Flash it once, then set up Wi-Fi, pins, dashboards and automations from the AIQnode app.

- **Website:** https://aiqnode.com/
- **Install the firmware from your browser:** https://aiqnode.com/flash/
- **AIQnode app on Google Play:** https://play.google.com/store/apps/details?id=com.aiqnode.aiqnode

This repository holds the **compiled firmware files only**: the latest version in the [`bin/`](bin) folder and in [Releases](../../releases/latest). Boards already running 0.3.13 or later update themselves from the app. The source code is not published.

## Install from your browser (easiest)

Open **https://aiqnode.com/flash/**, plug your board into your computer with a USB data cable, and press **Install AIQnode firmware**. It works in Chrome or Edge on a computer and detects your board by itself. No software to install.

## Download

Latest version: **0.3.16** — [open the latest release](../../releases/latest)

| Board | File | SHA-256 |
|---|---|---|
| ESP32 (DevKit, WROOM) | `aiqnode-esp32-0.3.16.bin` | `566b21d3c70b4bdce8982a0792ea46af980af38e923b3c7c22be7c1fef33e0d6` |
| ESP32-S3 (DevKitC) | `aiqnode-esp32s3-0.3.16.bin` | `547a666e528fe8bbec458a7cd59cce620c10f84ef859e28f18cbb3ced97770f2` |
| ESP32-C3 (SuperMini, DevKitM-1) | `aiqnode-esp32c3-0.3.16.bin` | `36f4b6da0b82208246aa47b3cf72806f4569a30162ecead511a4772e7de8dca8` |
| ESP8266 (NodeMCU, Wemos D1 mini) | `aiqnode-esp8266-0.3.16.bin` | `f8f794758b37ce28c1b97e67ff599a143d3bd26cb911972c62f10e0fad68c262` |

Not sure which board you have? Look at the text printed on the chip shield: **ESP32-S3** means the S3 file, **ESP32-C3** the C3 file, **ESP8266** means the ESP8266 file, any other ESP32 means the ESP32 file. ESP32-C6 and S2 are not supported yet.

## Flash a downloaded file

The full step-by-step guide with troubleshooting is at **https://aiqnode.com/flash/**.

With [esptool](https://docs.espressif.com/projects/esptool/):

```
esptool.py --chip esp32   --port /dev/ttyUSB0 write_flash 0x0 aiqnode-esp32-0.3.16.bin
esptool.py --chip esp32s3 --port /dev/ttyUSB0 write_flash 0x0 aiqnode-esp32s3-0.3.16.bin
esptool.py --chip esp32c3 --port /dev/ttyACM0 write_flash 0x0 aiqnode-esp32c3-0.3.16.bin
esptool.py --chip esp8266 --port /dev/ttyUSB0 write_flash 0x0 aiqnode-esp8266-0.3.16.bin
```

To update an ESP32, ESP32-S3 or ESP32-C3 and keep its settings (Wi-Fi, pairing code, components), write the two pieces instead of the single file: `write_flash 0x0 aiqnode-esp32-0.3.16-boot.bin 0xe000 aiqnode-esp32-0.3.16-app.bin` (same for `esp32s3` and `esp32c3`). The single `.bin` is for first installs and clears the settings.

Or in Chrome or Edge open <https://espressif.github.io/esptool-js/>, connect your board, set the flash address to `0x0`, choose the `.bin` for your board and press Program. Check a download with `sha256sum <file>` and compare it with the table above.

## What is new in 0.3.16

- Zionode Dev Kit support: the board remembers which expansion kit it sits in, so every phone opens it with the kit's terminal names (RELAY 1, OUT 1, IN1 ...).
- Inputs can use the pull-up resistor on the kit instead of the chip's: on a NodeMCU in the Zionode Dev Kit V1, IN2 (D0, GPIO 16) now works as a switch or button input. GPIO 16 cannot count pulses and is read every round.

Needs the AIQnode app update with kit mode.

## What is new in 0.3.15

- Auto / Manual for each output. In Auto the rules switch it (the app locks its on/off switch while a rule controls it); in Manual the rules leave it alone until you set it back to Auto. The mode is kept on the board, so it holds with the phone off and after a restart. This replaces the old 15-minute pause after switching by hand.

## After flashing

The board starts a Wi-Fi hotspot named `AIQnode-XXXX`. Join it with your phone, choose your home Wi-Fi on the setup page and note the pairing code. Then add the board in the [AIQnode app](https://play.google.com/store/apps/details?id=com.aiqnode.aiqnode).

## Terms

Free to use on boards you own. You may share the unmodified files with the checksums above. No warranty; use at your own risk. See [LICENSE](LICENSE). AIQnode and its logo are trademarks of ZioZoe Software Labs.

Questions: support@aiqnode.com
