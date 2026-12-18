---
title: "Display"
sidebar_label: "Display"
sidebar_position: 2
slug: "/r5b-orangepi-cm5-tablet-display"
---

# Display

The reference carrier drives three outputs from separate VPs: HDMI0 → VP0, DP0 →
VP1 (over Type-C DP alt mode), DSI1 → VP2.

| Output | Node | Path |
|---|---|---|
| HDMI | `&hdmi0` | VP0, `enable-gpios = <&gpio4 RK_PB5>`, CEC enabled |
| DisplayPort | `&dp0` | VP1, through `&usbdp_phy0` as Type-C DP alt mode |
| MIPI DSI | `&dsi1` | VP2, 800×1280 `simple-panel-dsi` |

## MIPI DSI panel

The DSI panel is a 800×1280 `simple-panel-dsi` with a full init sequence and a
`pwm-backlight`:

```dts
/* LCD fragment */
&dsi1 {
    status = "okay";
    dsi1_panel: panel@0 {
        compatible = "simple-panel-dsi";
        backlight = <&backlight>;
        power-supply = <&vcc3v3_lcd1_n>;
        reset-gpios = <&gpio3 RK_PA7 GPIO_ACTIVE_LOW>;
        dsi,format = <MIPI_DSI_FMT_RGB888>;
        dsi,lanes = <4>;
        /* display-timings: 800x1280 @ 68 MHz */
    };
};

backlight: backlight {
    compatible = "pwm-backlight";
    pwms = <&pwm14 0 25000 0>;
    default-brightness-level = <200>;
};
&pwm14 { pinctrl-0 = <&pwm14m0_pins>; status = "okay"; };

&i2c1 {
    gt9xx_0: gt9xx@14 {
        compatible = "goodix,gt9xx";
        reg = <0x14>;
        touch-gpio = <&gpio0 RK_PC4 IRQ_TYPE_LEVEL_LOW>;
        reset-gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        max-x = <800>;
        max-y = <1280>;
    };
};
```

| Item | Node / GPIO |
|---|---|
| Panel power | `vcc3v3_lcd1_n`, GPIO3_C3 active-high |
| Backlight | `&backlight` on `&pwm14`, 25 kHz period |
| Backlight enable | `lcd_bl_en` (gpio-leds), GPIO3_B1 active-high |
| Touch | `gt9xx@14` on I2C1, INT GPIO0_C4, reset GPIO0_C7 |
