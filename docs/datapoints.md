# Datapoint map

The MCU speaks the standard TuyaMCU protocol (UART 9600 8N1). The cloud datapoint map of a deleted Tuya device cannot be downloaded (`not exists`, `No space permission`), so this table was reconstructed **empirically** (logs, panel experiments) and cross-checked with the Tuya `msp` category.

Low dpIDs are the standard Tuya `msp` category; 101+ are manufacturer-specific and **may differ on your unit**: see [finding-your-datapoints.md](finding-your-datapoints.md) to check them.

| dpID | Type | Tuya code | Meaning | Confidence |
|---|---|---|---|---|
| 4 | bool | `auto_clean` | automatic cleaning (the MCU switches it off by itself during a cycle) | confirmed |
| 6 | int | `cat_weight` | cat weight (g) | confirmed |
| 7 | int | `excretion_times_day` | visits today | confirmed |
| 8 | int | `excretion_time_day` | visit duration (s). **Only delivered through the `0x34/0x0B` record**, see [protocol-0x34-record.md](protocol-0x34-record.md) | confirmed |
| 10 | bool | `sleep` | night mode | high |
| 13 | bool | `uv` | UV lamp | high |
| 14 | int | `uv_start_time`? | reads `10` | medium |
| 15 | int | `uv_end_time`? | reads `3` | medium |
| 22 | bitmap | `fault` | fault bitmap (0 = OK) | confirmed |
| 101 | int | – | cleaning interval (min) | confirmed (by a user) |
| 102 | int | – | delay before cleaning after the cat leaves (min) | confirmed (measured: 2 min) |
| 103 | bool | `child_lock` | panel lock | confirmed |
| 104 | bool | – | entrance IR sensor | confirmed |
| 106 | int | – | refresh duration (s), reads `600` | high |
| 107 | bool | `manu_clean` | cleaning running / start | confirmed |
| 108 | bool | `odor` | refresh (deodorize) running / start | confirmed |
| 109 | bool | `replace_litter` | litter replacement (empties the drum) | confirmed |
| 110 | bool | `cat_in` | cat inside | confirmed |
| 111 | bool | `odor_finish` | refresh finished | confirmed |
| 112 | bool | `clean_finish` | cleaning finished | confirmed |
| 113, 135, 203 | bool | – | unknown, read-only | – |

Panel functions **without** a datapoint (handled locally by the MCU, not available in Home Assistant): `Clean` held 2 s (bag), `Remove odor` held 2 s (levelling).

Panel combinations that map to datapoints: `Auto` + `Remove odor` held 2 s toggles the panel lock (dp103); `Clean` + `Replace litter` held 2 s toggles the IR sensor (dp104).

## Cleaning cycle (from the logs)

- **Start:** 107 ON, 112 OFF, 4 OFF, 108 OFF.
- **End** after about 4 min 20 s: 107 OFF, 112 ON, 4 ON, 108 ON.
- Then an automatic refresh runs for about 600 s (dp106), after which 108 goes OFF and 111 ON.

## Cat visit

1. `110` ON when the cat enters.
2. On exit: `110` OFF, and **in the same second** the `0x34/0x0B` record (dp8), then dp7 and dp6.
3. After the configured delay (dp102) the cleaning cycle starts.

## Compatibility note

Not compatible with the "Tonepie" litter box project by DivanX10: only dp6 is shared.
