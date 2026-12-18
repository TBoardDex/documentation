---
title: "显示（R5A）"
sidebar_label: "显示"
sidebar_position: 9
slug: "/r5a-display"
---

# 显示（R5A）

[显示输出](/display) 页中的检查命令与 DSI 接线规则对 R5A 完全适用，本页给出
板卡携带的输出接口。

## R5A 的显示输出

| 输出 | 连接器 | 说明 |
|---|---|---|
| HDMI | Micro HDMI | 最高 8Kp60；支持热插拔，带音频 |
| DP | Mini DP | 最高 4Kp60；转 HDMI 需要**主动式**转换线 |
| MIPI DSI | FPC 连接器 | 仅接屏幕，不可带电插拔 |

三路可同时输出，由 SoC 内不同的显示控制器驱动。设备树中 HDMI0 由 VP0 驱动
（VP0 与 VP1 拼接可支持 8K 输出），DDC / HPD / CEC 引脚为 `hdmim0_tx0_*`，
使能脚为 GPIO4_B6；DP0 由 VP2 驱动，经 Type-C 侧的 `usbdp_phy0` 引出 2 条
lane（`dp-lane-mux = <0 1>`）。

## MIPI DSI 屏幕

默认镜像已配置一块面板：**树莓派官方 7 英寸 800×480 触摸屏**（TC358762 DSI→DPI
桥接芯片，不是普通 DCS 面板），由 `panel-raspberrypi-touchscreen.c`
（`CONFIG_DRM_PANEL_RASPBERRYPI_TOUCHSCREEN`）驱动。它挂在 DSI0（VP3），供电 /
背光 MCU 与触摸控制器挂在 I2C4（复用 M3）：

| 项目 | 取值 |
|---|---|
| 面板桥接 | TC358762，`raspberrypi,7inch-touchscreen-panel`，I2C4 `0x45` |
| 触摸 | FT5406 兼容，I2C4 `0x38`，软件轮询（无 TP_INT / TP_RST） |
| 屏幕供电 | `vcc3v3_lcd_n` 固定稳压器，GPIO3_C2 高有效（`LCD_PWREN_H`） |
| DSI host | `&dsi0`（VP3），`rockchip,lane-rate = <800>` Mbps |

DSI 连接器（CON15）**不支持热插拔**——连接 FFC 前必须先断电。

## 设备树配置（DTS）

面板位于 `rk3588s-TBoard-R5A-display.dtsi`（由板级 dts 引入）。关键节点如下：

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
    rockchip,lane-rate = <800>;   /* Mbps —— 为 TC358762 预留约 11% 余量 */
    /* port@1 endpoint -> panel_dsi_in */
};

&dsi0_in_vp3 { status = "okay"; };
&route_dsi0 { status = "okay"; connect = <&vp3_out_dsi0>; };
```

HDMI0 由 VP0、DP0 由 VP2 驱动，因此 DSI 面板使用空闲的 **VP3**。面板通过
I2C `0x45` 给桥接芯片供电，并用 DSI 通用写命令配置 TC358762——普通的 DCS 初始化
时序（`simple-panel-dsi`）对这块面板**不适用**。状态检查与多屏布局命令见
[显示输出](/display)。

## 相关页面

- [显示输出](/display) — 状态检查、DSI 规则、多屏布局。
- [概览](/tboard-r5a) — 连接器类型与最高分辨率。
- [R5A 40-PIN 引脚定义](/r5a-pinout) — DSI 屏幕的供电引脚。
- [音频](/audio) — HDMI / DP 音频通路。
