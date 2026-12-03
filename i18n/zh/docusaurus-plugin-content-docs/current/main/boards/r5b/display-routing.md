---
title: "R5B 显示走线"
sidebar_label: "显示走线"
sidebar_position: 3
slug: "/r5b-display"
---

# R5B 显示走线

TBoard R5B 本身不带任何显示连接器。RK3588S 的显示控制器在模块上，信号经三个
100-pin 板对板连接器引出，所以每一个输出连接器、每一块屏和背光都在底板上。

## 模块可提供的显示接口

| 接口 | 通路 | 底板上通常怎么用 |
|---|---|---|
| HDMI 2.1 | SoC HDMI TX → 100-pin 连接器 | HDMI Type-A 座 + ESD 阵列 + 电平保护 |
| DP | SoC DP → 100-pin 连接器 | DP 座，或 USB-C 的 DP alt mode |
| eDP | SoC eDP → 100-pin 连接器 | eDP 屏 FPC，或用 eDP 转 LVDS 桥接老屏 |
| MIPI-DSI | SoC DSI lanes → 100-pin 连接器 | MIPI 屏 FPC，或 DSI 转 LVDS / RGB 桥接 |

8K@60 输出和多屏独立显示是 RK3588S 显示引擎的能力。产品实际能跑到多少，取决于
你在底板上走了几组 lane、接了哪个连接器——模块不替你决定这件事。

## 底板必须自己做的

- 每个对外显示口的连接器和 ESD 保护
- HDMI 和 DP 的 HPD（热插拔检测）和 DDC / EDID 线——它们是 SoC 侧信号，必须引到连接器
- DSI / eDP 屏的屏电源与背光驱动；模块不负责切换屏电
- 如果屏是触摸屏，还有触摸控制器的 I2C 和中断线
- 阻抗控制的差分对，对内等长，并参考完整地平面

## 设备树

模块 dts 只描述 SoC 的显示控制器。屏的时序、连接器节点、背光 PWM 和 HPD 的 GPIO
属于底板 overlay：

1. 从模块 dts 出发。
2. 按屏手册的时序参数新增一个 panel 节点。
3. 把 DSI 或 eDP host 绑到该 panel 节点。
4. 在 overlay 里加背光 PWM 和使能 GPIO。
5. 重新编译内核并刷镜像。

模块 overlay 不要改——这正是同一个模块能跨产品复用的原因。

## 引脚分配

承载 HDMI、DP、eDP 和 DSI 的 lane 组属于 100-pin 连接器定义的一部分，见
[板对板连接器](/r5b-pinout)；逐脚表要等带连接器页的模块原理图到手后才能补。

## 相关

- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [软件与 BSP](/r5b-software) —— 镜像与设备树分层。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
