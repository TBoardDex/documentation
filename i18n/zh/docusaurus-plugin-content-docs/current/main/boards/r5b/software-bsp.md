---
title: "R5B 软件与 BSP"
sidebar_label: "软件与 BSP"
sidebar_position: 8
slug: "/r5b-software"
---

# R5B 软件与 BSP

## 出厂镜像

TBoard R5B 出厂带 **Debian / Ubuntu** 镜像，由 TBoard BSP 构建。

由于模块本身没有显示、网络和 USB 接口，镜像通常是在底板上跑起来的：启动日志、
网络和显示输出都来自底板，不来自模块。

## 文件在哪

- [资料下载](/downloads) —— 固件镜像和烧写说明
- [SDK 源码](/sdk-sources) —— 内核、U-Boot 与构建脚本
- [工具](/tools) —— 烧写与调试工具
- [硬件资料](/hardware-files) —— 原理图、PCB 与结构文件

## 设备树

R5B 的设备树只描述模块本身：SoC、内存、eMMC 和 RK806-1 PMIC。属于产品的东西——
屏、以太网 PHY、USB、音频 codec、无线——由**底板的设备树 overlay** 描述，不在
模块 dts 里。

设计底板时，从模块 dts 出发，为你引出的外设新增自己的 overlay。两者保持分开：这样
模块才能在多个产品间复用。

## 内核

镜像版本、设备树文件和补丁集列在[资料下载](/downloads)页每一版镜像旁边。以那一页
的当前版本为准，不要沿用别处看到的版本号。

## 相关

- [板对板连接器](/r5b-pinout) —— 连接器定义。
- [硬件实测](/r5b-hardware-notes) —— 尚待实测的项目。
