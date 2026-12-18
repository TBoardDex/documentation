---
title: "USB / Type-C"
sidebar_label: "USB / Type-C"
sidebar_position: 5
slug: "/r5b-orangepi-cm5-tablet-usb"
---

# USB / Type-C

The Type-C port is a full-featured port: a **FUSB302** PD controller (I2C6
`0x22`) drives a `usb-c-connector` with dual data/power role and a DisplayPort
alt mode (SVID `0xff01`). The OTG controller is `otg` with a role switch, and
`usbdp_phy0` provides the orientation/mode switch for USB3 + DP:

```dts
&usbdrd_dwc3_0 {
    dr_mode = "otg";
    usb-role-switch;      /* role switch -> fusb302 usbc0_role_sw */
};
&usbdp_phy0 {
    orientation-switch;
    mode-switch;
};
&usbhost3_0 { dr_mode = "host"; status = "okay"; };
```

| Port | Node | Notes |
|---|---|---|
| USB-C | `fusb302@22` on I2C6 | PD controller, dual data/power role, DP alt mode |
| USB OTG | `&usbdrd_dwc3_0` | `dr_mode = "otg"`, `usb-role-switch` |
| USB 2.0 host | `&u2phy2` / `&u2phy3` + EHCI/OHCI | One host port |
| USB 3.0 host | `&usbhost3_0` / `&usbhost_dwc3_0` | `dr_mode = "host"` |

The board exposes **one USB 3.0 host port** and **one USB 2.0 host port**. The
USB 2.0 host port comes from `u2phy2` / `u2phy3` plus their EHCI/OHCI
controllers.
