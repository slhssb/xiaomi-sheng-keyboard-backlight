# Keyboard backlight wire protocol (NanoSIC WN8030 MCU)

Verified against a capture of the Android-side control packet
(`vendor.xiaomi.hardware.keyboardnanoapp@1.0-service` → `/dev/nanodev0`)
and cross-checked with the mainline driver's checksum formula.

## Transport

The keyboard MCU sits on the pogo connector at I2C address `0x4c`.
Commands are written to register `0x5c` via a 66-byte write:

```
[0x5c] <66 data bytes>
```

## Command frame

```
offset  value   meaning
0       0x32    sync
1       0x00    -
2       0x4E    command family (set)
3       0x31    -
4       0x80    -
5       0x38    -
6       TYPE    command type
7       0x01    sub-command
8       VALUE   payload (brightness / LED state)
9       CHK     checksum: sum8(frame[2..8])  (i.e. bytes 2..8 summed, low byte)
10-65   0x00    zero padding
```

Checksum example (brightness 50, captured packet `32 00 4E 31 80 38 23 01 32 8D`):
`4E + 31 + 80 + 38 + 23 + 01 + 32 = 0x8D` ✓

## Known command types

| TYPE | Function | VALUE |
|------|----------|-------|
| `0x21` | touchpad enable | 0 / 1 |
| `0x25` | keyboard power (wake) | 0 / 1 |
| `0x2E` | keyboard LEDs (2-bit field per LED) | caps = bits 0-1 (on `0xFD`, off `0xFC`); micmute = bits 2-3 (on `0xF7`, off `0xF3`) |
| `0x23` | **keyboard backlight** | **0-100** (0 = off, 100 = max) |

The mainline driver implements `0x21`, `0x25`, `0x2E` but **not** `0x23`.

Auth frames use a second family `32 00 4F 31 80 38 ...` (`0x31` "MIAUTH"
challenge request, `0x32` UID/challenge request, `0x33` token send); the
keyboard requires a pad token (delivered by `sheng-devauth` on Linux, or by
the Android HAL) before it accepts commands.

## Safety observations

- `0xFF` (255) as a backlight value is out of range → the MCU watchdog resets
  the keyboard (it re-enumerates; `sheng-devauth` re-authenticates).
- Unknown types in the `0x20-0x24` range also reset the MCU.
- The data register `0x4c` carries the MCU's event stream, which the kernel
  driver consumes on its IRQ line — do not raw-read it while the driver is
  bound.
