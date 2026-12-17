---
title: "硬件资料"
sidebar_label: "硬件资料"
sidebar_position: 2
slug: "/hardware-files"
---

# 硬件资料

![硬件文档包占位图 960 x 540 px](/img/placeholder-960x540.png)

> 图片占位：**960 × 540 px**（建议用途：文档 / 图纸包总览）。后期请替换为
> 相同尺寸的真实图片。

设计资料发布在 [TBoard 论坛](https://forum.tboard.org/c/rk3588s/16)，见
[R5A 产品帖](https://forum.tboard.org/t/45)与 [R5B 产品帖](https://forum.tboard.org/t/46)，
是底板设计、外壳建模和维修的参考依据。

## R5A 资料

- [`TBoard-R5A_Product_Specification_EN_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/jYMzD1U4md4PMMY80cIJoBVSGjD.pdf)
- [`TBoard-R5A_产品规格书_中文版_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/aqX5Bg3E4NA0vTQAJPRz7rKphx2.pdf)
- [`原理图TBoard_R5A_V10.pdf`](https://forum.tboard.org/uploads/short-url/au3rQb8KHaiX7VmtcwgaLr8SXUW.pdf)
- [`位号图TBoard_R5A_V10.pdf`](https://forum.tboard.org/uploads/short-url/c8Yavuftk8crWN1QNNsPKsl3MM5.pdf)
- [`TBoard_R5A_V10_源文件_Cadence.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_源文件_PADS.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_结构文件_DXF.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_生产文件_Gerber.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)
- [`TBoard_R5A_V10_生产文件_SMT.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5a-v10%2F48)

## R5B 资料

- [`TBoard-R5B_产品规格书_中文版_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/1KTOUF1XQnmY4Rf6V2zIqS9jDZy.pdf)
- [`TBoard-R5B_Product_Specification_EN_V1.0.pdf`](https://forum.tboard.org/uploads/short-url/hJGAIMUDNPnrJD2MAyevaSwu6jP.pdf)
- [`原理图TBoard_R5B-B_V10_261117.pdf`](https://forum.tboard.org/uploads/short-url/kPzEYToN5XHDcKB9wTQ1TCAi4J8.pdf)
- [`位号图TBoard_R5B-B_V10_261117.pdf`](https://forum.tboard.org/uploads/short-url/pkPfeDtMoi9WBwWCGhedpUprtrE.pdf)
- [`TBoard_R5B_V10_源文件_Cadence.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_源文件_PADS.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_生产文件_Gerber.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)
- [`TBoard_R5B_V10_生产文件_SMT.zip`](https://forum.tboard.org/login?redirect=%2Ft%2Ftboard-r5b-v10%2F49)

引脚级信息见 [R5A 40-PIN 引脚定义](/r5a-pinout)，本页只介绍可下载的文档。

## 硬件版本

| 版本 | 改动 |
|---|---|
| V10 | 首个量产版本 |

对照原理图测量前，先确认丝印上的版本号和 Wi-Fi 模组的丝印型号；现行量产版本为 V10。

## 使用这些资料

- **结构设计**：用 STEP 模型做外壳，天线区域必须留空——板载 Wi-Fi 天线不能
  被金属板覆盖。
- **散热**：SoC 与 LPDDR4 堆叠是主要热源，2D 图纸中给出了散热器接触面尺寸。
- **供电**：Type-C 输入支持 **5 V – 23 V**。设计底板时保留输入保护，不要把
  5 V 反灌进 40-pin 排针。
- **对配件**：CSI / DSI 为 0.5 mm 间距 FPC，风扇与 RTC 电池为 0.8 mm 间距。
  间距买错是摄像头、屏幕“没反应”的最常见原因。

## 检修与验证

1. 把丝印版本与原理图版本对齐。
2. 更换元件前先按原理图测电源轨：3.3 V、5 V 与 DRAM 供电。
3. 某一路缺失时，先怀疑 PMIC（RK806），原理图上标有测试点。
4. 维修完成后，按[首次启动](/first-boot)做基础检查，并按 [GPIO](/gpio)、
   [I2C](/i2c)页面的方法扫描接口。

## 相关页面

- [TBoard R5A](/tboard-r5a) — 规格与接口说明。
- [R5A 40-PIN 引脚定义](/r5a-pinout) — 排针引脚分配。
- [资料下载](/downloads) — 各类资料的统一入口。
- [工具与驱动](/tools) — 修复后重新点亮板卡所需的软件。
