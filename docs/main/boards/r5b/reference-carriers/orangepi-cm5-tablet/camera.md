---
title: "Camera"
sidebar_label: "Camera"
sidebar_position: 4
slug: "/r5b-orangepi-cm5-tablet-camera"
---

# Camera

The reference carrier has **three camera connectors** (seats), all brought up:
two with IMX219 (`rpi-camera-v2`) sensors, one on each DCPHY, and camera 1 with
an OV13855 sensor on `csi2_dphy0`.

| Connector | Sensor | Control bus | Data path | Status |
|---|---|---|---|---|
| Camera 1 | `ov13855_1@36` (OV13855, module `CMK-OT2016-FV1`) | I2C1 | `csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1` | Working |
| Camera 2 | `imx219_cam2@10` | I2C6 | `csi2_dcphy0` → `mipi0_csi2` → `rkcif_mipi_lvds` → `rkisp1_vir0` | Working |
| Camera 3 | `imx219_cam3@10` | I2C7 | `csi2_dcphy1` → `mipi1_csi2` → `rkcif_mipi_lvds1` → `rkisp1_vir1` | Working |

### Camera 1 (OV13855)

Camera 1 uses `ov13855_1@36` on `&i2c1`, with a two-lane MIPI CSI-2 stream
routed through `csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1`.
The sensor runs from `CLK_MIPI_CAMARAOUT_M1` (`xvclk`), uses the
`mipim1_camera1_clk` pin group, reset GPIO3_C1 (active high) and power-down
GPIO3_B0 (active high), reports `back` facing with module name
`CMK-OT2016-FV1`, and focuses through the DW9714 VCM `dw9714_p1` on the same
I2C bus. The alternative `ov13850_1@10` and its VM149C lens stay `disabled` in
the fragment.

```dts
/* Camera 1 fragment (rk3588s-orangepi-cm5-tablet-camera1.dtsi) */
&csi2_dphy0_hw { status = "okay"; };
&csi2_dphy0 {
    status = "okay";
    /* port@0 endpoint@1: mipi_in_ucam1 ← ov13855_out2, data-lanes = <1 2> */
    /* port@1 endpoint@0: csidphy0_out → mipi2_csi2_input */
};
&i2c1 {
    status = "okay";
    pinctrl-0 = <&i2c1m2_xfer>;
    dw9714_p1: dw9714-p1@c {              /* VCM, status = "okay" */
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
        /* ov13855_out2 → mipi_in_ucam1, data-lanes = <1 2> */
    };
};
&mipi2_csi2 {
    status = "okay";
    /* mipi2_csi2_input ← csidphy0_out; mipi2_csi2_output → cif_mipi_in2 */
};
&rkcif_mipi_lvds2 { status = "okay"; };
&rkcif_mipi_lvds2_sditf { status = "okay"; }; /* mipi2_lvds_sditf → isp0_vir1 */
&rkisp0_vir1 { status = "okay"; };
```

```dts
/* Camera 2 fragment */
&i2c6 {
    imx219_cam2: imx219-cam2@10 {
        compatible = "sony,imx219";
        reg = <0x10>;
        pwdn-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_LOW>;
    };
};
/* Camera 3 fragment */
&i2c7 {
    imx219_cam3: imx219-cam3@10 {
        compatible = "sony,imx219";
        reg = <0x10>;
        pwdn-gpios = <&gpio1 RK_PC2 GPIO_ACTIVE_LOW>;
    };
};
```
