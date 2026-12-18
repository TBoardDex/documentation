---
title: "摄像头（R5A）"
sidebar_label: "摄像头"
sidebar_position: 10
slug: "/r5a-camera"
---

# 摄像头（R5A）

[摄像头](/camera) 页中的通路说明与采集命令对 R5A 完全适用，本页给出连接器
与支持的模组。

## R5A 的 CSI

一路 MIPI CSI 连接器，兼容 **IMX219** 模组。板级 dts 通过 include
`rk3588s-TBoard-R5A-camera.dtsi` 默认启用了一路 **IMX219**（`rpi-camera-v2`），
挂在 I2C8 控制总线上（复用 M2，地址 `0x10`），并接入 ISP0：

```text
imx219@0x10（I2C8_M2） -> csi2_dphy1 -> mipi2_csi2
    -> rkcif_mipi_lvds2 -> rkcif_mipi_lvds2_sditf -> rkisp0_vir1
```

## 设备树配置（DTS）

sensor、DPHY 与 ISP 链路位于 `rk3588s-TBoard-R5A-camera.dtsi`（由板级 dts 引入）。
关键节点如下：

```dts
/* rk3588s-TBoard-R5A-camera.dtsi */
ext_cam_imx219_clk: external-camera-imx219-clock {
    compatible = "fixed-clock";
    clock-frequency = <24000000>;
    clock-output-names = "ext_cam_imx219_clk";
    #clock-cells = <0>;
};

&i2c8 {
    status = "okay";
    pinctrl-names = "default";
    pinctrl-0 = <&i2c8m2_xfer>;

    imx219: imx219@10 {
        compatible = "sony,imx219";
        reg = <0x10>;
        clocks = <&ext_cam_imx219_clk>;
        clock-names = "xvclk";
        pwdn-gpios = <&gpio1 RK_PA6 GPIO_ACTIVE_LOW>;
        rockchip,camera-module-index = <0>;
        rockchip,camera-module-facing = "back";
        rockchip,camera-module-name = "rpi-camera-v2";
        port {
            imx219_out: endpoint {
                remote-endpoint = <&mipi_in_imx219>;
                data-lanes = <1 2>;
                link-frequencies = /bits/ 64 <456000000>;
            };
        };
    };
};

&csi2_dphy1 { status = "okay"; };         /* 2 条 lane，endpoint@1 -> imx219_out */
&mipi2_csi2 { status = "okay"; };
&rkcif_mipi_lvds2 { status = "okay"; };
&rkcif_mipi_lvds2_sditf { status = "okay"; };
&rkisp0_vir1 { status = "okay"; };
```

只用了 `csi2_dphy1` 的 MIPI **数据 lane 1/2**（2-lane 模组）；24 MHz 的固定
`xvclk` 是 sensor 主时钟。板级 dts 还启用了 ISP 与 CIF 模块（`&rkisp0`、
`&rkisp1`、`&rkcif` 及其 MMU）。

## 确认与验证

```bash
dmesg | grep -i imx219         # 探测：sensor 名称 + I2C 地址
v4l2-ctl --list-devices        # 采集节点与 ISP 节点
media-ctl -p -d /dev/media0    # sensor -> dphy -> rkcif -> rkisp 通路
```

正常的探测会报告 sensor 与其 I2C 地址，例如
`imx219 8-0010: Detected IMX219 sensor`。采集请使用 ISP 节点而不是裸 `rkcif`
节点——v4l2 与 GStreamer 命令及排障表见[摄像头](/camera)。

## 相关页面

- [摄像头](/camera) — 探测、采集、GStreamer 预览、排障。
- [概览](/tboard-r5a) — 支持的摄像头模组。
- [显示输出](/display) — 预览视频流。
