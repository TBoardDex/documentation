---
title: "Display (R5A)"
sidebar_label: "Display"
sidebar_position: 9
slug: "/r5a-display"
---

# Display (R5A)

The checking commands and the DSI wiring rules on [Display](/display) apply
unchanged to the R5A. This page lists the outputs the board carries.

## Outputs on the R5A

| Output | Connector | Notes |
|---|---|---|
| HDMI | Micro HDMI | Up to 8Kp60; hot-pluggable, audio included |
| DP | Mini DP | Up to 4Kp60; Mini-DP → HDMI needs an **active** converter |
| MIPI DSI | FPC connector | Panel only — never hot-plug |

All three can be active at once; the SoC drives them from separate display
controllers. In the device tree HDMI0 is driven by VP0 (VP0 and VP1 are
spliced for 8K output) with `hdmim0_tx0_*` DDC / HPD / CEC pins and enable
GPIO4_B6; DP0 is driven by VP2 and routed through the Type-C `usbdp_phy0`
with two lanes (`dp-lane-mux = <0 1>`).

## MIPI DSI panel

The stock image ships a preconfigured panel: the **Raspberry Pi official 7"
800×480 touchscreen** (a TC358762 DSI→DPI bridge, not a plain DCS panel),
driven by `panel-raspberrypi-touchscreen.c`
(`CONFIG_DRM_PANEL_RASPBERRYPI_TOUCHSCREEN`). It sits on DSI0 (VP3) with its
power/backlight MCU and touch controller on I2C4 (mux M3):

| Item | Value |
|---|---|
| Panel bridge | TC358762, `raspberrypi,7inch-touchscreen-panel` at I2C4 `0x45` |
| Touch | FT5406-compatible at I2C4 `0x38`, software polling (no TP_INT / TP_RST) |
| Panel power | `vcc3v3_lcd_n` fixed regulator, GPIO3_C2 active-high (`LCD_PWREN_H`) |
| DSI host | `&dsi0` (VP3), `rockchip,lane-rate = <800>` Mbps |

The DSI connector (CON15) is **not hot-pluggable** — power the board off before
connecting the FFC.

## Device tree configuration (DTS)

The panel lives in `rk3588s-TBoard-R5A-display.dtsi` (included from the board
dts). The relevant nodes:

```dts
/* rk3588s-TBoard-R5A-display.dtsi */
vcc3v3_lcd_n: vcc3v3-lcd0-n {
    compatible = "regulator-fixed";
    regulator-name = "vcc3v3_lcd0_n";
    regulator-boot-on;
    regulator-always-on;
    enable-active-high;
    gpio = <&gpio3 RK_PC2 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc_3v3_s3>;
    pinctrl-names = "default";
    pinctrl-0 = <&lcd_pwr_en_gpio>;
};

&i2c4 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&i2c4m3_xfer>;

    rpi_panel: lcd@45 {
        compatible = "raspberrypi,7inch-touchscreen-panel";
        reg = <0x45>;
        port {
            panel_dsi_in: endpoint {
                remote-endpoint = <&dsi0_out_panel>;
            };
        };
    };

    touchscreen@38 {
        compatible = "edt,edt-ft5406";
        reg = <0x38>;
        touchscreen-size-x = <800>;
        touchscreen-size-y = <480>;
        touchscreen-inverted-x;
        touchscreen-inverted-y;
    };
};

&dsi0 {
    status = "okay";
    rockchip,lane-rate = <800>;   /* Mbps — ~11% headroom for the TC358762 */
    /* port@1 endpoint -> panel_dsi_in */
};

&dsi0_in_vp3 { status = "okay"; };
&route_dsi0 { status = "okay"; connect = <&vp3_out_dsi0>; };
```

HDMI0 is driven by VP0 and DP0 by VP2, so the DSI panel uses the free **VP3**.
The panel powers the bridge over I2C `0x45` and configures the TC358762 via DSI
generic writes — a plain DCS init sequence (`simple-panel-dsi`) will **not**
work with this panel. See [Display](/display) for status checks and the
multi-display layout.

## Related

- [Display](/display) — status checks, DSI rules, multi-display layout.
- [Overview](/tboard-r5a) — connector types and maximum resolutions.
- [40-PIN Pinout](/r5a-pinout) — power pins for the DSI panel.
- [Audio](/audio) — HDMI/DP audio routing.
