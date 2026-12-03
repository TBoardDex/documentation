---
title: "R5B 音频走线"
sidebar_label: "音频走线"
sidebar_position: 6
slug: "/r5b-audio"
---

# R5B 音频走线

TBoard R5B 不带音频连接器，也不带音频 codec。RK3588S 的音频接口在模块上；codec、
功放、耳机座和喇叭属于底板。

## 谁提供什么

| 项目 | 模块上 | 底板上 |
|---|---|---|
| I2S 控制器 | RK3588S I2S | — |
| 音频 codec | — | ES8388 / NAU8822 这一类 |
| 模拟输出 | — | 功放加喇叭或耳机座 |
| 麦克风输入 | — | 模拟麦克风进 codec，或用 PDM 数字麦克风 |
| HDMI 音频 | 嵌在 HDMI 码流里 | 无需额外接线——音频跟着 HDMI 链路走 |
| S/PDIF | SoC S/PDIF | 如需使用，光口或同轴驱动在底板上 |

## 总线结构

| 信号 | 作用 |
|---|---|
| SCLK（BCLK） | 位时钟 |
| LRCK | 帧时钟 / 字时钟 |
| SDO / SDI | 串行数据出 / 入 |
| MCLK | 主时钟，典型 12.288 MHz 或 24.576 MHz |
| I2C | codec 寄存器控制 |
| PDM CLK / DATA | 数字麦克风，若用 PDM 麦 |

## 设计要点

- **先把主从定下来。** 要么 SoC 出 BCLK / LRCK / MCLK、codec 跟随，要么 codec 做
  主。这一步弄反是最常见的调试失败：没有声音，`dmesg` 里也没有任何有用信息。
- BCLK = 采样率 × 位深 × 声道数。48 kHz、32 bit、双声道就是 3.072 MHz。定下来之前
  先确认 codec 手册接受这个比值。
- MCLK 单独走线并串一个电阻，远离数据线。MCLK 被污染时表现为爆音和咔哒声，而不是
  直接没声。
- 功放使能和耳机插入检测是 SoC 的 GPIO，必须引到底板并在 overlay 里定义。
- 模拟音频走线远离开关电源和 RGMII 的 125 MHz 时钟——这两者在小底板上都是强噪声源。

## 设备树

1. 在底板 overlay 里新增 `simple-audio-card` 节点。
2. 用 `dai-link` 把 SoC 的 I2S 节点和 codec 节点绑起来。
3. codec 的 I2C 地址、功放使能和耳机检测 GPIO 写进 overlay。
4. HDMI 音频不用额外处理——它是显示码流的一部分。

## 引脚分配

I2S、PDM、S/PDIF 各组属于 100-pin 连接器定义的一部分，见[板对板连接器](/r5b-pinout)；
逐脚表要等带连接器页的模块原理图到手后才能补。

## 相关

- [显示走线](/r5b-display) —— HDMI 与 DP，含内嵌音频。
- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
