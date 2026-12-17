---
title: "Downloads"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/downloads"
---

# Downloads

![TBoard resource overview placeholder 960 x 540 px](/img/placeholder-960x540.png)

> Image placeholder: **960 × 540 px** (suggested use: build or download flow diagram). Replace it later
> with a verified image of the same dimensions.

Every TBoard resource for the R5A — system images, SDK sources, flashing tools and
hardware design files — is published in the following places:

| Location | Contents |
|---|---|
| [Baidu Netdisk (百度网盘)](https://pan.baidu.com/s/1tFGvDcyhq7s8G1umw80iNw?pwd=qf5j) (share code `qf5j`) | Flashing images, tools, chip datasheets |
| [TBoardDex on GitHub](https://github.com/TBoardDex) | SDK manifest, kernel and U-Boot sources |
| [Forum](https://forum.tboard.org) | Release announcements, verified checksums, hardware design files and QC reports — see [Hardware Files](/hardware-files) |

## Where to start

1. **Just want to boot the board?** Download a Debian or Ubuntu image from
   [Firmware Images](/firmware-images), write it with the tools on
   [Tools & Drivers](/tools), then follow [Flashing](/flashing).
2. **Building your own image?** Start with [SDK & Sources](/sdk-sources).
3. **Designing hardware or a carrier board?** Take the schematic, DXF and STEP
   files from [Hardware Files](/hardware-files).

## Board index

| Board | SoC | Hardware files | Firmware images | SDK & sources | Tools |
| --- | --- | --- | --- | --- | --- |
| TBoard R5A | RK3588S | [Design files](/hardware-files) | [Images](/firmware-images) | [SDK](/sdk-sources) | [Tools](/tools) |

Add one row per board as new platforms arrive. Keep every download link on
TBoard-owned storage and point release notes at the forum.

## How the Drive is organised

| Section | What you find there |
|---|---|
| Read before use | Known issues, precautions and image-specific notes |
| Development tools | USB drivers, flashing tools, SD-card tools, serial terminals |
| Linux image | Debian and Ubuntu images per board and board revision |
| Android image | Android images where a board supports them |
| Rockchip official documentation | SoC peripheral manuals referenced by these pages |
| SDK source code | SDK source packages, matching the GitHub trees |

Hardware design files (schematic, PCB layout, 2D/3D drawings, BOM) and the quality
inspection reports are no longer on the drive — they are published on the
[forum](https://forum.tboard.org/c/rk3588s/16), see [Hardware Files](/hardware-files).

Folder names and contents are updated in place — always take the newest file
from the folder instead of a copy passed around by e-mail.

## Naming, versions and revisions

- Image file names carry **board**, **distribution**, **desktop variant** and
  **build date**. Two files that differ only in date are different builds; read
  the release note before replacing a working image.
- `update.img` is the **eMMC/factory** image (whole-disk, flashed with RKDevTool
  or `upgrade_tool`). A plain `.img` / `.img.xz` is the **microSD** image.
- Match the **board revision** printed on the silkscreen; the current
  production revision is V10. Design documents are on [Hardware Files](/hardware-files).
- The default login of every official image is `tboard` / `tboard`
  (`root` / `root` for the administrator account) — change it after the first
  boot, see [First Boot](/first-boot).

## Verify a download

Compare the MD5 of the file you downloaded with the value published in the
`-md5.txt` file.

**Windows** (run in cmd):

```bat
certutil -hashfile TBoard-R5A-ubuntu22.04-GNOME-V1.0.0.img MD5
```

<img src="/img/r5a-md5-windows.png" alt="Verifying MD5 with certutil on Windows" width="700" />

**Linux** (`md5sum`):

```bash
md5sum TBoard-R5A-debian11-Xfce-V1.0.0.img
```

<img src="/img/r5a-md5-linux.png" alt="Verifying MD5 with md5sum on Linux" width="700" />

An image that fails the check will usually fail halfway through flashing, so
verify before writing.

## Writing checklist

- Use only TBoard-owned domains and download endpoints.
- Keep board-specific parameters on the [TBoard R5A](/tboard-r5a) page.
- Put images in `static/img/` and reference them as `/img/...`.
- Avoid raw angle brackets in MDX; wrap placeholders such as `<SoC>` in backticks.

## Related

- [Firmware Images](/firmware-images) — Debian / Ubuntu images for the R5A.
- [Tools & Drivers](/tools) — RKDevTool, upgrade_tool.
- [SDK & Sources](/sdk-sources) — manifest, kernel, U-Boot.
- [Hardware Files](/hardware-files) — schematic, DXF, 3D, BOM.
