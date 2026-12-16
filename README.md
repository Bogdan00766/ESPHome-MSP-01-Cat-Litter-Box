# Tuya MSP-01 cat litter box: Home Assistant integration (ESPHome) and Wi-Fi not working fix

**Home Assistant integration for a cheap Tuya-based automatic cat litter box** (sold on AliExpress / Temu, marking **MSP-01**), and a fix for one whose **Wi-Fi stopped working**. Local, cloud-free control of the box, by replacing its dead **Tuya WBR3** Wi-Fi module with a **Wemos D1 mini running ESPHome**. Everything shows up in Home Assistant: cat weight, visits, visit duration, cleaning / refresh / litter replacement, settings and faults.

![Main board with the WBR3 module](hardware/photos/original-board.jpg)

The box is a clone with unknown manufacturer (marking **MSP-01**, Tuya category `msp`); the brand it is sold under denies making it. The Wi-Fi module died (no pairing AP, no pairing at all), the MCU on the board kept working, so the idea was to talk to the MCU directly over its TuyaMCU UART.

> Status: works on the author's unit. Tested on exactly one box. Use at your own risk, see [Warnings](#warnings).

## Who is this for?

This repo is for you if you have an automatic cat litter box (marking **MSP-01**, Tuya-based, bought on AliExpress / Temu or similar) and:

