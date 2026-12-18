---
title: "网络"
sidebar_label: "网络与无线"
sidebar_position: 6
slug: "/r5b-orangepi-cm5-tablet-network"
---

# 网络

这块底板没有有线以太网——其 dts 里**没有 GMAC / 以太网 PHY 节点**。网络走无线：
4-bit SDIO 上的 **AP6256** Wi-Fi 模块，外加 UART9 上的蓝牙 5.x。M.2 插槽是 PCIe
2x1 **NVMe** 插槽（`&pcie2x1l2`），不是网口。

```dts
wireless_wlan: wireless-wlan {
    compatible = "wlan-platdata";
    wifi_chip_type = "ap6256";
};
&pcie2x1l2 {
    reset-gpios = <&gpio3 RK_PD1 GPIO_ACTIVE_HIGH>;
    vpcie3v3-supply = <&vcc_3v3_s3>;
    status = "okay";
};
```

| 项目 | 节点 | 说明 |
|---|---|---|
| Wi-Fi | `wireless_wlan` / `&sdio` | AP6256，4-bit SDIO |
| 蓝牙 | `wireless_bluetooth` / `&uart9` | UART9，复位 GPIO0_D3 |
| M.2 NVMe | `&pcie2x1l2` | M-key，复位 GPIO3_D1 |
