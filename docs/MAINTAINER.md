# Proposed in-kernel implementation

`drivers/hid/hid-nanosic-wn8030.c` only needs one more command plus an LED
class device to support the backlight natively (no userspace raw I2C needed).

## Command helper

```c
static int nanosic_wn8030_set_kbd_backlight(struct nanosic_wn8030 *nanosic, u8 brightness)
{
    u8 buf[XM_WN8030_I2C_WRITE] = { 0x32, 0x00, 0x4E, 0x31, 0x80, 0x38, 0x23, 0x01 };
    buf[8] = brightness;
    buf[9] = nanosic_wn8030_checksum8(&buf[2], 7);
    return regmap_bulk_write(nanosic->regmap, 0x5c, buf, sizeof(buf));
}
```

## LED class device

Register a `led_classdev` (e.g. `nanosic::kbd_backlight`) with
`max_brightness = 100` so GNOME/DEs and `/sys/class/leds/` can control it,
and so the kernel can also tie it to the fold/hall state (turn it off when
the keyboard is folded to the back or the lid is closed).

## Fold-state detection (for auto-off)

The keyboard reports hinge/fold data through the driver's `nanosic_hinge`
misc device. The userspace fold-angle helper (`xiaomi-sheng-keyboard-helper`)
classifies the state with these thresholds (recovered from its binary):

| hinge angle | state |
|-------------|-------|
| 0-4 | closed |
| 5-44 | front-folded |
| 45-89 | working-low |
| 90-184 | working |
| 185-354 | back-folded |
| ≥355 | back |

Backlight should be off for `closed`, `front-folded`, `back-folded`, `back`.

## Notes

- Brightness range is 0-100; the Android setting
  `keyboard_back_light_brightness` also uses 0-100.
- The pad-token auth (`0x4F` family) must remain intact; the backlight command
  is only accepted by an authenticated keyboard.
