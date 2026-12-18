---
title: "USB（R5A）"
sidebar_label: "USB"
sidebar_position: 8
slug: "/r5a-usb"
---

# USB（R5A）

[USB](/usb) 页中的通用规则对 R5A 完全适用，本页给出接口列表以及兼作烧录口
的端口。

## R5A 上的 USB 接口

| 接口 | 类型 | 作用 |
|---|---|---|
| USB 3.0 × 2 | Type-A，主机 | 固态硬盘、摄像头、HUB |
| USB 2.0 × 2 | Type-A，主机 | 键鼠、USB 转串口 |
| USB-C | 供电输入 | **PWR IN**，5 V – 23 V |

其中一个 USB 3.0 Type-A 口接在 SoC 的 OTG 控制器（`usbdrd_dwc3_0`）上，是
**烧录口**：板卡处于 Maskrom 或 Loader 模式时，用 A-to-A 线把它接到 PC 即可烧录。

运行中的系统里该控制器被配置为 **host**（`rk3588s-TBoard-R5A-usb.dtsi` 中
`dr_mode = "host"`，`peripheral` 那行被注释掉），因此这个口就是普通 Type-A
主机口，不会出现设备（gadget）节点。要把它当 USB 设备用（gadget、RNDIS 网卡、
ADB），需改节点后重新烧写：

```dts
&usbdrd_dwc3_0 {
    dr_mode = "peripheral";     /* 默认值是 "host" */
    status = "okay";
};
```

烧录本身不依赖这个设置——Maskrom 由 SoC ROM 处理，Loader 由 U-Boot 处理，都发生
在 Linux 启动之前。

## 设备树配置（DTS）

各端口、PHY 与 VBUS 开关位于 `rk3588s-TBoard-R5A-usb.dtsi`（由板级 dts 引入）：

```dts
/* rk3588s-TBoard-R5A-usb.dtsi */
vcc5v0_host: vcc5v0-host {              /* USB2 host VBUS，GPIO3_C0 */
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_host";
    enable-active-high;
    gpio = <&gpio3 RK_PC0 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
};

vcc5v0_otg: vcc5v0-otg {                /* USB3/OTG VBUS，GPIO3_C1 */
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_otg";
    enable-active-high;
    gpio = <&gpio3 RK_PC1 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
};

&u2phy0 { status = "okay"; };
&u2phy2 { status = "okay"; };
&u2phy3 { status = "okay"; };
&u2phy0_otg { vbus-supply = <&vcc5v0_otg>; status = "okay"; };
&u2phy2_host { phy-supply = <&vcc5v0_host>; status = "okay"; };
&u2phy3_host { status = "okay"; };

&usb_host0_ehci { status = "okay"; };
&usb_host0_ohci { status = "okay"; };
&usb_host1_ehci { status = "okay"; };
&usb_host1_ohci { status = "okay"; };

&usbdp_phy0 { rockchip,dp-lane-mux = <0 1>; status = "okay"; }; /* USB3 + DP0 */
&usbdrd3_0 { status = "okay"; };
&usbdrd_dwc3_0 { dr_mode = "host"; status = "okay"; };
&usbhost3_0 { status = "okay"; };
&usbhost_dwc3_0 { dr_mode = "host"; status = "okay"; };
```

`usbdp_phy0` 被 USB3 主机与 DP0 共用（`dp-lane-mux` 的 lane 承载 DisplayPort
信号）。不要禁用它——它同时支撑两个 USB 3.0 口与 Mini DP。

## 供电

**5 V / 3 A** 的 Type-C 电源可以覆盖板卡加一块总线供电的 2.5 英寸硬盘。板卡
不做 PD 协商，请使用固定电压输出的电源。机械硬盘与多个大电流设备需要带电源的
HUB；供电预算与传输速率规则见 [USB](/usb)。

## 相关页面

- [USB](/usb) — 供电预算、UAS 速率、烧录流程。
- [工具与驱动](/tools) — 驱动与烧录工具。
- [概览](/tboard-r5a) — 接口布局与接口汇总。
