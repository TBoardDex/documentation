---
title: "Orange Pi CM5 Tablet"
sidebar_label: "概览"
sidebar_position: 1
slug: "/r5b-orangepi-cm5-tablet"
---

# Orange Pi CM5 Tablet

**Orange Pi CM5 Tablet** 是用于调试 TBoard R5B 核心板的参考底板。本页内容全部来自
它的设备树，是具体配置，不是设计指导。

R5B 模块本身没有显示、网络、USB、音频和摄像头连接器；这些接口只有在与底板对接后
才真正可用。

![Orange Pi CM5 Tablet —— 正面标注图](/img/cm5-tablet-front.jpg)

![Orange Pi CM5 Tablet —— 背面](/img/cm5-tablet-back.jpg)

## 设备树

参考底板由一个顶层板级 dts 加四个引入的片段描述：

| 文件 | 作用 |
|---|---|
| 板级 dts | 顶层：SoC、稳压器、无线、音频、USB、PCIe、充电、风扇 |
| LCD 片段 | DSI1 屏（800×1280）、背光、GT9xx 触摸 |
| 摄像头 1 片段 | I2C1 上的 OV13855 → `csi2_dphy0` → `mipi2_csi2` → `rkisp0_vir1` |
| 摄像头 2 片段 | I2C6 上的 IMX219 → `csi2_dcphy0` → `mipi0_csi2` → `rkisp1_vir0` |
| 摄像头 3 片段 | I2C7 上的 IMX219（或 OV5647） → `csi2_dcphy1` → `mipi1_csi2` → `rkisp1_vir1` |

四个片段在 SoC include（`rk3588s.dtsi`、`rk3588-rk806-single.dtsi`、
`rk3588-linux.dtsi`）之后被顶层 dts 引入。

## 外设映射

| 外设 | 节点 / 总线 | 说明 |
|---|---|---|
| HDMI | `&hdmi0`（VP0） | `enable-gpios = <&gpio4 RK_PB5>`，启用 CEC |
| DisplayPort | `&dp0`（VP1） | 经 `&usbdp_phy0` 走 Type-C DP alt mode |
| MIPI DSI | `&dsi1`（VP2）、`panel@0` | 800×1280，4 lane，RGB888，`simple-panel-dsi` |
| 背光 | `&backlight` → `&pwm14` | `pwm-backlight`，周期 25 kHz |
| 屏供电 | `vcc3v3_lcd1_n` | GPIO3_C3 高有效 |
| 背光使能 | `lcd_bl_en`（gpio-leds） | GPIO3_B1 高有效 |
| 触摸 | I2C1 上的 `gt9xx@14` | 汇顶 GT9xx，INT GPIO0_C4，复位 GPIO0_C7 |
| 音频 codec | I2C3 上的 `es8388@11` | ES8388，MCLK = `mclkout_i2s2` 12.288 MHz |
| 喇叭功放 | I2C1 上的 `aw87xxx_pa1/2@59/5a` | 2× Awinic AW87xxx |
| 声卡 | `es8388_sound` | `rockchip,multicodecs-card`，CPU `&i2s2_2ch` |
| Wi-Fi | `wireless_wlan` / `&sdio` | AP6256，4-bit SDIO |
| 蓝牙 | `wireless_bluetooth` / `&uart9` | UART9，复位 GPIO0_D3 |
| M.2 NVMe | `&pcie2x1l2` | M-key，复位 GPIO3_D1 |
| USB-C | I2C6 上的 `fusb302@22` | PD 控制器，双角色，DP alt mode |
| USB OTG | `&usbdrd_dwc3_0` | `dr_mode = "otg"`，`usb-role-switch` |
| USB 2.0 host | `&u2phy2` / `&u2phy3` + EHCI/OHCI | 一个 host 口 |
| USB 3.0 host | `&usbhost3_0` / `&usbhost_dwc3_0` | `dr_mode = "host"` |
| 摄像头 | I2C1 上的 `ov13855@36`、I2C6 与 I2C7 上的 `imx219@10` | 两个 IMX219（`rpi-camera-v2`）与摄像头 1（OV13855） |
| RTC | I2C7 上的 `hym8563@51` | HYM8563 |
| 充电 | I2C6 上的 `sc89890@6a` | SC89890，4.4 V / 4 A |
| 风扇 | `fan` → `&pwm15` | `pwm-fan`，20 kHz，6 档 |
| 状态灯 | `leds` | GPIO4_B6，`heartbeat` 触发 |
| 红外遥控 | `&pwm11` | `rockchip,remotectl-pwm` |
| 看门狗 | `&wdt` | 已启用 |
| eMMC | `&sdhci` | HS400 |
| microSD | `&sdmmc` | — |
| 26-pin 排针 | GPIO 扩展 | 见 [26-pin 排针](/r5b-orangepi-cm5-tablet-26pin) |

这块底板的 dts 里**没有 GMAC / 以太网 PHY 节点**：参考底板没有走有线网络；M.2
插槽是 PCIe NVMe 插槽，不是网口插槽。

## 本分类下的页面

- [显示](/r5b-orangepi-cm5-tablet-display) —— HDMI、DP 与 MIPI DSI 屏。
- [音频](/r5b-orangepi-cm5-tablet-audio) —— ES8388 codec 与喇叭功放。
- [摄像头](/r5b-orangepi-cm5-tablet-camera) —— 三个摄像头座子。
- [USB / Type-C](/r5b-orangepi-cm5-tablet-usb) —— FUSB302 PD 与 OTG。
- [网络](/r5b-orangepi-cm5-tablet-network) —— 无线与 NVMe。
- [电源与存储](/r5b-orangepi-cm5-tablet-power) —— 充电、RTC、存储与其他。
- [26-pin 排针](/r5b-orangepi-cm5-tablet-26pin) —— GPIO 扩展排针引脚定义。
