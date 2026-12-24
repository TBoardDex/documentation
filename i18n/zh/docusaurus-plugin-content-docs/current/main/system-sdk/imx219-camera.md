---
title: "IMX219 摄像头"
sidebar_label: "IMX219 摄像头"
sidebar_position: 2
slug: "/imx219-camera"
---

# IMX219 摄像头

IMX219 摄像头是一款基于索尼 **IMX219** 传感器的 800 万像素 MIPI CSI-2 模组，
是 TBoard 板卡的标准摄像头配件。同一块 **2-lane、15 针 FFC** 模组（兼容
`rpi-camera-v2`）既可用于 [R5A（RK3588S）](/r5a-camera)，也可用于
[TBoard-R5B-MainBoard](/tboard-r5b-mainboard-camera)。

<img class="img-center" alt="IMX219 摄像头模组" src="/img/imx219-camera.jpg" />

## 规格参数

<table class="camera-table">
  <thead>
    <tr><th>参数</th><th>参数值</th></tr>
  </thead>
  <tbody>
    <tr><td>型号</td><td>IMX219 79°</td></tr>
    <tr><td>像素</td><td>800 万</td></tr>
    <tr><td>感光芯片</td><td>索尼 IMX219</td></tr>
    <tr><td>芯片像素尺寸</td><td>1.12 µm(H) × 1.12 µm(V)</td></tr>
    <tr><td>分辨率</td><td>3296 × 2512</td></tr>
    <tr><td>CMOS 尺寸</td><td>1/4 英寸</td></tr>
    <tr><td>红外滤光片</td><td>集成</td></tr>
    <tr><td>光圈</td><td>F2.0</td></tr>
    <tr><td>焦距</td><td>2.85 mm</td></tr>
    <tr><td>畸变</td><td>&lt; 1%</td></tr>
    <tr><td>镜头尺寸</td><td>6.5 × 6.5 mm</td></tr>
  </tbody>
</table>

## 引脚定义（15 针 FFC）

<table class="camera-table">
  <thead>
    <tr><th>线序</th><th>接口</th><th>说明</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>3.3~5V</td><td>模组电源输入</td></tr>
    <tr><td>2</td><td>SDA</td><td>I2C 数据（sensor 控制）</td></tr>
    <tr><td>3</td><td>SCL</td><td>I2C 时钟（sensor 控制）</td></tr>
    <tr><td>4</td><td>LED</td><td>指示灯 / LED 控制</td></tr>
    <tr><td>5</td><td>LDO-PW</td><td>LDO 电源（稳压器使能）</td></tr>
    <tr><td>6</td><td>GND</td><td>地</td></tr>
    <tr><td>7</td><td>CP</td><td>MIPI 时钟差分正</td></tr>
    <tr><td>8</td><td>CN</td><td>MIPI 时钟差分负</td></tr>
    <tr><td>9</td><td>GND</td><td>地</td></tr>
    <tr><td>10</td><td>P2</td><td>MIPI 数据 lane 2 差分正</td></tr>
    <tr><td>11</td><td>N2</td><td>MIPI 数据 lane 2 差分负</td></tr>
    <tr><td>12</td><td>GND</td><td>地</td></tr>
    <tr><td>13</td><td>P1</td><td>MIPI 数据 lane 1 差分正</td></tr>
    <tr><td>14</td><td>N1</td><td>MIPI 数据 lane 1 差分负</td></tr>
    <tr><td>15</td><td>GND</td><td>地</td></tr>
  </tbody>
</table>

MIPI 信号构成三组差分对——一组时钟（`CP`/`CN`）与两组数据 lane
（`P1`/`N1`、`P2`/`N2`），这正是两块板卡为 IMX219 启用的 2-lane 配置。

## 兼容性

### R5A（RK3588S）

R5A 提供 **一路 MIPI CSI 连接器**（2-lane），专为 IMX219 类模组布线。板级
DTS 通过 include `rk3588s-TBoard-R5A-camera.dtsi`，将 sensor 以 `imx219@0x10`
挂在 I2C8 控制总线（复用 M2）上，使用 `csi2_dphy1` 数据 lane 1/2 与 24 MHz
`xvclk`。把模组的 15 针 FFC 插入 CSI 连接器后，开机即可识别为
`rpi-camera-v2`——详见[摄像头（R5A）](/r5a-camera)。

### TBoard-R5B-MainBoard

参考底板提供 **三个摄像头座子**，其中两个可接本 IMX219 模组（第三个为
OV13855 座子）：

| 座子 | Sensor 节点 | 控制总线 | 数据通路 |
|---|---|---|---|
| 摄像头 2 | `imx219_cam2@10` | I2C6 | `csi2_dcphy0` → `mipi0_csi2` → `rkcif_mipi_lvds` → `rkisp1_vir0` |
| 摄像头 3 | `imx219_cam3@10` | I2C7 | `csi2_dcphy1` → `mipi1_csi2` → `rkcif_mipi_lvds1` → `rkisp1_vir1` |

两者均在板级 DTS 中启用；把模组插入任一座子，对应节点会以 `0x10` 探测成功。
详见[摄像头（TBoard-R5B-MainBoard）](/tboard-r5b-mainboard-camera)。

## 验证与采集

探测、采集与 GStreamer 命令在各板卡上通用——v4l2 / `media-ctl` 通路与排障表
见[摄像头](/camera)。简而言之：

```bash
dmesg | grep -i imx219          # 探测：sensor 名称 + I2C 地址
v4l2-ctl --list-devices         # 采集节点与 ISP 节点
media-ctl -p -d /dev/media0     # sensor -> dphy -> rkcif -> rkisp 通路
```

## 相关页面

- [摄像头](/camera) — 探测、采集、GStreamer 预览、排障。
- [摄像头（R5A）](/r5a-camera) 与
  [摄像头（TBoard-R5B-MainBoard）](/tboard-r5b-mainboard-camera) — 各板卡的连接器与 DTS 细节。
