---
title: "7 英寸 DSI 显示屏"
sidebar_label: "7 英寸 DSI 显示屏"
sidebar_position: 4
slug: "/7inch-dsi-display"
---

# 7 英寸 DSI 显示屏

7 英寸 DSI 显示屏是一块 **800 × 480 IPS** 面板，**MIPI DSI（2-lane）**输入，
**15 针 FFC** 连接，接入 R5A 的 MIPI DSI 连接器（CON15）。

<img class="img-center" alt="7 英寸 DSI 显示屏" src="/img/7inch-dsi-display.png" />

## 规格参数

<table class="camera-table">
  <thead>
    <tr><th>参数</th><th>参数值</th></tr>
  </thead>
  <tbody>
    <tr><td>尺寸</td><td>7 英寸</td></tr>
    <tr><td>分辨率</td><td>800 × 480</td></tr>
    <tr><td>面板</td><td>IPS</td></tr>
    <tr><td>接口</td><td>MIPI DSI（2-lane）</td></tr>
    <tr><td>连接器</td><td>15 针 FFC</td></tr>
    <tr><td>背光</td><td>外接背光座子</td></tr>
  </tbody>
</table>

## 引脚定义（15 针 FFC）

<table class="camera-table">
  <thead>
    <tr><th>线序</th><th>信号</th><th>说明</th></tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>3.3V</td><td>电源</td></tr>
    <tr><td>2</td><td>3.3V</td><td>电源</td></tr>
    <tr><td>3</td><td>GND</td><td>地</td></tr>
    <tr><td>4</td><td>I2C_SDA</td><td>I2C 数据</td></tr>
    <tr><td>5</td><td>I2C_SCL</td><td>I2C 时钟</td></tr>
    <tr><td>6</td><td>GND</td><td>地</td></tr>
    <tr><td>7</td><td>MIPI_D0+</td><td>MIPI DSI 数据 lane 0 差分正</td></tr>
    <tr><td>8</td><td>MIPI_D0-</td><td>MIPI DSI 数据 lane 0 差分负</td></tr>
    <tr><td>9</td><td>GND</td><td>地</td></tr>
    <tr><td>10</td><td>MIPI_CLK+</td><td>MIPI DSI 时钟差分正</td></tr>
    <tr><td>11</td><td>MIPI_CLK-</td><td>MIPI DSI 时钟差分负</td></tr>
    <tr><td>12</td><td>GND</td><td>地</td></tr>
    <tr><td>13</td><td>MIPI_D1+</td><td>MIPI DSI 数据 lane 1 差分正</td></tr>
    <tr><td>14</td><td>MIPI_D1-</td><td>MIPI DSI 数据 lane 1 差分负</td></tr>
    <tr><td>15</td><td>GND</td><td>地</td></tr>
  </tbody>
</table>

## 兼容性

### R5A（RK3588S）

该屏接入 R5A 的 MIPI DSI FPC 连接器（CON15），其 2-lane DSI + I2C4（复用 M3）
信号与 R5A 的 `&dsi0`（VP3）及 I2C4 M3 布线一致。它正是出厂镜像默认配置的
7 英寸 800×480 触摸屏（TC358762 DSI→DPI 桥接芯片），无需修改设备树即可直接
使用。详见[显示屏（R5A）](/r5a-display)。

<img class="img-center" alt="R5A 连接 7 英寸 DSI 显示屏实物" src="/img/r5a-7inch-display-wiring.jpg" />

## 相关页面

- [显示输出](/display) — DSI 布线规则与状态检查。
- [显示屏（R5A）](/r5a-display) — DSI 连接器与面板 DTS。
- [IMX219 摄像头](/imx219-camera) 与 [OV13855 摄像头](/ov13855-camera) — 摄像头配件。
