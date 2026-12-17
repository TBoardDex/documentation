---
title: "Tools & Drivers"
sidebar_label: "Tools"
sidebar_position: 5
slug: "/tools"
---

# Tools & Drivers

![Flashing toolchain overview placeholder 960 x 540 px](/img/placeholder-960x540.png)

> Image placeholder: **960 × 540 px** (suggested use: build or download flow diagram). Replace it later
> with a verified image of the same dimensions.

Every tool below is published in the `/TBoard/开发工具/windows` folder of the
[Baidu Netdisk (百度网盘)](https://pan.baidu.com/s/1tFGvDcyhq7s8G1umw80iNw?pwd=qf5j)
(share code `qf5j`). Most are portable archives — unzip and run, no installer.

## Windows

| Tool | File on the netdisk | Executable | Purpose |
|---|---|---|---|
| RK Driver Assistant | `DriverAssitant_v5.14.zip` | `DriverInstall.exe` | USB driver for Maskrom / Loader mode. Uninstall the old driver first |
| RKDevTool | `RKDevTool_Release_v3.37.zip` | `RKDevTool.exe` | Flash `update.img` to eMMC, flash single partitions |
| FactoryTool | `FactoryTool_v1.91.zip` | `FactoryTool.exe` | Batch flashing for production |
| CH340 driver | `CH341SER.EXE` | `CH341SER.EXE` | USB-to-serial adapter used for the debug console |
| MobaXterm | `MobaXterm_Portable_v26.6.zip` | portable | Serial console and SSH client in one window |

Run every flashing tool **as administrator**. If RKDevTool reports
`Download Boot Fail`, the cause is almost always the cable, a USB hub, or a
front-panel port — use a rear port and the shortest cable you have.

## Linux and macOS

| Tool | Purpose |
|---|---|
| `upgrade_tool` (Rockchip) | Flash `update.img` from a Linux host over USB |
| `rkdeveloptool` | Open-source alternative for the same job |
| `dd` / `xzcat` | Write a microSD image |
| balenaEtcher | Cross-platform microSD writer with verification |

`upgrade_tool` lives in the SDK at `tools/linux/Linux_Upgrade_Tool/`:

```bash
sudo ./upgrade_tool ld                     # list connected devices and the mode
sudo ./upgrade_tool uf update.img          # write and reboot
sudo ./upgrade_tool uf update.img -noreset # write, keep the device in Loader mode
```

`ld` prints `Mode=Maskrom` or `Mode=Loader`. If nothing is listed, the board is
not in flashing mode or the USB cable carries no data.

## Entering flashing mode

| Mode | How to enter | When to use |
|---|---|---|
| Maskrom | Short the **Maskrom** pin to GND while applying power | eMMC empty or bootloader broken |
| Loader | Short the **Loader**/Recovery pin to GND while applying power | Normal upgrade, or after `reboot loader` |
| ADB | Booted system with USB debugging | `RKDevTool` can switch an ADB device to Rockusb |

Flashing requires **two** connections: the USB A-to-A cable from the PC to a
USB 3.0 port for data, and the Type-C supply into **PWR IN** for power.

## Which tool for which image

| Image | Tool |
|---|---|
| `*.img` / `*.img.xz` for microSD | balenaEtcher, Win32DiskImager, `dd` |
| `update.img` for eMMC | RKDevTool (Windows) or `upgrade_tool` (Linux) |
| Single partition for debugging | RKDevTool **Advanced** tab, `upgrade_tool di -p` |

## Related

- [Firmware Images](/firmware-images) — which image to download.
- [Flashing the Image](/flashing) — the full procedure.
- [USB](/usb) — ports, cables and power budget.
- [UART & Serial](/uart-serial) — serial adapter wiring for the console.
