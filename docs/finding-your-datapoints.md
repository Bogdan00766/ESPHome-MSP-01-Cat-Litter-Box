# Finding your own datapoint IDs

The datapoint IDs (dpIDs) in [datapoints.md](datapoints.md) were worked out on one litter box. Low IDs (4-22) follow the standard Tuya `msp` category, but the manufacturer-specific ones (101 and up) can differ between clones and firmware versions. If a switch in Home Assistant does nothing, or a sensor shows the wrong thing, check your own IDs with the steps below, then change the numbers in the YAML.

You need a working UART link first (see [troubleshooting](troubleshooting.md)) and the debug config, because the quiet config hides the `tuya` logs:

```bash
cd esphome
esphome logs cat-litter-box-debug.yaml     # or flash it first: esphome run cat-litter-box-debug.yaml
```

Remember the cold-start delay: after power-on the MCU stays silent for 2-3 minutes, the config restarts the ESP once, and only then does the list below appear.

## 1. Get the full list the MCU reports

A moment after initialization the `tuya` component prints everything it has learned, in a block like this (values are examples):

```
[C][tuya:...]: Tuya:
[C][tuya:...]:   Datapoint 4: switch (value: ON)
[C][tuya:...]:   Datapoint 6: int value (value: 0)
[C][tuya:...]:   Datapoint 22: bitmask (value: 0)
[C][tuya:...]:   Datapoint 101: int value (value: 30)
[C][tuya:...]:   ...
[C][tuya:...]:   Product: '{"p":"<product key>","v":"<mcu firmware>","m":2}'
```

- The number is the dpID. The word after the colon is the type: `switch` (bool), `int value`, `enum`, `bitmask`, `string`, `raw`.
- The list only has datapoints the MCU has **reported so far**. Some only show up after they change once.
- The `Product:` line is your product key. Compare it with the one in the main README.

## 2. Watch what changes

From then on every change is logged:

```
[D][tuya:...]: Datapoint 110 update to ON
[D][tuya:...]: Datapoint 6 update to 4150
```

Trigger one thing at a time on the panel (or by hand) and write down which dpID changes:

| Do this | Look for |
|---|---|
| Toggle `Auto` / night mode / UV / panel lock on the panel | a bool flipping |
| Start a cleaning cycle from the panel | several bools flipping at once (running / finished / auto) |
| Start a refresh (deodorize) from the panel | a bool for "running", later one for "finished" |
| Change the cleaning delay or interval on the panel, if it lets you | an int taking the new value in minutes |
| Put a known weight in the drum (for example a water bottle) and take it out | an int in grams that matches the weight, plus a visit counter going up by one |
| Open the entrance with your hand / block the IR sensor | the "cat present" bool |

Tips:

- Change one thing, wait, note the dpID, then the next. Cleaning cycles flip many datapoints, so do not mix them with other actions.
- Ints can be weights (g), times (s or min) or counters. The number tells you which.
- Faults arrive as a bitmask. A value of `0` means no fault.
- A datapoint that never changes can still be a setting: compare its value with what the panel shows.

## 3. Read the raw frames

The debug config also logs the raw bytes: `>>>` is what the ESP sent, `<<<` what the MCU sent. A status report (command `0x07`) looks like this:

```
55 AA 00 07 LL LL  <dpID> <type> <len len> <value ...>  <dpID> ...  KK
```

| field | meaning |
|---|---|
| `LL LL` | data length, big endian |
| `<dpID>` | datapoint number, one byte |
| `<type>` | `00` raw, `01` bool, `02` int (4 bytes), `03` string, `04` enum, `05` bitmask |
| `<len len>` | value length, two bytes |
| `KK` | checksum: sum of all previous bytes, modulo 256 |

A made-up example, "datapoint 110 is ON":

```
55 AA 00 07 00 05 6E 01 00 01 01 7C
                  |  |  |     |
                  |  |  |     value 01 = ON
                  |  |  length 0001
                  |  type 01 = bool
                  dpID 0x6E = 110
```

The visit record (`0x34/0x0B`) is a different command and is explained in [protocol-0x34-record.md](protocol-0x34-record.md).

## 4. Compare with known maps

The standard `msp` codes (`auto_clean`, `cat_weight`, `excretion_times_day`, `fault`, ...) are in the [tuya-local](https://github.com/make-all/tuya-local) and [xtend_tuya](https://github.com/azerty9971/xtend_tuya) projects. If your low dpIDs match them, your box follows the standard category and only the 101+ ones need checking by hand.

## 5. Put your numbers into the YAML

Every entity points at its datapoint with a plain number, so adjusting is a one-line change:

```yaml
sensor:
  - platform: tuya
    name: "Cat weight"
    sensor_datapoint: 6        # <- your dpID

switch:
  - platform: tuya
    name: "Panel lock"
    switch_datapoint: 103      # <- your dpID

number:
  - platform: tuya
    name: "Cleaning delay"
    number_datapoint: 102      # <- your dpID
```

- Use `sensor_datapoint` for ints and bitmasks, `switch_datapoint` / `sensor_datapoint` (in a `binary_sensor`) for bools, `number_datapoint` for settings.
- The fault bitmask is handled in `tuya: on_datapoint_update:` (look for `datapoint_type: bitmask`). Change the number there too.
- The buttons that start cleaning / refresh / litter replacement use `set_boolean_datapoint_value(107 / 108 / 109, true)`. Change them as well.
- For a datapoint you cannot identify, add a read-only diagnostic entity (like the `dp113` ones, `disabled_by_default: true`) and watch it in Home Assistant history.

Start with read-only entities for anything you are unsure about. Writing a datapoint you do not understand can change a setting on the box.

## 6. Share what you found

If your box differs, please open an issue with your product key, the board marking and a table of the dpIDs you found. Remove Wi-Fi names, IP/MAC addresses, API keys and serial numbers first.
