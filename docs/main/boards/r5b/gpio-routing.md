---
title: "GPIO routing (R5B)"
sidebar_label: "GPIO routing"
sidebar_position: 7
slug: "/r5b-gpio"
---

# GPIO routing (R5B)

TBoard R5B exposes the RK3588S GPIO banks through the 100-pin connectors. Which
banks are brought out, and how many pins per connector, is part of the
connector definition — see [Board-to-board pinout](/r5b-pinout).

## Naming and numbering

RK3588S names GPIO pins as `GPIO<bank>_<port><pin>`, five banks of 32 pins:

```
GPIO0_A0 … GPIO0_D7   bank 0
GPIO1_A0 … GPIO1_D7   bank 1
...
GPIO4_A0 … GPIO4_D7   bank 4
```

In Linux the global number is:

```
bank × 32 + (port index × 8 + pin)
```

`GPIO3_C2` is therefore `3 × 32 + (2 × 8 + 2) = 114`. Ports are numbered A = 0,
B = 1, C = 2, D = 3.

## Electrical rules

- Most banks are 3.3 V logic. Some domains follow the IO rail the carrier board
  feeds them — check the rail before wiring a 1.8 V peripheral to a pin.
- **Never drive a relay, LED strip or motor straight from a pin.** The pin
  sources a few milliamps; use a MOSFET or a driver IC.
- **The reset state matters.** A pin that floats high during boot can energise a
  relay or enable an amplifier before Linux is up. Set pull-up / pull-down and
  the initial output level in the device tree, and check it on the scope.
- Pins are multiplexed. Before using one as plain GPIO, confirm it is not needed
  by I2S, I2C, PWM, UART or another function on the same connector group.

## Bringing a pin up

1. Pick the pin and confirm its pinmux function in the SoC datasheet.
2. Set direction, pull and initial level in the carrier board overlay.
3. Export the number in Linux and toggle it, or use `gpio-keys` / `gpio-leds`
   for buttons and LEDs.
4. Measure the level with a scope before connecting the real load — the reset
   window is where boards fail.

## Device tree reference

```dts
/ {
    gpio-keys {
        compatible = "gpio-keys";
        button-power {
            gpios = <&gpio1 0 GPIO_ACTIVE_LOW>;   /* GPIO1_A0, global 32 */
            linux,code = <KEY_POWER>;
        };
    };

    leds {
        compatible = "gpio-leds";
        led-status {
            gpios = <&gpio2 9 GPIO_ACTIVE_HIGH>;  /* GPIO2_B1, global 73 */
            default-state = "off";
        };
    };
};
```

Pin groups and the exact set of exposed GPIOs stay pending until the module
schematic with the connector pages is available.

## Related

- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [Network routing](/r5b-network) — PHY reset and interrupt lines.
- [USB routing](/r5b-usb) — OTG role and VBUS enable lines.
- [Hardware notes](/r5b-hardware-notes) — measurements still to be taken.