- **you want it in Home Assistant**, locally, without the Tuya cloud. The box becomes a normal ESPHome device with native entities: cat weight, visits, visit duration, start cleaning / refresh / litter replacement, settings, faults. See [Entities in Home Assistant](#entities-in-home-assistant),
- the **Wi-Fi does not work**: the box does not appear in the Tuya / Smart Life app, no pairing hotspot (access point) shows up, pairing fails every time,
- the Wi-Fi module on the board is dead or damaged, but the box still cleans and weighs the cat,
- the app or the Tuya cloud is gone or unreliable.

The built-in Home Assistant Tuya integration and tuya-local need the box to be online through its own Wi-Fi module, so they cannot help when that module is dead. Here the module is replaced by a Wemos D1 mini (a few euros) running ESPHome, which talks to the box's controller directly. The box keeps its normal functions and gains local control in Home Assistant.

If your box's own Wi-Fi still works, the built-in Tuya integration or tuya-local may already be enough for you. This project needs soldering and is meant for boxes where that is not an option, or for people who want a fully local setup.

## Is this my litter box?

Check all of these before opening your box:

| | This project |
|---|---|
| Tuya product key | `jslbvsdfhzvi4pu4` |
| Main board marking | `2025-03-18 V1.4` (code `2503`) |
| Main MCU | Puya PY32F030 (U4) |
| Wi-Fi module | Tuya **WBR3** (RTL8720CF), label `Model: WBR3` |
| Protocol | TuyaMCU, UART 9600 8N1, MCU firmware 0.1.7, mode `"m":2` |
| Tuya category | `msp` |

How to read the product key without a working module: flash `esphome/cat-litter-box-debug.yaml` and look for the `Product:` line in the log once the UART link works. If your key or the datapoints differ, the wiring still applies but the [datapoint map](docs/datapoints.md) may not. Check your own IDs with [docs/finding-your-datapoints.md](docs/finding-your-datapoints.md).

## What you need

- Wemos D1 mini (ESP8266) or any ESP8266/ESP32 device working with ESPHome 
- soldering iron, thin wire, flux
- multimeter (you will want it, see [wiring](hardware/wiring.md))
- a way to flash the D1 mini once over USB (laptop, computer); later updates go over Wi-Fi (OTA)
- Home Assistant with the ESPHome integration

## Warnings

- You are opening a mains-powered appliance. **Unplug it first.** Check how your unit is powered before touching the board.
- Modifying it voids any warranty.
- **Never connect USB to the D1 mini while the litter box is powered** (the D1 mini is fed from the board's 3.3 V rail).

## Steps

1. Open the box and find the WBR3 module on the main board.
2. Pull the module's **EN pad (pad 3) to GND** with a small bridge. The old module then stays silent. (Or remove it, or lift its pad 8 from the board, see [wiring](hardware/wiring.md).)
3. Flash the D1 mini **on the bench, before soldering it to the box**, with USB connected and the litter box unpowered and not yet connected to it:
   ```bash
   cd esphome
   cp secrets.example.yaml secrets.yaml   # then edit it, see below
   esphome run cat-litter-box.yaml
   ```
   **Before flashing, replace every placeholder in `secrets.yaml`.** The values in `secrets.example.yaml` are public, so keeping them means anyone can read or control your device:
   - `api_encryption_key`: generate your own with `openssl rand -base64 32` (the example value is a known placeholder, not a secret),
   - `ota_password` and `ap_password`: pick your own passwords,
   - `wifi_ssid` and `wifi_password`: your network.

   `secrets.yaml` is git-ignored. Never commit it.
4. Solder the flashed D1 mini to the board: `D5 -> pad 16`, `D6 -> pad 15`, `G -> pad 9 (GND)`, `3V3 -> pad 8`. Straight, not crossed. Details and photos: [hardware/wiring.md](hardware/wiring.md). Do not flood the joints with glue.

   ![Wiring diagram](hardware/wiring.svg)

5. Place the D1 mini in the housing and power the box. **Do not plug USB into the D1 mini from now on while the box is powered.** The MCU stays silent for 2-3 minutes after a cold start (self-check); the config restarts the ESP automatically after 180 s. Give it a few minutes. The Wi-Fi LED on the panel may stay dark even when everything works, see [known limitations](#known-limitations).
6. Add the device in Home Assistant (ESPHome integration). Later updates: OTA.

If nothing arrives, go to [troubleshooting](docs/troubleshooting.md).

### Configs

| File | Use |
|---|---|
| [`esphome/cat-litter-box.yaml`](esphome/cat-litter-box.yaml) | Daily driver. Quiet logs, API encryption, OTA password. |
| [`esphome/cat-litter-box-debug.yaml`](esphome/cat-litter-box-debug.yaml) | Same, with `DEBUG` logging and raw UART frames as hex. For bring-up and diagnostics. |
| [`home-assistant/cat-recognition/`](home-assistant/cat-recognition/) | Tell up to 3 cats apart by weight inside Home Assistant (helpers, automations, no re-flash). |
| [`esphome/secrets.example.yaml`](esphome/secrets.example.yaml) | Copy to `secrets.yaml`. Never commit the real one. |
| [`home-assistant/card.yaml`](home-assistant/card.yaml) | Lovelace card (built-in cards only). |
| [`home-assistant/automations/vacuum-after-visit.yaml`](home-assistant/automations/vacuum-after-visit.yaml) | Example: start a robot vacuum after a visit. |

## Entities in Home Assistant

The device is named `Cat Litter Box`, so entity ids start with `cat_litter_box_` (for example `sensor.cat_litter_box_cat_weight`).

| Entity | Type | Datapoint | Notes |
|---|---|---|---|
| Status | text sensor | – | Ready / Cat inside / Cleaning / Refreshing / Replacing litter / Fault |
| Cat weight | sensor (g) | 6 | |
| Visits today | sensor | 7 | |
| Visit duration | sensor (s) | 8 | only via the [`0x34/0x0B` record](docs/protocol-0x34-record.md) |
| Cat present | binary sensor | 110 | |
| Fault | binary sensor | 22 | from the fault bitmap |
| Error code | sensor (diagnostic) | 22 | raw bitmap |
| Cleaning finished / Refresh finished | binary sensors (diagnostic) | 112 / 111 | |
| Clean now / Refresh now / Replace litter | buttons | 107 / 108 / 109 | |
| Cleaning, Refresh, Litter replacement | switches | 107 / 108 / 109 | reflect what is running |
| Auto clean | switch | 4 | the MCU turns it off by itself during a cycle |
| Night mode, UV | switches | 10, 13 | |
| Panel lock | switch | 103 | |
| IR sensor | switch (config) | 104 | entrance IR sensor |
| Cleaning delay | number (min) | 102 | delay after the cat leaves, 0-60 |
| Cleaning interval | number (min) | 101 | 0-120 |
| UV start / UV end / Refresh time | sensors (diagnostic) | 14 / 15 / 106 | meaning of 14 and 15 is a guess |
| dp113 / dp135 / dp203 | binary sensors, disabled by default | – | unknown |
| WiFi signal, Uptime, Restart ESP, Safe mode | diagnostics | – | |

The full datapoint map, with confidence levels and the cleaning-cycle log, is in [docs/datapoints.md](docs/datapoints.md). The IDs can differ between units: see [how to find your own](docs/finding-your-datapoints.md).

## Known limitations

- The **Wi-Fi LED on the litter box panel may not light up, and that is normal.** The MCU controls it from the Wi-Fi status reported by the Tuya module, which the D1 mini only partly imitates. Judge by the device being online in Home Assistant, not by the LED.
- Two panel functions have no datapoint and so are not available remotely: `Clean` held 2 s (bag) and `Remove odor` held 2 s (levelling).
- dp113, dp135, dp203 are unknown (read-only, disabled by default).
- The ranges of the `number` entities were taken from similar devices, not from this one's documentation.
- The units of dp14 / dp15 (UV schedule?) are not confirmed.
- The ACK the config sends for the `0x34/0x0B` record follows the pattern of other `0x34` sub-commands. The MCU accepts it, but it is not in any official documentation.
- Not compatible with the "Tonepie" litter box project by DivanX10: only dp6 is shared.

## Credits

- **DivanX10**: the "Tonepie" project, the inspiration to try this.
- The [tuya-local](https://github.com/make-all/tuya-local) and [xtend_tuya](https://github.com/azerty9971/xtend_tuya) communities for the `msp` category codes.
- The [Tuya MCU protocol documentation](https://developer.tuya.com/en/docs/iot/tuya-cloud-universal-serial-port-access-protocol) and the [ESPHome `tuya` component](https://esphome.io/components/tuya.html).

## Contributing

Same litter box, different board revision or different product key? An issue with your product key, board marking and a log from `cat-litter-box-debug.yaml` helps the next person. Please **remove Wi-Fi names, IP/MAC addresses, API keys, e-mail addresses and Tuya device IDs / serial numbers** from anything you post.

## License

[MIT](LICENSE). Not affiliated with Tuya, ESPHome or the manufacturer of the litter box.
