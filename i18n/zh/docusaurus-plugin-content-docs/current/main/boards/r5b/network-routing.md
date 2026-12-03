---
title: "R5B 网络走线"
sidebar_label: "网络走线"
sidebar_position: 4
slug: "/r5b-network"
---

# R5B 网络走线

TBoard R5B 没有网口，也没有 PHY。RK3588S 的 GMAC 控制器在模块上；PHY、网络变压器
和 RJ45 网口座属于底板。

## 谁提供什么

| 项目 | 模块上 | 底板上 |
|---|---|---|
| MAC | RK3588S GMAC 控制器 | — |
| PHY | — | RGMII 千兆 PHY（RTL8211、KSZ9031 这一类） |
| 网络变压器 | — | 集成式 magjack 或分立变压器 |
| RJ45 | — | 带链路 / 活动指示灯的网口座 |
| 参考时钟 | 由 SoC 或 PHY 提供，设计时选 | 若由 PHY 做时钟主，需要晶体或时钟缓冲 |

MAC 侧经 100-pin 连接器以 **RGMII** 引出（百兆方案走 RMII）：MDIO / MDC 管理线、
TX / RX 时钟、每方向 4 位数据，以及 TX / RX 控制线。

## 设计要点

- RGMII 是源同步接口。每组数据相对自己的时钟等长，并按 PHY 厂家给出的数值加
  clock-to-data 偏斜——这个数与 PHY 系列有关，不是固定的经验值。
- MDIO / MDC 要远离 RGMII 数据对。它们本身是慢信号，但紧贴 125 MHz 时钟，很容易
  被串扰。
- PHY 复位和中断是 SoC 侧信号，要引到 PHY，并在底板 overlay 里定义，不要写进模块 dts。
- 要做两个独立网口，就把两路 MAC 都用上——每一路都需要自己的 PHY、变压器和网口座。
- 如果产品需要 PoE，那完全属于底板：PD 控制器、DC/DC 和隔离都在底板上。模块没有
  PoE 电路，也没有 24 V 输入。

## 设备树

1. MAC 节点保留在模块 dts 里。
2. 在底板 overlay 里新增 PHY 节点：PHY 地址、复位 GPIO、时钟来源，以及实测得到的
   RGMII 延迟值。
3. 把 PHY mode 设成 `rgmii`、`rgmii-id`、`rgmii-txid` 或 `rgmii-rxid`，要和你实际把
   延迟加在哪一侧一致——PHY 侧、MAC 侧还是 PCB 走线。
4. 重新编译内核并刷镜像。

延迟设错的典型表现是：链路能协商成功，但一上负载就丢包，而不是直接不通。

## 引脚分配

RGMII 各组和 MDIO / MDC 引脚属于 100-pin 连接器定义的一部分，见
[板对板连接器](/r5b-pinout)；逐脚表要等带连接器页的模块原理图到手后才能补。

## 相关

- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [USB 走线](/r5b-usb) —— USB 与 Type-C 走线。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
