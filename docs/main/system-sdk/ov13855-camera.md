---
title: "OV13855 Camera"
sidebar_label: "OV13855 Camera"
sidebar_position: 3
slug: "/ov13855-camera"
---

# OV13855 Camera

The OV13855 camera is a 13-megapixel MIPI CSI-2 module built on the OmniVision
**OV13855** sensor, with an **80° fixed-focus** lens. It plugs into the
**Camera 1** connector of the
[TBoard-R5B-MainBoard](/tboard-r5b-mainboard-camera) via a **30-pin FFC**.

<img class="img-center" alt="OV13855 camera module" src="/img/ov13855-camera.jpg" />

## Specifications

<table class="camera-table">
  <thead>
    <tr><th>Parameter</th><th>Value</th></tr>
  </thead>
  <tbody>
    <tr><td>Model</td><td>OV13855</td></tr>
    <tr><td>Resolution</td><td>13 MP</td></tr>
    <tr><td>Field of view</td><td>80°</td></tr>
    <tr><td>Focus</td><td>Fixed focus</td></tr>
    <tr><td>Interface</td><td>MIPI CSI-2 (4-lane)</td></tr>
    <tr><td>Connector</td><td>30-pin FFC</td></tr>
  </tbody>
</table>

## Pinout (30-pin FFC)

<table class="camera-table">
  <thead>
    <tr><th>Pin</th><th>Signal</th><th>Description</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>Ground</td></tr>
    <tr><td>2</td><td>NC</td><td>Not connected</td></tr>
    <tr><td>3</td><td>GND</td><td>Ground</td></tr>
    <tr><td>4</td><td>SCL</td><td>I2C clock (sensor control)</td></tr>
    <tr><td>5</td><td>SDA</td><td>I2C data (sensor control)</td></tr>
    <tr><td>6</td><td>NC</td><td>Not connected</td></tr>
    <tr><td>7</td><td>NC</td><td>Not connected</td></tr>
    <tr><td>8</td><td>RST</td><td>Sensor reset</td></tr>
    <tr><td>9</td><td>NC</td><td>Not connected</td></tr>
    <tr><td>10</td><td>GND</td><td>Ground</td></tr>
    <tr><td>11</td><td>MCLK</td><td>Master clock (sensor clock input)</td></tr>
    <tr><td>12</td><td>GND</td><td>Ground</td></tr>
    <tr><td>13</td><td>3V3</td><td>Power (3.3 V)</td></tr>
    <tr><td>14</td><td>3V3</td><td>Power (3.3 V)</td></tr>
    <tr><td>15</td><td>GND</td><td>Ground</td></tr>
    <tr><td>16</td><td>MDP0</td><td>MIPI data lane 0 positive</td></tr>
    <tr><td>17</td><td>MDN0</td><td>MIPI data lane 0 negative</td></tr>
    <tr><td>18</td><td>GND</td><td>Ground</td></tr>
    <tr><td>19</td><td>MDN1</td><td>MIPI data lane 1 negative</td></tr>
    <tr><td>20</td><td>MDP1</td><td>MIPI data lane 1 positive</td></tr>
    <tr><td>21</td><td>GND</td><td>Ground</td></tr>
    <tr><td>22</td><td>MCN</td><td>MIPI clock negative</td></tr>
    <tr><td>23</td><td>MCP</td><td>MIPI clock positive</td></tr>
    <tr><td>24</td><td>GND</td><td>Ground</td></tr>
    <tr><td>25</td><td>MDN2</td><td>MIPI data lane 2 negative</td></tr>
    <tr><td>26</td><td>MDP2</td><td>MIPI data lane 2 positive</td></tr>
    <tr><td>27</td><td>GND</td><td>Ground</td></tr>
    <tr><td>28</td><td>MDN3</td><td>MIPI data lane 3 negative</td></tr>
    <tr><td>29</td><td>MDP3</td><td>MIPI data lane 3 positive</td></tr>
    <tr><td>30</td><td>GND</td><td>Ground</td></tr>
  </tbody>
</table>

The connector is a **30-pin, dual-row (2 × 15) FFC**. The MIPI signals carry
**four data-lane pairs** (`MDP0`/`MDN0` … `MDP3`/`MDN3`) plus one clock pair
(`MCP`/`MCN`). Pins are numbered in a serpentine order from 1 to 30, as follows:

<img class="img-center" alt="OV13855 30-pin connector pin order" src="/img/ov13855-pinout.png" />

## Compatibility

### TBoard-R5B-MainBoard

The reference carrier's **Camera 1** connector is wired for this OV13855 module.
The board DTS enables `ov13855_1@36` on I2C1 (module `CMK-OT2016-FV1`), routed
through `csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1`. Insert
the module's 30-pin FFC into Camera 1 and the sensor probes at `0x36` — see
[Camera (TBoard-R5B-MainBoard)](/tboard-r5b-mainboard-camera).

### R5A (RK3588S)

Not supported on the R5A: its single CSI connector is wired for IMX219 (2-lane)
modules only. See [Camera (R5A)](/r5a-camera).

## Verify and capture

Probe, capture and GStreamer commands are shared across boards — see
[Camera](/camera) for the v4l2 / `media-ctl` pipeline and the troubleshooting
table. In short:

```bash
dmesg | grep -i ov13855         # probe: sensor name + I2C address
v4l2-ctl --list-devices         # capture and ISP nodes
media-ctl -p -d /dev/media0     # sensor -> dphy -> rkcif -> rkisp pipeline
```

## Related

- [Camera](/camera) — probe, capture, GStreamer preview, troubleshooting.
- [Camera (TBoard-R5B-MainBoard)](/tboard-r5b-mainboard-camera) — connector and
  DTS details.
- [IMX219 Camera](/imx219-camera) — the other supported camera accessory.
