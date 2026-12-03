---
title: "R5B software and BSP"
sidebar_label: "Software and BSP"
sidebar_position: 8
slug: "/r5b-software"
---

# Software and BSP

## Factory images

TBoard R5B ships with **Debian / Ubuntu** images built from the TBoard BSP.

Because the module has no onboard display, network or USB connectors, the image
is normally brought up on a carrier board: the boot log, network and display
output all come from the baseboard, not from the module.

## Where to get the files

- [Downloads](/downloads) — firmware images and flashing notes
- [SDK sources](/sdk-sources) — kernel, U-Boot and build scripts
- [Tools](/tools) — flashing and debug utilities
- [Hardware files](/hardware-files) — schematics, layout and mechanical files

## Device tree

The device tree for R5B describes the module itself: SoC, memory, eMMC and the
RK806-1 PMIC. Anything that belongs to the product — display panel, Ethernet
PHY, USB, audio codec, wireless — is described by the **carrier board** device
tree overlay, not by the module dts.

When you design a baseboard, start from the module dts and add your own overlay
for the peripherals you route out. Keep the two separate: it makes the module
reusable across several products.

## Kernel

Image kernel version, device tree files and patch set are listed next to each
image on the [Downloads](/downloads) page. Check that page for the current
release rather than relying on a version number quoted elsewhere.
