---
title: "Network routing (R5B)"
sidebar_label: "Network routing"
sidebar_position: 4
slug: "/r5b-network"
---

# Network routing (R5B)

TBoard R5B carries no Ethernet connector and no PHY. The RK3588S GMAC
controllers sit on the module; the PHY, magnetics and RJ45 jack belong to the
carrier board.

## Who provides what

| Item | On the module | On the carrier board |
|---|---|---|
| MAC | RK3588S GMAC controllers | — |
| PHY | — | RGMII Gigabit PHY (RTL8211, KSZ9031 class or similar) |
| Magnetics | — | Integrated magjack or discrete transformer |
| RJ45 | — | Connector with link / activity LEDs |
| Reference clock | Provided by the SoC or by the PHY, design choice | Crystal or clock buffer if the PHY is clock master |

The MAC side is routed through the 100-pin connectors as **RGMII** (and RMII
for 100 Mbps designs): MDIO / MDC management, TX and RX clocks, four data bits
per direction, and the TX / RX control lines.

## Design notes

- RGMII is source-synchronous. Length-match each data group to its clock and
  add the clock-to-data skew the PHY vendor specifies — the number differs
  between PHY families and is not a fixed rule of thumb.
- Keep MDIO / MDC away from the RGMII data pairs. They are slow signals, but
  they sit next to the 125 MHz clock and pick up crosstalk easily.
- PHY reset and interrupt are SoC side signals. Route them to the PHY and define
  them in the carrier board overlay, not in the module dts.
- For two independent ports, use both MACs — each needs its own PHY, magnetics
  and jack.
- PoE, if the product needs it, is entirely a carrier board feature: PD
  controller, DC/DC and the isolation are all on the baseboard. The module has
  no PoE circuitry and no 24 V input.

## Device tree

1. Keep the MAC node in the module dts.
2. Add the PHY node in the carrier board overlay: PHY address, reset GPIO,
   clock source and the RGMII delay values you actually measured.
3. Set the PHY mode (`rgmii`, `rgmii-id`, `rgmii-txid` or `rgmii-rxid`) to
   match where the delay is inserted — PHY side, MAC side or PCB.
4. Rebuild and flash the kernel image.

A wrong delay setting usually shows up as a link that negotiates but drops
packets under load, not as a dead link.

## Pin assignment

The RGMII groups and MDIO / MDC pins are part of the 100-pin connector
definition. See [Board-to-board pinout](/r5b-pinout); the connector table stays
pending until the module schematic with the connector pages is available.

## Related

- [Board-to-board pinout](/r5b-pinout) — connector definitions.
- [USB routing](/r5b-usb) — USB and Type-C routing.
- [Hardware notes](/r5b-hardware-notes) — measurements still to be taken.
