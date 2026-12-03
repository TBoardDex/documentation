---
title: "R5B hardware verification notes"
sidebar_label: "Hardware notes"
sidebar_position: 9
slug: "/r5b-hardware-notes"
---

# R5B hardware verification notes

Values on this page must come from an actual R5B module running the stock  
TBoard Debian image with the stock device tree. Nothing here is inferred from  
a similar board: R5B has no onboard network, audio or display connectors, so  
those readings do not transfer.

<!-- TODO: replace every "Pending" row once a physical module and a carrier
     board are available. Delete the TODO comments before publishing. -->

| Item | Measured value |
|---|---|
| SDK / U-Boot | Pending |
| Module revision | Pending |
| eMMC capacity as seen by the kernel | Pending (`mmcblk0`, expected 32/64/128/256 GB option) |
| PMIC | RK806-1 (from schematic, to be confirmed on `i2c` bus) |
| Ethernet | Not applicable on module — depends on carrier board PHY |
| Wireless | Not applicable on module — depends on carrier board module |
| Display | Not applicable on module — depends on carrier board output |
| Camera | Not applicable on module — depends on carrier board CSI |
| RTC | Pending |
| Watchdog | Pending |
| Root filesystem layout | Pending |
| Idle power (module only) | Pending |
| SoC temperature, idle / load | Pending |

## What still has to be measured

1. Boot log and U-Boot version on a reference carrier board.
2. eMMC device name and usable capacity per storage option.
3. `i2c` detection of the RK806-1 PMIC.
4. RTC behaviour without a backup battery.
5. Watchdog presence in the stock device tree.
6. Idle and load power drawn by the module alone (carrier board excluded).
7. SoC surface temperature at idle and under sustained load, with and without
   a heatsink.
