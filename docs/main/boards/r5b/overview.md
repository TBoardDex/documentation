---
title: "TBoard R5B (RK3588S SoM)"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/tboard-r5b"
---

# TBoard R5B

![TBoard R5B: Rockchip RK3588S system-on-module](/img/r5b-hero.jpg)

## Overview

TBoard R5B is a **system-on-module (SoM)** built on the **Rockchip RK3588S** (8 nm).  
It is a component: a 55 x 40 mm module that carries the SoC, RAM, eMMC and PMIC, and  
brings the full RK3588S resource out through **three 100-pin board-to-board  
connectors** for a customer-designed carrier board.

The modular split follows a simple rule: everything that belongs to the SoC  
lives on the module, and everything that belongs to the product — display,  
network, USB, audio, wireless, power input — is defined by the carrier board.  
That keeps the module reusable across different products while the carrier  
board absorbs the I/O that each project actually needs.

Typical use cases: edge AI and vision, video processing, industrial control,  
robotics controllers, and general Linux development on a custom baseboard.

## Key specifications

| Item                  | Specification                                                                                              |
| --------------------- | ---------------------------------------------------------------------------------------------------------- |
| SoC                   | Rockchip RK3588S, 8 nm                                                                                     |
| CPU                   | 4x Cortex-A76 @ 2.4 GHz + 4x Cortex-A55 @ 1.8 GHz (8-core 64-bit), 3 MB shared L3                                          |
| GPU                   | ARM Mali-G610 MP4 (Valhall), OpenGL ES 1.1 / 2.0 / 3.2, OpenCL 2.2, Vulkan 1.2, AFBC 1.3, integrated 2D engine                                                                                          |
| NPU                   | 6 TOPS (INT8), supports INT4 / INT8 / INT16 / FP16 / BF16 / TF32 mixed operation, 3 cores                  |
| Video decode          | H.265 / VP9 8K@60, H.264 8K@30, AV1 4K@60, MPEG-2 / MPEG-1 / VC-1 / VP8 1080P@60                           |
| Video encode          | H.264 / H.265 8K@30                                                                                        |
| ISP                   | Fully hardware ISP, up to 48 MP; HDR, 3A, LSC, 3DNR, 2DNR, sharpening, defog, fisheye and Gamma correction |
| Display controller    | Multi-display engine, up to 8K@60 output, multi-screen independent display; integrated eDP / DP / HDMI 2.1 / MIPI-DSI |
| RAM                   | 2 / 4 / 8 / 16 / 32 GB, 64-bit LPDDR4 / LPDDR4x / LPDDR5 (option dependent)                                |
| Storage               | 32 / 64 / 128 / 256 GB eMMC module                                                                         |
| PMIC                  | Rockchip RK806-1 on module                                                                                 |
| Board-to-board        | 3 x 100-pin connectors (SoC display, network, USB, audio, GPIO)                                            |
| Wireless              | None on module — Wi-Fi / Bluetooth is provided by the carrier board                                        |
| I/O connectors        | None on module — all external ports live on the carrier board                                              |
| Power                 | Fed from the carrier board through the 100-pin connectors; voltage and current follow the baseboard design |
| Module size           | 55 x 40 mm (per reference design drawing)                                                                  |
| Mounting              | Four circular mounting holes, suitable for carrier board or heatsink fixing                                |
| Operating temperature | 0 °C ~ 80 °C                                                                                               |
| Weight                | To be measured (pending physical sample)                                                                   |
| OS images             | TBoard Debian / Ubuntu images, see [Downloads](/downloads)                                                 |

The 55 x 40 mm figure is the board outline marked on the reference design
drawing and does not include the connector or heatsink height. All three
board-to-board connectors sit on the back of the module, so the carrier board
must reserve the mating connectors plus their stacking height.

## Board layout

Module front: SoC, LPDDR4/4x, eMMC module and the RK806-1 PMIC.

![TBoard R5B module front](/img/r5b-front.jpg)

Module back: three 100-pin board-to-board connectors and the 55 x 40 mm outline.

![TBoard R5B module back](/img/r5b-back.jpg)

## Board-to-board connectors

All external interfaces of an R5B-based product are routed through three  
100-pin connectors on the back of the module. Pin assignment follows the  
reference schematic; see [Board-to-board pinout](/r5b-pinout) for the  
connector-by-connector definition.

## Power and thermals

**Power input.** The module has no power input of its own. It is powered from
the carrier board through the 100-pin connectors, so the input voltage range
and current budget are properties of the baseboard design, not of the module.
They have to be fixed together with the carrier board.

**Power management.** The RK806-1 PMIC on the module handles the RK3588S power
rails, power-up sequencing and voltage scaling. The carrier board only has to
supply the main input rail; it does not need to replicate the RK3588S
sequencing tree.

**Rail values.** Voltage levels, tolerance and current per rail are defined in
the reference schematic (`TBoard_R5B-B_V10_261117.pdf`). Confirm them there
before designing a baseboard — do not copy values from other RK3588S modules,
their rail budget and sequencing differ.

**Wireless.** No wireless module is integrated. Wi-Fi and Bluetooth are
implemented on the carrier board and routed through the 100-pin connectors.

**Thermal.** Without effective cooling the SoC surface can exceed 60 °C. Fit a
heatsink or fan before long-duration runs — the module is designed to be fixed
to the carrier board or to a heatsink through its four mounting holes.
A thermal pad plus heatsink above the SoC is the usual arrangement; measure the
SoC surface temperature after assembly.

## Software support

Factory images: Debian / Ubuntu. See [Downloads](/downloads) for images, SDK  
source and device tree.

## Reference carrier board

R5B needs a carrier board to expose any I/O. The module is currently brought up
and debugged on a reference carrier board. Its device tree provides HDMI + DP
(Type-C alt mode) + a 800×1280 MIPI-DSI touch panel, ES8388 audio with dual
speaker amps, two IMX219 cameras, a full-featured USB-C port (FUSB302 PD + DP
alt mode), AP6256 Wi-Fi / Bluetooth, an M.2 NVMe slot, battery charging
(SC89890) and an RTC.

The complete peripheral-to-device-tree map, with DTS snippets, is on the
[Reference carrier](/r5b-orangepi-cm5-tablet) page.

## Related pages

- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [Reference carrier](/r5b-orangepi-cm5-tablet) — device tree and peripheral map of the
  reference carrier board.
