---
title: "USB / Type-C"
sidebar_label: "USB / Type-C"
sidebar_position: 5
slug: "/r5b-orangepi-cm5-tablet-usb"
---

# USB / Type-C

Type-C 口是全功能口：**FUSB302** PD 控制器（I2C6 `0x22`）驱动一个
`usb-c-connector`，数据 / 供电双角色，并带 DisplayPort alt mode（SVID `0xff01`）。
OTG 控制器为 `otg` 并做角色切换，`usbdp_phy0` 提供 USB3 + DP 的正反插 / 模式切换：

```dts
&usbdrd_dwc3_0 {
    dr_mode = "otg";
    usb-role-switch;      /* 角色切换 -> fusb302 usbc0_role_sw */
};
&usbdp_phy0 {
    orientation-switch;
    mode-switch;
};
&usbhost3_0 { dr_mode = "host"; status = "okay"; };
```

| 接口 | 节点 | 说明 |
|---|---|---|
| USB-C | I2C6 上的 `fusb302@22` | PD 控制器，数据 / 供电双角色，DP alt mode |
| USB OTG | `&usbdrd_dwc3_0` | `dr_mode = "otg"`，`usb-role-switch` |
| USB 2.0 host | `&u2phy2` / `&u2phy3` + EHCI/OHCI | 一个 host 口 |
| USB 3.0 host | `&usbhost3_0` / `&usbhost_dwc3_0` | `dr_mode = "host"` |

板上引出**一个 USB 3.0 host 口**和**一个 USB 2.0 host 口**。USB 2.0 host 口来自
`u2phy2` / `u2phy3` 加上它们的 EHCI/OHCI 控制器。
