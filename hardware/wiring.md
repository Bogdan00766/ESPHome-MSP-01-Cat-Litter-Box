# Wiring

The goal: leave the original (dead) Tuya WBR3 module on the board but silent, and let a Wemos D1 mini talk to the litter box MCU over the same UART lines.

![Wiring diagram](wiring.svg)

The WBR3 pad numbering used above:

![WBR3 pinout](pinout-wbr3.svg)

## Pad numbering

View the WBR3 from the top with the antenna pointing **up**.

- Pads **1-8**: left column, top to bottom.
- Pads **16-9**: right column, top to bottom (so pad 16 is top right, pad 9 is bottom right).

On the author's board the antenna points to the **right** in the "natural" orientation of the PCB, so rotate your mental picture by 90° counter-clockwise: the *top row* of pads in the photos is pads 8…1 (left to right), and the *bottom row* is pads 9…16 (left to right).

Verified with a multimeter: pad 3 (EN), 8 (VCC 3.3 V), 9 (GND), 15 (RXD) and 16 (TXD). Pad 11 carries the module's debug log TX. The rest were not checked.

| WBR3 pad | Function | Notes |
|---|---|---|
| 3 | EN | pulled to GND to keep the old module disabled |
| 8 | VCC 3.3 V | powers the D1 mini |
| 9 | GND | |
| 11 | log TX | not used |
| 15 | RXD (MCU -> module) | the net the MCU transmits on |
| 16 | TXD (module -> MCU) | the net the MCU listens on |

## Connections

| D1 mini | WBR3 pad |
|---|---|
| D5 (GPIO14), ESP TX | 16 |
| D6 (GPIO12), ESP RX | 15 |
| G | 9 (GND) |
| 3V3 | 8 (VCC) |
| — | 3 (EN) -> any GND point (for example pad 9), small bridge |

Notes:

- The connection is **straight** (ESP TX goes on the net the old module's TXD pin drove, ESP RX on the net it listened to). Do not cross TX/RX.
- No pull-up resistors needed.
- The D1 mini is powered from the board's 3.3 V rail through its `3V3` pin. Do **not** connect USB to the D1 mini while the litter box is powered. Flash it on the bench first (see the main README), then install it.
- ESPHome uses a software UART on these pins (`Using software serial` in the log). That is why `rx_buffer_size: 1024` is set: the MCU sometimes sends more than 300 bytes at once.
- The separate control-panel PCB has an SWD header (J7). Leave it alone.

## Photos

| | |
|---|---|
| ![D1 mini](photos/d1-mini.jpg) | The Wemos D1 mini used for the swap (the common ESP8266 version). |
| ![Original board](photos/original-board.jpg) | Main board "2025-03-18 V1.4" with the WBR3 module top right (serial number and QR code covered). |
| ![Wiring close-up](photos/wiring-closeup.jpg) | The author's solder joints on the WBR3 pads (serial number and QR code covered). |
| ![Installed](photos/installed.jpg) | D1 mini wired to the board inside the housing. |

## Soldering lessons

- **Do not flood the joints with hot glue.** Glue next to the joint, wire held in place, the solder itself left free. Shrinking glue broke the connection twice (EN first, then RX).
- A loose EN bridge makes the old module wake up and drown the line with its own traffic (see [troubleshooting](../docs/troubleshooting.md)).
- A cleaner permanent option: lift pad 8 of the WBR3 off the board or remove the module completely. Then the EN bridge is not needed (the D1 mini wires go to the pad lands on the board instead).
