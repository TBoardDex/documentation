---
title: "R5B GPIO 走线"
sidebar_label: "GPIO 走线"
sidebar_position: 7
slug: "/r5b-gpio"
---

# R5B GPIO 走线

TBoard R5B 通过 100-pin 连接器引出 RK3588S 的 GPIO。具体引出哪几组、每个连接器
多少个脚，属于连接器定义的一部分，见[板对板连接器](/r5b-pinout)。

## 命名与编号

RK3588S 的引脚名是 `GPIO<组>_<端口><序号>`，共 5 组、每组 32 个脚：

```
GPIO0_A0 … GPIO0_D7   第 0 组
GPIO1_A0 … GPIO1_D7   第 1 组
...
GPIO4_A0 … GPIO4_D7   第 4 组
```

Linux 里的全局编号是：

```
组号 × 32 + (端口序号 × 8 + 引脚)
```

所以 `GPIO3_C2` = `3 × 32 + (2 × 8 + 2)` = **114**。端口 A = 0、B = 1、C = 2、D = 3。

## 电气规则

- 多数组是 3.3 V 逻辑。部分 IO 域跟随底板喂给它的电源轨——接 1.8 V 外设前先确认
  那一路电。
- **不要拿引脚直接驱动继电器、灯带或电机。** 一个引脚只出几毫安，必须加 MOS 或
  驱动芯片。
- **复位期间的电平要注意。** 某个脚在上电后浮空拉高，可能在 Linux 起来之前就把
  继电器吸合、把功放打开。上下拉和初始输出电平要在设备树里设死，并用示波器量过。
- 引脚是复用的。当普通 GPIO 用之前，先确认它没有被同一组连接器上的 I2S、I2C、
  PWM、UART 等功能占用。

## 把一个脚用起来

1. 选好脚，在 SoC 数据手册里确认它的 pinmux 功能。
2. 在底板 overlay 里设方向、上下拉和初始电平。
3. 在 Linux 里导出编号并翻转，按键和 LED 用 `gpio-keys` / `gpio-leds`。
4. 接真实负载之前先用示波器量一遍电平——出问题基本都在复位那一段。

## 设备树示例

```dts
/ {
    gpio-keys {
        compatible = "gpio-keys";
        button-power {
            gpios = <&gpio1 0 GPIO_ACTIVE_LOW>;   /* GPIO1_A0，全局 32 */
            linux,code = <KEY_POWER>;
        };
    };

    leds {
        compatible = "gpio-leds";
        led-status {
            gpios = <&gpio2 9 GPIO_ACTIVE_HIGH>;  /* GPIO2_B1，全局 73 */
            default-state = "off";
        };
    };
};
```

具体引出哪些 GPIO，要等带连接器页的模块原理图到手后才能补。

## 相关

- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [网络走线](/r5b-network) —— PHY 复位与中断线。
- [USB 走线](/r5b-usb) —— OTG 角色与 VBUS 使能线。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
