---
title: "TBoard R5A (RK3588S)"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/tboard-r5a"
---

# TBoard R5A

<img src="/img/r5a-hero.png" alt="TBoard R5A hero image: Rockchip RK3588S general-purpose development board" />

## Overview

TBoard R5A is a general-purpose development board built on the **Rockchip RK3588S** (8 nm).
It pairs an octa-core CPU (4× Cortex-A76 @ 2.4 GHz + 4× Cortex-A55 @ 1.8 GHz, 3 MB shared L3)
with a Mali-G610 MP4 GPU and a 6 TOPS NPU, supports 8K video decode/encode, and
exposes a full set of maker-friendly interfaces (HDMI, DP, USB 3.0, MIPI CSI/DSI,
40-pin header) on a compact **85 mm × 56 mm** board with four round mounting holes at the corners.

Typical use cases: edge AI and vision, multimedia players and signage, industrial
gateways, robotics controllers, and general Linux development.

## Key specifications

| Item | Specification |
|---|---|
| SoC | Rockchip RK3588S, 8 nm |
| CPU | 4× Cortex-A76 @ 2.4 GHz + 4× Cortex-A55 @ 1.8 GHz (8-core 64-bit), 3 MB shared L3 |
| GPU | ARM Mali-G610 MP4 |
| NPU | 6 TOPS (INT8), supports INT4/INT8/INT16 mixed operation, 3 cores |
| Video decode | H.265 / VP9 / AVS2 8K@60 fps, H.264 8K@30 fps, AV1 4K@60 fps, 1080P@60 fps MPEG-2 / VC-1 / VP8 |
| Video encode | H.264 / H.265 8K@30 fps |
| RAM | 4 / 8 / 16 GB, onboard 64-bit LPDDR4 / LPDDR4x |
| Storage | 32 / 64 / 128 GB eMMC module; microSD slot (SDR104) |
| Wireless | Onboard AIC8800 — Wi-Fi 6 (802.11a/b/g/n/ac/ax) over 4-bit SDIO @ 50 MHz, onboard antenna; Bluetooth 5.2 over `uart9m2` |
| Ethernet | 1× RJ45 — Realtek RTL8111/8168 on PCIe; the interface is `enP4p65s0` |
| Video out | 1× Micro HDMI (8Kp60), 1× Mini DP (4Kp60) |
| Camera | 1× MIPI CSI connector (IMX219-compatible modules), ISP up to 48 MP; the stock device tree enables an IMX219 (`rpi-camera-v2`) on I2C8 |
| Display | 1× MIPI DSI connector (15-pin FFC); the stock device tree enables a Raspberry Pi 7" 800×480 touchscreen on DSI0 |
| USB | 2× USB 3.0, 2× USB 2.0, 1× USB Type-C (power only) |
| Audio | ES8316 codec, 3.5 mm headset jack (with mic) |
| 40-pin header | GPIO / UART / I2C / SPI / PWM / CAN, 3.3 V logic (see [40-PIN Pinout](/r5a-pinout)) |
| RTC | Onboard HYM8563 RTC (`rtc0`) |
| Power | USB Type-C, 5 V / 3 A recommended, wide input 5–23 V (±5 %) |
| Dimensions | 85 mm × 56 mm, 46.6 g, 12-layer PCB, four round mounting holes at the corners |
| Temperature | 0 °C ~ 80 °C operating |
| OS images | TBoard Debian / Ubuntu images, see [Downloads](/downloads) |

## Board layout

![TBoard R5A board layout — front](/img/r5a-layout-front.jpg)

![TBoard R5A board layout — back](/img/r5a-layout-back.jpg)

## Interface summary

| Connector | Qty | Notes |
|---|---|---|
| Micro HDMI out | 1 | Up to 8Kp60. Use a Micro-HDMI → HDMI cable. |
| Mini DP out | 1 | Up to 4Kp60. Mini DP → HDMI requires an **active** converter cable. |
| USB 3.0 | 2 | Host ports; also used for firmware flashing with a USB dual-male cable. |
| USB 2.0 | 2 | Host ports. |
| USB Type-C (PWR IN) | 1 | Power input only, not a data port. |
| MIPI CSI | 1 | IMX219-compatible camera module. |
| MIPI DSI | 1 | 15-pin FFC display connector, 5 V / GND supplied from the 40-pin header. |
| 40-pin header | 1 | GPIO / UART / I2C / SPI / PWM / CAN, see [40-PIN Pinout](/r5a-pinout). |
| RJ45 | 1 | Ethernet, DHCP by default. |
| 3.5 mm jack | 1 | Headphone out + microphone in via ES8316. |
| microSD slot | 1 | Boot device or extra storage (SDR104 capable). |
| eMMC module slot | 1 | 32–128 GB modules. |

