---
title: "Network"
sidebar_label: "Network"
sidebar_position: 6
slug: "/r5b-orangepi-cm5-tablet-network"
---

# Network

There is no wired Ethernet on this baseboard — its dts has **no GMAC / Ethernet
PHY node**. Networking is wireless: an **AP6256** Wi-Fi module on 4-bit SDIO
plus Bluetooth 5.x on UART9. The M.2 slot is a PCIe 2x1 **NVMe** slot
(`&pcie2x1l2`), not a network slot.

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

| Item | Node | Notes |
|---|---|---|
| Wi-Fi | `wireless_wlan` / `&sdio` | AP6256 on 4-bit SDIO |
| Bluetooth | `wireless_bluetooth` / `&uart9` | UART9, reset GPIO0_D3 |
| M.2 NVMe | `&pcie2x1l2` | M-key, reset GPIO3_D1 |
