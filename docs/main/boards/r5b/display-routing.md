---
title: "Display routing (R5B)"
sidebar_label: "Display routing"
sidebar_position: 3
slug: "/r5b-display"
---

# Display routing (R5B)

TBoard R5B carries no display connector of its own. The RK3588S display
controllers sit on the module and the signals leave through the three 100-pin
board-to-board connectors, so every output connector, panel and backlight lives
on the carrier board.

## Display interfaces available from the module

| Interface | Path | Typical use on a carrier board |
|---|---|---|
| HDMI 2.1 | SoC HDMI TX → 100-pin connector | HDMI Type-A connector with ESD array and level protection |
| DP | SoC DP → 100-pin connector | DisplayPort connector, or USB-C DP alt mode |
| eDP | SoC eDP → 100-pin connector | eDP panel FPC, or an eDP-to-LVDS bridge for older panels |
| MIPI-DSI | SoC DSI lanes → 100-pin connector | MIPI panel FPC, or a DSI-to-LVDS / DSI-to-RGB bridge |

Up to 8K@60 output and independent multi-screen operation are properties of the
RK3588S display engine. What a product actually reaches depends on how many
lanes and which connector you route on the carrier board — the module does not
fix that for you.

## What the carrier board has to provide

- Output connector and ESD protection for each external display port
- HPD (hot-plug detect) and DDC / EDID lines for HDMI and DP — they are SoC
  side signals and have to reach the connector
- Panel power rails and a backlight driver for DSI / eDP panels; the module does
  not switch panel power
- Touch controller I2C and interrupt lines, if the panel is a touch panel
- Impedance-controlled differential pairs, length-matched within each pair and
  referenced to a solid ground plane

## Device tree

The module dts describes the SoC display controllers only. Panel timing, the
connector node, backlight PWM and HPD GPIO belong to the carrier board overlay:

1. Start from the module dts.
2. Add a panel node with the timing values taken from the panel datasheet.
3. Bind the DSI or eDP host to that panel node.
4. Add the backlight PWM and enable GPIO in the overlay.
5. Rebuild the kernel and flash the image.

Keep the module overlay untouched — that is what makes the same module reusable
across products.

## Pin assignment

The lane groups that carry HDMI, DP, eDP and DSI are part of the 100-pin
connector definition. See [Board-to-board pinout](/r5b-pinout); the
connector-by-connector table stays pending until the module schematic with the
connector pages is available.

## Related

- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [Software and BSP](/r5b-software) — images and device tree layout.
- [Hardware notes](/r5b-hardware-notes) — measurements still to be taken.
