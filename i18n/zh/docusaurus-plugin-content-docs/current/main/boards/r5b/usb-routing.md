---
title: "R5B USB 走线"
sidebar_label: "USB 走线"
sidebar_position: 5
slug: "/r5b-usb"
---

# R5B USB 走线

TBoard R5B 没有 USB 连接器。RK3588S 的 USB 控制器在模块上；连接器、VBUS 开关和
Type-C 逻辑都在底板上。

## 必须引到底板的信号

| 信号组 | 说明 |
|---|---|
| USB 3.0 SuperSpeed TX / RX 对 | 差分；TX 对在连接器处做交流耦合 |
| USB 2.0 D+ / D- | 差分；与同一连接器上的 SuperSpeed 口共用 |
| VBUS（5 V） | 由底板提供并开关，绝不能直接接到模块电源轨 |
| ID / OTG 角色 strap | 决定 OTG 口做 host 还是 device |
| CC1 / CC2 | 仅 Type-C 需要——SoC 不驱动这两根，由 CC 或 PD 控制器负责 |

SuperSpeed 和 High-Speed 各有几个口、每个口用哪一组连接器引脚，属于 100-pin 定义
的一部分，见[板对板连接器](/r5b-pinout)。

## 设计要点

**SuperSpeed 差分对。** 90 Ω 差分，对内等长；TX 对在靠近连接器的位置加 0.1 µF 交流
耦合电容。连接器处要加 ESD 阵列——不做保护，现场第一次热插拔之后这个口就废了。

**USB 2.0。** 90 Ω 差分，连接器处加 ESD，并让这对线远离 SuperSpeed 对和 RGMII 时钟。

**VBUS。** 每个 host 口都要有自己的限流开关（标准口一般 1.5 A），再加反灌保护。
不要把 VBUS 直接接到模块电源轨：插进来的设备在异常情况下会把电流倒灌回来。

**Type-C。** 底板上必须有 CC 逻辑或 PD 控制器——SoC 不驱动 CC1 / CC2，没有控制器
这个口就停在默认角色，永远协商不起来。角色也是这个控制器决定的，所以“USB-C 既能
做 host 又能做 device”是底板的能力，不是模块的能力。

**Type-C 走 DP alt mode。** 如果同一个连接器要出 DisplayPort，SuperSpeed 的 lane
必须用 mux 在 USB 控制器和显示通路之间切换。DP 信号由 SoC 侧 combo PHY 提供，但
mux、CC 控制器和正反插处理都是底板上的器件。

## 设备树

- 每个 USB 控制器的 `dr_mode` 设成 `host`、`peripheral` 或 `otg`，要和底板实际接法一致。
- 如果装了 Type-C / PD 控制器，在底板 overlay 里加对应节点，并把角色切换指向它。
- PHY 和控制器节点保留在模块 dts 里。

## 相关

- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [网络走线](/r5b-network) —— 以太网与 PHY 走线。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
