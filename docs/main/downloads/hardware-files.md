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

The design packages are published on the
[TBoard forum](https://forum.tboard.org/c/rk3588s/16) — see the
[R5A product topic](https://forum.tboard.org/t/45) and the
[R5B product topic](https://forum.tboard.org/t/46). They are the reference for
carrier boards, enclosures and repair work.

## R5A files

- [`TBoard-R5A_Product_Specification_EN_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/jYMzD1U4md4PMMY80cIJoBVSGjD.pdf)
- [`TBoard-R5A_产品规格书_中文版_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/aqX5Bg3E4NA0vTQAJPRz7rKphx2.pdf)
- [`原理图TBoard_R5A_V10.pdf`](https://forum.tboard.org/uploads/short-url/au3rQb8KHaiX7VmtcwgaLr8SXUW.pdf)
- [`位号图TBoard_R5A_V10.pdf`](https://forum.tboard.org/uploads/short-url/c8Yavuftk8crWN1QNNsPKsl3MM5.pdf)
- [`TBoard_R5A_V10_源文件_Cadence.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_源文件_PADS.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_结构文件_DXF.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_生产文件_Gerber.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_生产文件_SMT.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)

## R5B files

- [`TBoard-R5B_产品规格书_中文版_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/1KTOUF1XQnmY4Rf6V2zIqS9jDZy.pdf)
- [`TBoard-R5B_Product_Specification_EN_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/hJGAIMUDNPnrJD2MAyevaSwu6jP.pdf)
- [`原理图TBoard_R5B-B_V10_261117.pdf`](https://forum.tboard.org/uploads/short-url/kPzEYToN5XHDcKB9wTQ1TCAi4J8.pdf)
- [`位号图TBoard_R5B-B_V10_261117.pdf`](https://forum.tboard.org/uploads/short-url/pkPfeDtMoi9WBwWCGhedpUprtrE.pdf)
- [`TBoard_R5B_V10_源文件_Cadence.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_源文件_PADS.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_生产文件_Gerber.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_生产文件_SMT.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)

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
