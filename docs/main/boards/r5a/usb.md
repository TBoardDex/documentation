---
title: "USB (R5A)"
sidebar_label: "USB"
sidebar_position: 8
slug: "/r5a-usb"
---

# USB (R5A)

The general rules on [USB](/usb) apply unchanged to the R5A. This page lists
the ports and which one doubles as the flashing port.

## Ports on the R5A

| Port | Type | Role |
|---|---|---|
| USB 3.0 × 2 | Type-A, host | SSDs, cameras, hubs |
| USB 2.0 × 2 | Type-A, host | Keyboard, mouse, serial adapters |
| USB-C | Power input | **PWR IN**, 5 V – 23 V |

One USB 3.0 Type-A port is wired to the SoC OTG controller (`usbdrd_dwc3_0`)
and is the **flashing port**: connect it to the PC with an A-to-A cable while
the board is in Maskrom or Loader mode.

In the running system that controller is set to **host** (`dr_mode = "host"` in
`rk3588s-TBoard-R5A-usb.dtsi`; the `peripheral` line is commented out), so the
port behaves like an ordinary Type-A host port and no device/gadget node
appears. To use it as a USB device (gadget, RNDIS network, ADB), change the
node and reflash:

```dts
&usbdrd_dwc3_0 {
    dr_mode = "peripheral";     /* stock value is "host" */
    status = "okay";
};
```

Flashing itself does not depend on this setting: Maskrom is handled by the SoC
ROM and Loader by U-Boot, both before Linux starts.

## Device tree configuration (DTS)

The ports, PHYs and VBUS switches live in `rk3588s-TBoard-R5A-usb.dtsi`
(included from the board dts):

```dts
/* rk3588s-TBoard-R5A-usb.dtsi */
vcc5v0_host: vcc5v0-host {              /* USB2 host VBUS, GPIO3_C0 */
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_host";
    enable-active-high;
    gpio = <&gpio3 RK_PC0 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
};

vcc5v0_otg: vcc5v0-otg {                /* USB3/OTG VBUS, GPIO3_C1 */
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

`usbdp_phy0` is shared between the USB3 host and DP0 (the `dp-lane-mux` lanes
carry the DisplayPort signal). Do not disable it — it backs both the USB 3.0
ports and Mini DP.

## Power

A **5 V / 3 A** Type-C supply covers the board plus one bus-powered 2.5" drive.
The board does not negotiate USB PD — use a fixed-voltage supply. Bus-powered
spinning disks and multiple high-draw devices need a powered hub; see
[USB](/usb) for the power-budget and throughput rules.

## Related

- [USB](/usb) — power budget, UAS throughput, flashing procedure.
- [Tools & Drivers](/tools) — drivers and flashing tools.
- [Overview](/tboard-r5a) — port layout and interface summary.
