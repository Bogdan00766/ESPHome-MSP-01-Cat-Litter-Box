# The `0x34/0x0B` record report

After every cat visit the MCU sends a Tuya "record-type status report" (command `0x34`, sub-command `0x0B`). It carries the time the cat entered and datapoint 8 (visit duration in seconds).

ESPHome's `tuya` component does not know this sub-command and logs:

```
Invalid extended services subcommand (0x0B)
```

Without handling it, **dp8 never reaches Home Assistant**. The configs in this repo handle it in a lambda inside `uart: debug:` which:

1. reassembles frames from the RX byte stream (header `55 AA`, checksum check),
2. answers with an ACK,
3. parses the datapoints and publishes dp6, dp7 and dp8.

The `uart: debug:` block therefore **must stay** in every config, even the quiet one. Only the `log_hex` line inside it may be commented out.

## Frame layout

Standard TuyaMCU framing:

```
55 AA  VV  CC  LL LL  <data ...>  KK
```

| field | meaning |
|---|---|
| `55 AA` | header |
| `VV` | version (`00` in the frames sent by the MCU) |
| `CC` | command, `34` here |
| `LL LL` | data length, big endian |
| `KK` | checksum: sum of all previous bytes, modulo 256 |

Data of the record frame:

```
0B                    sub-command
01                    flag: time present
01 YY MM DD hh mm ss  time of entry (year - 2000, local time)
08 02 00 04 xx xx xx xx   dp8, type 02 (int), length 4: visit duration in seconds
..                    further datapoints in the usual  dpID | type | len(2) | value  form
```

Datapoints inside the record use the normal encoding: `dpID`, `type` (`01` bool, `02` int), 2-byte length, value. The parser in the configs tries the header offsets 0, 1, 7 and 8 and takes the first that parses cleanly to the end of the frame (offset 8 in practice).

## ACK

```
55 AA 00 34 00 02 0B 00 40
```

`0B` echoes the sub-command, `00` is the "success" flag, `40` is the checksum (`0x55+0xAA+0x34+0x02+0x0B = 0x140`, low byte `0x40`).

The success flag was taken from the pattern of other `0x34` sub-commands. The MCU accepts it (no repeated transmissions), but it is **not confirmed by official documentation**.

## Logging

At the default log level the line from the `tuya` component is only noise. The quiet config silences it with:

```yaml
logger:
  logs:
    tuya: NONE
```

Use `cat-litter-box-debug.yaml` (or set it back to `DEBUG`) when diagnosing.
