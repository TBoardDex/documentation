---
title: "摄像头"
sidebar_label: "摄像头"
sidebar_position: 4
slug: "/r5b-orangepi-cm5-tablet-camera"
---

# 摄像头

参考底板有**三个摄像头座子**，全部已调通：其中两个用 IMX219（`rpi-camera-v2`），分别接
在两条 DCPHY 上；摄像头 1 使用 OV13855，接在 `csi2_dphy0` 上。

| 座子 | Sensor | 控制总线 | 数据通路 | 状态 |
|---|---|---|---|---|
| 摄像头 1 | `ov13855_1@36`（OV13855，模组 `CMK-OT2016-FV1`） | I2C1 | `csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1` | 已调通 |
| 摄像头 2 | `imx219_cam2@10` | I2C6 | `csi2_dcphy0` → `mipi0_csi2` → `rkcif_mipi_lvds` → `rkisp1_vir0` | 已调通 |
| 摄像头 3 | `imx219_cam3@10` | I2C7 | `csi2_dcphy1` → `mipi1_csi2` → `rkcif_mipi_lvds1` → `rkisp1_vir1` | 已调通 |

### 摄像头 1（OV13855）

摄像头 1 使用 `&i2c1` 上的 `ov13855_1@36`，两 lane MIPI CSI-2 数据流经
`csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1`。
sensor 时钟来自 `CLK_MIPI_CAMARAOUT_M1`（`xvclk`），引脚组为
`mipim1_camera1_clk`，复位 GPIO3_C1（高有效），掉电 GPIO3_B0（高有效），
上报朝向 `back`、模组名 `CMK-OT2016-FV1`，并通过同一 I2C 总线上的 DW9714
VCM `dw9714_p1` 对焦。备选的 `ov13850_1@10` 及其 VM149C 镜头在该片段中保持
`disabled`。

```dts
/* 摄像头 1 片段（rk3588s-orangepi-cm5-tablet-camera1.dtsi） */
&csi2_dphy0_hw { status = "okay"; };
&csi2_dphy0 {
    status = "okay";
    /* port@0 endpoint@1：mipi_in_ucam1 ← ov13855_out2，data-lanes = <1 2> */
    /* port@1 endpoint@0：csidphy0_out → mipi2_csi2_input */
};
&i2c1 {
    status = "okay";
    pinctrl-0 = <&i2c1m2_xfer>;
    dw9714_p1: dw9714-p1@c {              /* VCM，status = "okay" */
        compatible = "dongwoon,dw9714";
        reg = <0x0c>;
        rockchip,camera-module-index = <0>;
        rockchip,camera-module-facing = "back";
    };
    ov13855_1: ov13855-1@36 {             /* status = "okay" */
        compatible = "ovti,ov13855";
        reg = <0x36>;
        clocks = <&cru CLK_MIPI_CAMARAOUT_M1>;
        clock-names = "xvclk";
        pinctrl-0 = <&mipim1_camera1_clk>;
        reset-gpios = <&gpio3 RK_PC1 GPIO_ACTIVE_HIGH>;
        pwdn-gpios = <&gpio3 RK_PB0 GPIO_ACTIVE_HIGH>;
        rockchip,camera-module-index = <0>;
        rockchip,camera-module-facing = "back";
        rockchip,camera-module-name = "CMK-OT2016-FV1";
        rockchip,camera-module-lens-name = "default";
        lens-focus = <&dw9714_p1>;
        /* ov13855_out2 → mipi_in_ucam1，data-lanes = <1 2> */
    };
};
&mipi2_csi2 {
    status = "okay";
    /* mipi2_csi2_input ← csidphy0_out；mipi2_csi2_output → cif_mipi_in2 */
};
&rkcif_mipi_lvds2 { status = "okay"; };
&rkcif_mipi_lvds2_sditf { status = "okay"; }; /* mipi2_lvds_sditf → isp0_vir1 */
&rkisp0_vir1 { status = "okay"; };
```

```dts
/* 摄像头 2 片段 */
&i2c6 {
    imx219_cam2: imx219-cam2@10 {
        compatible = "sony,imx219";
        reg = <0x10>;
        pwdn-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_LOW>;
    };
};
/* 摄像头 3 片段 */
&i2c7 {
    imx219_cam3: imx219-cam3@10 {
        compatible = "sony,imx219";
        reg = <0x10>;
        pwdn-gpios = <&gpio1 RK_PC2 GPIO_ACTIVE_LOW>;
    };
};
```
