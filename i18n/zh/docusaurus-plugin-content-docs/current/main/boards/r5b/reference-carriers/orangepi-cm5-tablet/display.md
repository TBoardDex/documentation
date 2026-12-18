---
title: "显示"
sidebar_label: "显示"
sidebar_position: 2
slug: "/r5b-orangepi-cm5-tablet-display"
---

# 显示

参考底板用三个独立的 VP 驱动三路输出：HDMI0 → VP0、DP0 → VP1（走 Type-C DP alt
mode）、DSI1 → VP2。

| 输出 | 节点 | 通路 |
|---|---|---|
| HDMI | `&hdmi0` | VP0，`enable-gpios = <&gpio4 RK_PB5>`，启用 CEC |
| DisplayPort | `&dp0` | VP1，经 `&usbdp_phy0` 走 Type-C DP alt mode |
| MIPI DSI | `&dsi1` | VP2，800×1280 `simple-panel-dsi` |

## MIPI DSI 屏

DSI 屏是 800×1280 的 `simple-panel-dsi`，带完整初始化时序和 `pwm-backlight`：

```dts
/* LCD 片段 */
&dsi1 {
    status = "okay";
    dsi1_panel: panel@0 {
        compatible = "simple-panel-dsi";
        backlight = <&backlight>;
        power-supply = <&vcc3v3_lcd1_n>;
        reset-gpios = <&gpio3 RK_PA7 GPIO_ACTIVE_LOW>;
        dsi,format = <MIPI_DSI_FMT_RGB888>;
        dsi,lanes = <4>;
        /* display-timings：800x1280 @ 68 MHz */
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

| 项目 | 节点 / GPIO |
|---|---|
| 屏供电 | `vcc3v3_lcd1_n`，GPIO3_C3 高有效 |
| 背光 | `&backlight` 走 `&pwm14`，周期 25 kHz |
| 背光使能 | `lcd_bl_en`（gpio-leds），GPIO3_B1 高有效 |
| 触摸 | I2C1 上的 `gt9xx@14`，INT GPIO0_C4，复位 GPIO0_C7 |
