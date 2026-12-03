# ESPHome SONOFF T6 UART touch buttons

An ESPHome external component for the SONOFF T6's UART touch controller on
BK7238.

| Pad | Button ID |
| --- | --- |
| Right | `1` |
| Center | `2` |
| Left | `3` |

Note: 1-gang boards only have the center button, while 2-gang boards only have the left and right buttons.

## Use

See [configuration and diagnostics](docs/sonoff-t6-uart.md) for logging, timeout
behavior and troubleshooting. The [complete example](examples/sonoff-t6-3-gang.yaml) includes the BK7238 board
configuration and loads the component from GitHub.

## Pinout

| Pin | Function |
| --- | --- |
| P0 | Touch MCU TX |
| P1 | Touch MCU RX |
| P6 | Relay 1 |
| P8 | Button LEDs |
| P9 | Status LED |
| P24 | Relay 3 |
| P26 | Relay 2 |

Note: 1-gang boards only use P26, while 2-gang board use P6 and P24 for their relays.

## OTA updates

All currently available ESPHome versions do not support Sonoff's BK7238 bootloader, thus requiring custom partition table layouts to be defined to allow OTA updates.

If you're modiying an existing config, you will need to add this to your `esphome:` section and reflash the switch over serial:

```yaml
  platformio_options:
    board_build.flash_size: 4MB
    board_flash.app: 0x011000+0x250000
    board_flash.download: 0x286000+0x15a000
```

Note: All examples in this repository already include this configuration.

## Button Backlight

`P8` acts as a PWM output for the button backlight LEDs, thus allowing for brightness control.

Example configuration:

```yaml
output:
  - platform: libretiny_pwm
    id: button_backlight_pwm
    pin: P8
    frequency: 1000 Hz
    min_power: 0.07
    zero_means_zero: true

light:
  - platform: monochromatic
    id: button_backlight
    name: "Button Backlight"
    output: button_backlight_pwm
    restore_mode: RESTORE_DEFAULT_ON
    default_transition_length: 150ms
    icon: mdi:radiobox-marked
```

## Protocol and diagnostics

The component receives on **P1 at 115200 8N1**. Event `1` means pressed and
event `0` means released. It sends no initialization or settings commands.

The driver validates checksums, handles fragmented/concatenated packets, and
resynchronizes after malformed data. DEBUG logs show button transitions and
unmapped events; warnings report faults. Raw packets and periodic UART counters
are available at VERBOSE level. Missing releases mark the
sensor unknown after a configurable timeout.

- [Stock firmware analysis and protocol evidence](docs/sonoff-t6-firmware-analysis.md)
- [Standalone UART capture configuration](examples/sonoff-t6-uart-capture.yaml)

The capture example is a separate diagnostic configuration. Its dummy receiver
must be disabled when using the `sonoff_t6` component.

## Development

Validated with ESPHome 2026.11.0 and LibreTiny 1.14.0:

```sh
python -m unittest discover -s tests
c++ -std=c++17 tests/test_protocol.cpp -o test_protocol
./test_protocol
esphome compile examples/sonoff-t6-uart.yaml
```

The native tests exercise the actual C++ parser against hardware-captured bytes,
noise, invalid checksums/lengths, and fragmented/concatenated frames.
`ci/validate.yml` is a GitHub Actions template; copy it to
`.github/workflows/validate.yml` with a credential that has `workflow` permission
to enable automated CI.

Firmware inspection helpers under `tools/` require Capstone. They operate on
the local dump; firmware images and board photos are excluded from Git.

MIT licensed; see [LICENSE](LICENSE).
