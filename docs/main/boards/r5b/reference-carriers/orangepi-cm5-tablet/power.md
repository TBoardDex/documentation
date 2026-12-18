---
title: "Power & storage"
sidebar_label: "Power"
sidebar_position: 7
slug: "/r5b-orangepi-cm5-tablet-power"
---

# Power, storage and misc

- **Battery charger** — SC89890 on I2C6 `0x6a`: 4.4 V regulation, 4 A charge
  current. The reference carrier is battery-capable.
- **RTC** — HYM8563 on I2C7 `0x51`.
- **Storage** — eMMC on `&sdhci` (HS400), microSD on `&sdmmc`; `&sfc` is
  disabled.
- **Fan** — `pwm-fan` on `&pwm15` (20 kHz), six cooling levels with temperature
  trips.
- **Status LED** — GPIO4_B6, `heartbeat` trigger.
- **IR remote** — `&pwm11` as `rockchip,remotectl-pwm`.
- **Watchdog** — `&wdt` enabled.
