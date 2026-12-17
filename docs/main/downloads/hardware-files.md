---
title: "Hardware Files"
sidebar_label: "Hardware Files"
sidebar_position: 2
slug: "/hardware-files"
---

# Hardware Files

![Hardware documentation package placeholder 960 x 540 px](/img/placeholder-960x540.png)

> Image placeholder: **960 × 540 px** (suggested use: document / drawing package overview). Replace it later
> with a verified image of the same dimensions.

The R5A design package is published on the
[TBoard forum](https://forum.tboard.org/c/rk3588s/16) — see the
[R5A product topic](https://forum.tboard.org/t/45) (the R5B core board has
[its own topic](https://forum.tboard.org/t/46)). It is the reference for carrier
boards, enclosures and repair work.

Access is split into two tiers:

- **No registration needed**: the PDF documents — datasheet, schematic PDF and
  assembly drawing PDF — download directly from the public topic.
- **Forum account required**: the source and production files — Cadence `.DSN`,
  PADS `.pcb`, Gerber, pick-and-place coordinates, BOM, DXF / STEP and the
  quality inspection report. Their file names are listed in the public topic;
  downloading them requires signing in.

## What the package contains

| File | Format | Access | Use |
|---|---|---|---|
| Datasheet | PDF | Public download | Board specifications, interfaces, electrical and thermal limits |
| Schematic | PDF | Public download | Net-level reference for every connector and rail |
| Assembly drawing | PDF | Public download | Reference designators and component placement |
| Schematic source | Cadence `.DSN` | Forum account | Editable schematic for design reuse |
| PCB layout | PADS `.pcb`, Gerber | Forum account | Layer stack-up, impedance, keep-out zones |
| Pick-and-place coordinates | — | Forum account | Production placement data |
| 2D drawing | DXF | Forum account | Enclosure cut-outs and mounting holes |
| 3D model | STEP | Forum account | Mechanical integration |
| BOM | XLSX / PDF | Forum account | Component list, alternates per revision |
| Connector datasheets | PDF | See the forum topic | Mating part numbers for FPC, fan, RTC and 40-pin headers |
| Quality inspection report | PDF | Forum account | Factory test results for the production batch |

Pin-level information is on the [R5A 40-PIN Pinout](/r5a-pinout) page; this page
only covers the downloadable documents.

## Board revisions

| Revision | Changes |
|---|---|
| V10 | Initial release |

Check the revision printed on the silkscreen (and the Wi-Fi module marking)
before comparing a measurement with a schematic; the current production
revision is V10.

## Using the files

- **Mounting**: use the STEP model for the enclosure and keep the antenna area
  clear — the onboard Wi-Fi antenna must not sit under a metal plate.
- **Thermals**: the SoC and the LPDDR4 stacks are the hot spots; a heatsink
  contact area drawing is included in the 2D package.
- **Power**: the Type-C input accepts **5 V – 23 V**. When designing a carrier
  board, keep the input protection and do not back-feed 5 V into the 40-pin
  header.
- **Connector mating parts**: the FPC connectors are 0.5 mm pitch for CSI/DSI,
  0.8 mm pitch for the fan and RTC battery connectors. Wrong pitch is the most
  common cause of a "dead" camera or display.

## Rebuild or verify a board

1. Compare the revision marking with the schematic revision.
2. Check the rails listed in the schematic before replacing a component —
   measure 3.3 V, 5 V and the DRAM rail.
3. When a rail is missing, the PMIC (RK806) is usually the first suspect; the
   schematic shows the test points.
4. After a repair, run the checks on [First Boot](/first-boot) and the interface
   scans on [GPIO](/gpio) and [I2C](/i2c).

## Related

- [TBoard R5A](/tboard-r5a) — specifications and connectors.
- [R5A 40-PIN Pinout](/r5a-pinout) — header pin assignment.
- [Downloads](/downloads) — where every package lives.
- [Tools & Drivers](/tools) — software needed to bring a repaired board up.
