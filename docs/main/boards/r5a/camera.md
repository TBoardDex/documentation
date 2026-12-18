---
title: "Camera (R5A)"
sidebar_label: "Camera"
sidebar_position: 10
slug: "/r5a-camera"
---

# Camera (R5A)

The pipeline explanation and the capture commands on [Camera](/camera) apply
unchanged to the R5A. This page lists the connector and the supported module.

## CSI on the R5A

One MIPI CSI connector, compatible with **IMX219-based** camera modules. The
board dts includes `rk3588s-TBoard-R5A-camera.dtsi`, which enables a single
**IMX219** (`rpi-camera-v2`) on the control bus I2C8 (mux M2, address `0x10`)
and routes it into ISP0:

```text
imx219@0x10 (I2C8_M2) -> csi2_dphy1 -> mipi2_csi2
    -> rkcif_mipi_lvds2 -> rkcif_mipi_lvds2_sditf -> rkisp0_vir1
```

## Device tree configuration (DTS)

The sensor, DPHY and ISP chain live in `rk3588s-TBoard-R5A-camera.dtsi`
(included from the board dts). The key nodes:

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

&csi2_dphy1 { status = "okay"; };         /* 2-lane, endpoint@1 -> imx219_out */
&mipi2_csi2 { status = "okay"; };
&rkcif_mipi_lvds2 { status = "okay"; };
&rkcif_mipi_lvds2_sditf { status = "okay"; };
&rkisp0_vir1 { status = "okay"; };
```

Only MIPI **data lanes 1/2** of `csi2_dphy1` are wired (2-lane module); the
24 MHz fixed `xvclk` is the sensor master clock. The board dts additionally
enables the ISP and CIF blocks (`&rkisp0`, `&rkisp1`, `&rkcif` and their MMUs).

## Verifying

```bash
dmesg | grep -i imx219         # probe: sensor name + I2C address
v4l2-ctl --list-devices        # capture and ISP nodes
media-ctl -p -d /dev/media0    # sensor -> dphy -> rkcif -> rkisp pipeline
```

A healthy probe reports the sensor and its I2C address, for example
`imx219 8-0010: Detected IMX219 sensor`. Use the ISP node (not the raw `rkcif`
node) for captured frames — see [Camera](/camera) for the v4l2 and GStreamer
commands and the troubleshooting table.

## Related

- [Camera](/camera) — probe, capture, GStreamer preview, troubleshooting.
- [Overview](/tboard-r5a) — supported camera modules.
- [Display](/display) — previewing the stream.
