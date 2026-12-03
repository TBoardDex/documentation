---
title: "R5B board-to-board pinout"
sidebar_label: "Board-to-board pinout"
sidebar_position: 2
slug: "/r5b-pinout"
---

# R5B board-to-board pinout

TBoard R5B exposes the RK3588S resource through three 100-pin board-to-board
connectors on the back of the module. This page documents that assignment.

<!-- TODO: fill in from the reference schematic "TBoard R5B-V10 261117.pdf".
     Do not publish pin numbers that have not been checked against the schematic. -->

## Connector overview

| Connector | Position | Main signals | Status |
|---|---|---|---|
| J1 | Back, top edge | To be confirmed from schematic | Pending |
| J2 | Back, left edge | To be confirmed from schematic | Pending |
| J3 | Back, bottom edge | To be confirmed from schematic | Pending |

## Signal groups carried on the connectors

| Group | Typical signals |
|---|---|
| Display | HDMI 2.1 TX, DP 1.4 lane, MIPI-DSI |
| Camera | MIPI-CSI D-PHY |
| Network | Gigabit Ethernet RGMII / PCIe |
| USB | USB 3.0, USB 2.0 host |
| Audio | I2S / PDM, codec control |
| Debug and control | UART, JTAG, reset, power key |
| Expansion | GPIO, I2C, SPI, PWM, CAN, SDIO |

## Notes

- Signal names follow the RK3588S datasheet naming; the carrier board is
  responsible for level shifting and ESD protection on exposed ports.
- Power rails are supplied **to** the module from the carrier board. Check the
  current budget of each rail against the reference schematic before designing
  a baseboard.
