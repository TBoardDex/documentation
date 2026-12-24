---
title: "OV13855 摄像头"
sidebar_label: "OV13855 摄像头"
sidebar_position: 3
slug: "/ov13855-camera"
---

# OV13855 摄像头

OV13855 摄像头是一款基于 OmniVision **OV13855** 传感器的 1300 万像素 MIPI
CSI-2 模组，**80° 定焦**镜头，通过 **30 针 FFC** 接入
[TBoard-R5B-MainBoard](/tboard-r5b-mainboard-camera) 的**摄像头 1** 座子。

<img class="img-center" alt="OV13855 摄像头模组" src="/img/ov13855-camera.jpg" />

## 规格参数

<table class="camera-table">
  <thead>
    <tr><th>参数</th><th>参数值</th></tr>
  </thead>
  <tbody>
    <tr><td>型号</td><td>OV13855</td></tr>
    <tr><td>像素</td><td>1300 万</td></tr>
    <tr><td>视场角</td><td>80°</td></tr>
    <tr><td>对焦</td><td>定焦</td></tr>
    <tr><td>接口</td><td>MIPI CSI-2（4-lane）</td></tr>
    <tr><td>连接器</td><td>30 针 FFC</td></tr>
  </tbody>
</table>

## 引脚定义（30 针 FFC）

<table class="camera-table">
  <thead>
    <tr><th>线序</th><th>接口</th><th>说明</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>GND</td><td>地</td></tr>
    <tr><td>2</td><td>NC</td><td>未连接</td></tr>
    <tr><td>3</td><td>GND</td><td>地</td></tr>
    <tr><td>4</td><td>SCL</td><td>I2C 时钟（sensor 控制）</td></tr>
    <tr><td>5</td><td>SDA</td><td>I2C 数据（sensor 控制）</td></tr>
    <tr><td>6</td><td>NC</td><td>未连接</td></tr>
    <tr><td>7</td><td>NC</td><td>未连接</td></tr>
    <tr><td>8</td><td>RST</td><td>sensor 复位</td></tr>
    <tr><td>9</td><td>NC</td><td>未连接</td></tr>
    <tr><td>10</td><td>GND</td><td>地</td></tr>
    <tr><td>11</td><td>MCLK</td><td>主时钟（sensor 时钟输入）</td></tr>
    <tr><td>12</td><td>GND</td><td>地</td></tr>
    <tr><td>13</td><td>3V3</td><td>电源（3.3 V）</td></tr>
    <tr><td>14</td><td>3V3</td><td>电源（3.3 V）</td></tr>
    <tr><td>15</td><td>GND</td><td>地</td></tr>
    <tr><td>16</td><td>MDP0</td><td>MIPI 数据 lane 0 差分正</td></tr>
    <tr><td>17</td><td>MDN0</td><td>MIPI 数据 lane 0 差分负</td></tr>
    <tr><td>18</td><td>GND</td><td>地</td></tr>
    <tr><td>19</td><td>MDN1</td><td>MIPI 数据 lane 1 差分负</td></tr>
    <tr><td>20</td><td>MDP1</td><td>MIPI 数据 lane 1 差分正</td></tr>
    <tr><td>21</td><td>GND</td><td>地</td></tr>
    <tr><td>22</td><td>MCN</td><td>MIPI 时钟差分负</td></tr>
    <tr><td>23</td><td>MCP</td><td>MIPI 时钟差分正</td></tr>
    <tr><td>24</td><td>GND</td><td>地</td></tr>
    <tr><td>25</td><td>MDN2</td><td>MIPI 数据 lane 2 差分负</td></tr>
    <tr><td>26</td><td>MDP2</td><td>MIPI 数据 lane 2 差分正</td></tr>
    <tr><td>27</td><td>GND</td><td>地</td></tr>
    <tr><td>28</td><td>MDN3</td><td>MIPI 数据 lane 3 差分负</td></tr>
    <tr><td>29</td><td>MDP3</td><td>MIPI 数据 lane 3 差分正</td></tr>
    <tr><td>30</td><td>GND</td><td>地</td></tr>
  </tbody>
</table>

连接器为 **30 针双排（2 × 15）FFC**。MIPI 信号包含**四组数据 lane 差分对**
（`MDP0`/`MDN0` … `MDP3`/`MDN3`）与一组时钟差分对（`MCP`/`MCN`）。引脚按蛇形
顺序从 1 编号到 30，具体如下：

<img class="img-center" alt="OV13855 30 针连接器引脚线序" src="/img/ov13855-pinout.png" />

## 兼容性

### TBoard-R5B-MainBoard

参考底板的**摄像头 1** 座子专为这颗 OV13855 模组布线。板级 DTS 在 I2C1 上启用
`ov13855_1@36`（模组 `CMK-OT2016-FV1`），通路为
`csi2_dphy0` → `mipi2_csi2` → `rkcif_mipi_lvds2` → `rkisp0_vir1`。把模组的 30
针 FFC 插入摄像头 1，sensor 会以 `0x36` 探测成功——详见
[摄像头（TBoard-R5B-MainBoard）](/tboard-r5b-mainboard-camera)。

### R5A（RK3588S）

R5A 不支持：其唯一一路 CSI 连接器仅为 IMX219（2-lane）模组布线。详见
[摄像头（R5A）](/r5a-camera)。

## 验证与采集

探测、采集与 GStreamer 命令在各板卡上通用——v4l2 / `media-ctl` 通路与排障表
见[摄像头](/camera)。简而言之：

```bash
dmesg | grep -i ov13855         # 探测：sensor 名称 + I2C 地址
v4l2-ctl --list-devices         # 采集节点与 ISP 节点
media-ctl -p -d /dev/media0     # sensor -> dphy -> rkcif -> rkisp 通路
```

## 相关页面

- [摄像头](/camera) — 探测、采集、GStreamer 预览、排障。
- [摄像头（TBoard-R5B-MainBoard）](/tboard-r5b-mainboard-camera) — 连接器与 DTS 细节。
- [IMX219 摄像头](/imx219-camera) — 另一款支持的摄像头配件。
