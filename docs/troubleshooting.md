# Troubleshooting

Start with `esphome/cat-litter-box-debug.yaml`: it logs at `DEBUG` and prints every UART frame as hex (`>>>` = sent by the ESP, `<<<` = received from the MCU).

| Symptom | Cause | Fix |
|---|---|---|
| Only `>>> 55:AA:00:00:00:00:FF`, never any `<<<` | Loose EN bridge (the old WBR3 wakes up and drowns the line), or a broken solder joint pad 15 -> D6 | With a multimeter: pad 3 <-> GND, D6 <-> pad 15, D5 <-> pad 16, 3.3 V on pad 8. Re-solder what is open |
| `Initialization failed at init_state 0` for the first ~3 minutes | After a cold power-on the MCU stays silent for 2-3 min (self-check) | Normal. The config's `on_boot` restarts the ESP 180 s after a cold start |
| `Setting unknown datapoint X` and 3 beeps from the box | Initialization did not complete (no communication) | See the first row |
| No new weights for a day or more | Same as above | Check the log; look for `unavailable` periods in the HA history |
| "Fault" is permanently ON | Old YAML version: `NAN != 0` evaluated true | Use the current lambda with `!isnan(...)` |
| `Invalid extended services subcommand (0x0B)` | The visit record; the `tuya` component does not know it | Harmless, the lambda handles it. Silence with `logs: tuya: NONE` |
| "Sending missing local time" in the first seconds | The MCU asked for the time before SNTP finished | Normal. The MCU asks about every 30 s, hence `time: sntp` + `tuya: time_id` |
| Wi-Fi LED on the box panel stays off or does not behave | In `"m":2` mode the MCU drives the LED from the Wi-Fi status the module reports. A replacement module may not drive it the way the original did | **Normal, not a fault.** The LED may never light even when everything works. Judge by the device being online in Home Assistant and by new data arriving, not by the LED |
| Three beeps after a command | The MCU rejected the command, in practice: no communication with the module | See the first row |

Datapoints behave differently from the table in [datapoints.md](datapoints.md)? Check your own IDs: [finding-your-datapoints.md](finding-your-datapoints.md).

## Cold start behaviour

The `esphome: on_boot:` block checks `REASON_DEFAULT_RST` (a real power-on, not a software restart) and restarts the ESP after 180 s. By then the MCU has finished its self-check and the Tuya initialization succeeds on the second boot. Restarting only the ESP is safe.

## Soldering

Do not flood the joints with glue. Glue next to the joint, wire held, the solder itself free. Shrinking glue broke the EN joint and later the RX joint on the author's unit. See [hardware/wiring.md](../hardware/wiring.md) for the permanent fix.

## Checking your product key

The `tuya` component logs the product key during initialization (`Product: ...`), at `DEBUG` level. The quiet config hides `tuya` logs, so flash `cat-litter-box-debug.yaml` for this check. The key this project was built against is listed in the main README.
