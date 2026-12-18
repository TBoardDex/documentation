---
title: "Orange Pi CM5 Tablet"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/r5b-orangepi-cm5-tablet"
---

# Orange Pi CM5 Tablet

The **Orange Pi CM5 Tablet** is the reference carrier board used to bring up and
debug the TBoard R5B module. Everything on this page is read from its device
tree, so the values are concrete, not design guidance.

The R5B module itself has no display, network, USB, audio or camera connectors;
those interfaces only become usable once the module is mated with a carrier
board like this one.

![Orange Pi CM5 Tablet — front, annotated](/img/cm5-tablet-front.jpg)

![Orange Pi CM5 Tablet — back](/img/cm5-tablet-back.jpg)

## Device tree

The carrier board is described by a top-level board dts plus four included
fragments:

| File | Role |
|---|---|
| Board dts | Top-level: SoC, regulators, wireless, audio, USB, PCIe, charger, fan |
| LCD fragment | DSI1 panel (800×1280), backlight, GT9xx touch |
| Camera 1 fragment | OV13855 on I2C1 → `csi2_dphy0` → `mipi2_csi2` → `rkisp0_vir1` |
| Camera 2 fragment | IMX219 on I2C6 → `csi2_dcphy0` → `mipi0_csi2` → `rkisp1_vir0` |
| Camera 3 fragment | IMX219 (or OV5647) on I2C7 → `csi2_dcphy1` → `mipi1_csi2` → `rkisp1_vir1` |

The four fragments are included from the top-level dts after the SoC includes
(`rk3588s.dtsi`, `rk3588-rk806-single.dtsi`, `rk3588-linux.dtsi`).

## Peripheral map

| Peripheral | Node / bus | Notes |
|---|---|---|
| HDMI | `&hdmi0` (VP0) | `enable-gpios = <&gpio4 RK_PB5>`, CEC enabled |
| DisplayPort | `&dp0` (VP1) | Routed through `&usbdp_phy0` as Type-C DP alt mode |
| MIPI DSI | `&dsi1` (VP2), `panel@0` | 800×1280, 4 lanes, RGB888, `simple-panel-dsi` |
| Backlight | `&backlight` → `&pwm14` | `pwm-backlight`, 25 kHz period |
| Panel power | `vcc3v3_lcd1_n` | GPIO3_C3 active-high |
| Backlight enable | `lcd_bl_en` (gpio-leds) | GPIO3_B1 active-high |
| Touch | `gt9xx@14` on I2C1 | Goodix GT9xx, INT GPIO0_C4, reset GPIO0_C7 |
| Audio codec | `es8388@11` on I2C3 | ES8388, MCLK = `mclkout_i2s2` 12.288 MHz |
| Speaker amp | `aw87xxx_pa1/2@59/5a` on I2C1 | 2× Awinic AW87xxx |
| Sound card | `es8388_sound` | `rockchip,multicodecs-card`, CPU `&i2s2_2ch` |
| Wi-Fi | `wireless_wlan` / `&sdio` | AP6256 on 4-bit SDIO |
| Bluetooth | `wireless_bluetooth` / `&uart9` | UART9, reset GPIO0_D3 |
| M.2 NVMe | `&pcie2x1l2` | M-key, reset GPIO3_D1 |
| USB-C | `fusb302@22` on I2C6 | PD controller, dual role, DP alt mode |
| USB OTG | `&usbdrd_dwc3_0` | `dr_mode = "otg"`, `usb-role-switch` |
| USB 2.0 host | `&u2phy2` / `&u2phy3` + EHCI/OHCI | One host port |
| USB 3.0 host | `&usbhost3_0` / `&usbhost_dwc3_0` | `dr_mode = "host"` |
| Camera | `ov13855@36` on I2C1, `imx219@10` on I2C6 and I2C7 | two IMX219 (`rpi-camera-v2`) and camera 1 (OV13855) |
| RTC | `hym8563@51` on I2C7 | HYM8563 |
| Battery charger | `sc89890@6a` on I2C6 | SC89890, 4.4 V / 4 A |
| Fan | `fan` → `&pwm15` | `pwm-fan`, 20 kHz, 6 cooling levels |
| Status LED | `leds` | GPIO4_B6, `heartbeat` trigger |
| IR remote | `&pwm11` | `rockchip,remotectl-pwm` |
| Watchdog | `&wdt` | Enabled |
| eMMC | `&sdhci` | HS400 |
| microSD | `&sdmmc` | — |
| 26-pin header | GPIO expansion | See [26-pin header](/r5b-orangepi-cm5-tablet-26pin) |

There is **no GMAC / Ethernet PHY node** in this carrier's dts: wired networking
is not wired up on this baseboard; the M.2 slot is a PCIe NVMe slot, not an
Ethernet slot.

## Pages in this section

- [Display](/r5b-orangepi-cm5-tablet-display) — HDMI, DP and the MIPI DSI panel.
- [Audio](/r5b-orangepi-cm5-tablet-audio) — ES8388 codec and speaker amps.
- [Camera](/r5b-orangepi-cm5-tablet-camera) — three camera connectors.
- [USB / Type-C](/r5b-orangepi-cm5-tablet-usb) — FUSB302 PD and OTG.
- [Network](/r5b-orangepi-cm5-tablet-network) — wireless and NVMe.
- [Power & storage](/r5b-orangepi-cm5-tablet-power) — charger, RTC, storage, misc.
- [26-pin header](/r5b-orangepi-cm5-tablet-26pin) — GPIO expansion header pin definition.
