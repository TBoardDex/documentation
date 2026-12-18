---
title: "电源与存储"
sidebar_label: "电源与存储"
sidebar_position: 7
slug: "/r5b-orangepi-cm5-tablet-power"
---

# 电源、存储与其他

- **充电** —— I2C6 `0x6a` 上的 SC89890：4.4 V 稳压、4 A 充电电流。参考底板支持
  电池。
- **RTC** —— I2C7 `0x51` 上的 HYM8563。
- **存储** —— eMMC 走 `&sdhci`（HS400），microSD 走 `&sdmmc`；`&sfc` 关闭。
- **风扇** —— `&pwm15`（20 kHz）上的 `pwm-fan`，6 档冷却等级带温度跳变点。
- **状态灯** —— GPIO4_B6，`heartbeat` 触发。
- **红外遥控** —— `&pwm11`，`rockchip,remotectl-pwm`。
- **看门狗** —— `&wdt` 已启用。
