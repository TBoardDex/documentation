---
title: "IMX219 Camera"
sidebar_label: "IMX219 Camera"
sidebar_position: 2
slug: "/imx219-camera"
---

# IMX219 Camera

The IMX219 camera is an 8-megapixel MIPI CSI-2 module built on the Sony
**IMX219** sensor. It is the standard camera accessory for TBoard boards: the
same **2-lane, 15-pin FFC** module (a `rpi-camera-v2` compatible part) works on
both the [R5A (RK3588S)](/r5a-camera) and the
[TBoard-R5B-MainBoard](/tboard-r5b-mainboard-camera).

<img class="img-center" alt="IMX219 camera module" src="/img/imx219-camera.jpg" />

## Specifications

<table class="camera-table">
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Model</td><td>IMX219 79°</td></tr>
    <tr><td>Resolution</td><td>8 MP</td></tr>
    <tr><td>Sensor</td><td>Sony IMX219</td></tr>
    <tr><td>Pixel size</td><td>1.12 µm (H) × 1.12 µm (V)</td></tr>
    <tr><td>Max resolution</td><td>3296 × 2512</td></tr>
    <tr><td>CMOS size</td><td>1/4"</td></tr>
    <tr><td>IR filter</td><td>Integrated</td></tr>
    <tr><td>Aperture</td><td>F2.0</td></tr>
    <tr><td>Focal length</td><td>2.85 mm</td></tr>
    <tr><td>Distortion</td><td>&lt; 1%</td></tr>
    <tr><td>Lens size</td><td>6.5 × 6.5 mm</td></tr>
  </tbody>
</table>

## Pinout (15-pin FFC)

<table class="camera-table">
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>3.3~5V</td><td>Module power input</td></tr>
    <tr><td>2</td><td>SDA</td><td>I2C data (sensor control)</td></tr>
    <tr><td>3</td><td>SCL</td><td>I2C clock (sensor control)</td></tr>
    <tr><td>4</td><td>LED</td><td>Indicator / LED control</td></tr>
    <tr><td>5</td><td>LDO-PW</td><td>LDO power (regulator enable)</td></tr>
    <tr><td>6</td><td>GND</td><td>Ground</td></tr>
    <tr><td>7</td><td>CP</td><td>MIPI clock positive</td></tr>
    <tr><td>8</td><td>CN</td><td>MIPI clock negative</td></tr>
    <tr><td>9</td><td>GND</td><td>Ground</td></tr>
    <tr><td>10</td><td>P2</td><td>MIPI data lane 2 positive</td></tr>
    <tr><td>11</td><td>N2</td><td>MIPI data lane 2 negative</td></tr>
    <tr><td>12</td><td>GND</td><td>Ground</td></tr>
    <tr><td>13</td><td>P1</td><td>MIPI data lane 1 positive</td></tr>
    <tr><td>14</td><td>N1</td><td>MIPI data lane 1 negative</td></tr>
    <tr><td>15</td><td>GND</td><td>Ground</td></tr>
  </tbody>
</table>

The MIPI signals form three differential pairs — one clock pair (`CP`/`CN`) and
two data-lane pairs (`P1`/`N1`, `P2`/`N2`) — which is exactly the 2-lane
configuration both boards enable for IMX219.

## Compatibility

### R5A (RK3588S)

The R5A exposes **one MIPI CSI connector** (2-lane) that is wired for
IMX219-based modules. The board DTS includes
`rk3588s-TBoard-R5A-camera.dtsi`, which enables the sensor as `imx219@0x10` on
the I2C8 control bus (mux M2), on `csi2_dphy1` data lanes 1/2 with a 24 MHz
`xvclk`. Insert the module's 15-pin FFC into the CSI connector and it is
detected as `rpi-camera-v2` at boot — see [Camera (R5A)](/r5a-camera).

### TBoard-R5B-MainBoard

The reference carrier provides **three camera connectors**. Two of them accept
this IMX219 module (the third is the OV13855 connector):

| Connector | Sensor node | Control bus | Data path |
|---|---|---|---|
| Camera 2 | `imx219_cam2@10` | I2C6 | `csi2_dcphy0` → `mipi0_csi2` → `rkcif_mipi_lvds` → `rkisp1_vir0` |
| Camera 3 | `imx219_cam3@10` | I2C7 | `csi2_dcphy1` → `mipi1_csi2` → `rkcif_mipi_lvds1` → `rkisp1_vir1` |

Both are enabled in the board DTS; plug the module into either connector and the
matching node probes at `0x10`. See
[Camera (TBoard-R5B-MainBoard)](/tboard-r5b-mainboard-camera).

## Verify and capture

Probe, capture and GStreamer commands are shared across boards — see
[Camera](/camera) for the v4l2 / `media-ctl` pipeline and the troubleshooting
table. In short:

```bash
dmesg | grep -i imx219          # probe: sensor name + I2C address
v4l2-ctl --list-devices         # capture and ISP nodes
media-ctl -p -d /dev/media0     # sensor -> dphy -> rkcif -> rkisp pipeline
```

## Related

- [Camera](/camera) — probe, capture, GStreamer preview, troubleshooting.
- [Camera (R5A)](/r5a-camera) and
  [Camera (TBoard-R5B-MainBoard)](/tboard-r5b-mainboard-camera) — connector and
  DTS details per board.