## Memory and storage options

| Item | Options |
|---|---|
| RAM (onboard 64-bit LPDDR4/4x) | 4 GB / 8 GB / 16 GB |
| eMMC module | 32 GB / 64 GB / 128 GB |

The datasheet lists three RAM tiers and three eMMC tiers.

## Power supply

- Power input: the USB Type-C connector marked **PWR IN**.
- Recommended adapter: **5 V / 3 A**. Wide input range: **5 V – 23 V (±5 %)**.
- Without active cooling the main SoC can exceed 60 °C under load — attach the
  heatsink/fan kit before long-running workloads.

## Buttons and LEDs

| Item | Qty | Behaviour |
|---|---|---|
| PWRON button | 1 | Power on / off and sleep-wake |
| Maskrom button | 1 | Hold while applying power to enter Maskrom flashing mode |
| Power LED (red) | 1 | Always on while the board is powered correctly |
| User LED (green) | 1 | Off by default, controlled from user space |

The Maskrom and Loader **pins** on the header achieve the same thing as the
button: short the pin named `Maskrom` (or `Loader`) to GND while powering up. The
button is the safer option because it cannot slip onto a neighbouring pin.

The LED class names are `led1-r` (red, GPIO0_D0) and `led2-g` (green, GPIO0_C4), both from the `leds` node in the board dts — use those exact names:

```bash
ls /sys/class/leds/
echo 1 | sudo tee /sys/class/leds/led2-g/brightness          # on
echo 0 | sudo tee /sys/class/leds/led2-g/brightness          # off
echo heartbeat | sudo tee /sys/class/leds/led2-g/trigger     # blink
```

The green LED staying dark while the red one is lit means the kernel is running
but the LED trigger is set to `none` — it is not a hardware fault.

## Board revisions

| Revision | Changes |
|---|---|
| V10 | Initial release |

Check the silkscreen marking before comparing a measurement with the schematic.
The design documents are in [Hardware Files](/hardware-files).

## Boot order

The R5A boots from **eMMC first**, then microSD. Keep this in mind when a card
with an old image is left inserted.

## Verified against hardware

The values below were read back from a TBoard R5A (Debian 11 image) and from the board device tree, and correct earlier revisions of this
page:

| Item | What the hardware reports |
|---|---|
| SDK / U-Boot | SDK `rk3588_linux_release_v1.6.0`; U-Boot 2017.09 |
| Ethernet | Realtek RTL8111/8168 on PCIe (`r8168`, PCI ID `10ec:8168`); the interface is **`enP4p65s0`**, not `eth0` |
| Wireless | **AIC8800** on 4-bit SDIO at 50 MHz (`wifi_chip_type = "aic8800"`, SDIO ID `5449:0145`); Bluetooth 5.2 over `uart9m2` |
| eMMC | `mmcblk0` ≈ 58.2 GiB usable (64 GB module), HS400 |
| Display | HDMI-A-1 `connected`, DP-1 `disconnected`; DSI0 drives the Raspberry Pi 7" touchscreen (`rpi_panel` on I2C4 `0x45`) |
| SPI | `&spi2` hosts the RK806 PMIC (`spi2.0`); no `/dev/spidev*`; SPI0/3/4 disabled |
| Camera | IMX219 (`rpi-camera-v2`) on I2C8 `0x10` → `csi2_dphy1` → ISP0; `/dev/media*` exposes the `rkcif`/`rkisp` pipeline |
| LEDs | `led1-r` (red) and `led2-g` (green) |
| RTC | `rtc0` = `rtc-hym8563 6-0051`; without a backup cell the clock falls back to 2021-01-01 |
| Watchdog | absent from the stock device tree — see [Others](/others) |
| Root filesystem | `rootfs` is a fixed 14 GiB partition; only `userdata` grows on first boot |
## Related

- [Quick Start](/quick-start) — assemble, download, flash, first boot.
- [40-PIN Pinout](/r5a-pinout) — full pinout table.
- [Downloads](/downloads) — firmware images and SDK sources.
- [Forum](https://forum.tboard.org)
