# Xiaomi Pad 6S Pro keyboard backlight — Linux control

Control the official touchpad keyboard backlight of the Xiaomi Pad 6S Pro
(codename `xiaomi-sheng`) on mainline Linux, including:

- manual brightness control (`kbd-backlight 0..100`)
- automatic brightness linked to the screen brightness (inverse mapping:
  brighter screen / ambient → dimmer keyboard backlight)
- auto-off when the keyboard case is folded (folded to the back or lid closed),
  auto-restore when unfolded

## Background

The keyboard MCU (NanoSIC WN8030, I2C address `0x4c` on the pogo connector)
drives the backlight with a vendor command that the mainline kernel driver
(`drivers/hid/hid-nanosic-wn8030.c`) does **not** implement — the driver only
knows touchpad power, keyboard power and the Caps/NumLock/MicMute LEDs.
The backlight therefore stays at the MCU's minimum level ("always on, barely
visible in the dark") under Linux.

The backlight command was recovered by capturing the packet the Android side
sends (`vendor.xiaomi.hardware.keyboardnanoapp@1.0-service` writes it to
`/dev/nanodev0`), then cross-checking the frame checksum against the mainline
driver's own formula.

## Requirements

- Xiaomi Pad 6S Pro running a mainline kernel with `hid-nanosic-wn8030`
- `python3`, `sudo` (passwordless or password)
- GNOME (for the screen-brightness sync; D-Bus based)

## Install

```sh
sudo install -m 755 kbd-backlight /usr/local/sbin/kbd-backlight
sudo install -m 755 kbd-backlight-sync /usr/local/sbin/kbd-backlight-sync
sudo install -m 755 kbd-backlight-udev /usr/local/sbin/kbd-backlight-udev
sudo install -m 644 kbd-backlight-sync.conf /etc/kbd-backlight-sync.conf
sudo install -m 644 kbd-backlight-sync.service /etc/systemd/user/
sudo install -m 644 90-kbd-backlight.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
systemctl --user daemon-reload
systemctl --user enable --now kbd-backlight-sync
```

The udev rule restores the saved brightness after keyboard (re)attach.
The user service syncs brightness with the screen and turns the backlight off
when the keyboard is folded.

## Usage

```sh
kbd-backlight 80      # set brightness (0 = off, 100 = max)
kbd-backlight 0       # off
kbd-backlight 100     # max
```

The value is persisted to `/etc/kbd-backlight`.

### Sync mapping (`/etc/kbd-backlight-sync.conf`)

```
MODE=inverse   # inverse (default): kbd = MAX - (MAX-MIN)*screen/100
MIN=0
MAX=100
```

- `inverse`: dark room (low screen brightness) → keyboard lit; bright room →
  keyboard off. Follows GNOME auto-brightness too.
- `follow`: keyboard tracks the screen brightness directly.

### Disable sync (manual mode)

```sh
systemctl --user disable --now kbd-backlight-sync
```

## Files

| File | Purpose |
|------|---------|
| `kbd-backlight` | send a brightness command to the MCU (raw I2C) |
| `kbd-backlight-sync` | daemon: screen brightness + fold-state sync |
| `kbd-backlight-sync.service` | user systemd unit |
| `kbd-backlight-sync.conf` | mapping config |
| `90-kbd-backlight.rules` | re-apply brightness on keyboard attach |
| `docs/PROTOCOL.md` | the recovered wire protocol |
| `docs/MAINTAINER.md` | proposed in-kernel implementation |

## Safety

- Brightness **must stay within 0-100**. Out-of-range values (e.g. `0xFF`)
  trigger the keyboard MCU watchdog: the keyboard resets and re-enumerates.
- Unknown command types (e.g. `0x20`/`0x22`/`0x24`) also reset the MCU.
  Only the commands documented here should be sent.
- Do not raw-read the I2C data register (`0x4c`) while the kernel driver is
  running — it shares the same interrupt path as the driver.
