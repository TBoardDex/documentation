---
title: "接线、环境与模型"
sidebar_label: "环境搭建"
sidebar_position: 2
slug: "/projects/r5a-ai-preview/build"
---

# 接线、环境与模型

## 1. 接线和启动

按 [R5A 快速上手](/quick-start) 完成[镜像下载](/download-firmware)、[烧录](/flashing)和[首次启动](/first-boot)。先接一台摄像头，将它、R5A 的有线口和电脑接到同一台路由器或其下的交换机。给摄像头单独供电。电脑也可以使用该路由器的非隔离 Wi-Fi。

![有线局域网接线](/img/r5a-ai-build.svg)

记录路由器分配的地址。本文用 `192.168.1.50` 表示板卡，`.51` 和 `.52` 表示两台摄像头，操作时换成现场地址。建议给板卡做 DHCP 地址保留。有线与 Wi-Fi 同网段时，先用有线地址完成测试。

## 2. 核对板端环境

实测环境为 Debian 13 arm64、Linux 6.12.81、Python 3.13.5、GStreamer 1.26.10、RKNPU 驱动 0.9.8 和 librknnrt 2.3.2。使用系统 Python 3.12 或更高版本，代码需要 `math.sumprod`。以下命令在 R5A 本地终端或 SSH 会话中以 root 执行。

```bash
apt update
apt install -y git curl ca-certificates openssl build-essential iproute2 util-linux \
  python3 python3-gi python3-gi-cairo python3-gst-1.0 python3-cairo \
  gir1.2-gtk-3.0 gir1.2-gdkpixbuf-2.0 gir1.2-gstreamer-1.0 \
  gstreamer1.0-tools gstreamer1.0-plugins-base gstreamer1.0-plugins-good \
  gstreamer1.0-plugins-bad fonts-noto-cjk
```

```bash
uname -m
python3 -V
cat /sys/kernel/debug/rknpu/version
ldconfig -p | grep librknnrt
gst-inspect-1.0 mppvideodec | grep -E 'Long-name|Filename'
ip -br -4 addr
```

确认架构为 `aarch64`、能找到 `librknnrt.so` 和 `libgstrockchipmpp.so`。上述 apt 包只提供通用依赖。若缺少 RKNN 运行库、NPU 驱动或 MPP 插件，先使用带对应组件的板厂镜像或配套 SDK。缺少 `/sys/kernel/debug/rknpu/load` 或 `/proc/mpp_service/load_interval` 会影响监控。可用 `test -r /sys/kernel/debug/rknpu/load && test -w /proc/mpp_service/load_interval && echo OK` 检查。

## 3. 离线一键安装（推荐）

在联网电脑下载 [ARM64 离线包](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-offline-arm64-v1.0.0.tar.gz) 和 [SHA256SUMS](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/SHA256SUMS)，一起复制到板端空目录。离线包已包含三份 RKNN 模型、词表、网页和四个 ARM64 动态库，无需在板端下载模型或编译。第 2 步中的运行环境需事先具备，使用离线包可以跳过 Git 和编译器的安装。

在该目录执行下列命令。若校验失败，请停止安装。

```bash
grep 'offline-arm64' SHA256SUMS | sha256sum -c - &&
tar -xzf r5a-ai-preview-offline-arm64-v1.0.0.tar.gz &&
cd r5a-ai-preview &&
bash install.sh
```

安装器自动选择板端 IP。多网卡时可将最后一行换成 `bash install.sh 192.168.1.50`，使用板卡实际地址。安装成功后直接前往[运行与排障](run.md)。如果旧版占用 8443，安装器会退出并保留旧服务。

如需单独获取[模型包](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-models-v1.0.0.tar.gz)或[源码包](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-source-v1.0.0.tar.gz)，请使用同一份校验表。完整离线包已包含两者，无需重复下载。

## 4. 从源码构建（可选）

如需修改代码，在板端另建工作目录，避免占用安装目标 `/opt/r5a-ai-preview`。先阅读[第三方资源说明](https://github.com/TBoardDex/r5a-ai-preview/blob/v1.0.0/THIRD_PARTY_NOTICES.md)。下载阶段需要连接 GitHub 和 Hugging Face。

```bash
cd /opt
git clone --depth 1 --branch v1.0.0 https://github.com/TBoardDex/r5a-ai-preview.git r5a-preview-src
cd r5a-preview-src
```

| 上游文件 | 放置位置（相对示例根目录） | 用途 |
|---|---|---|
| RKNNAI RK3588 YOLOv8n，`yolov8n-640x640-w8a8-1/yolov8n.rknn` | `live/person.rknn` | 640 × 640 行人检测，使用 COCO 第 0 类 |
| Immich ViT-B-32__openai，`visual/rknpu/rk3588/model.rknn` | `visual.rknn` | 人物局部图像特征 |
| 同版本 `textual/rknpu/rk3588/model.rknn` | `textual.rknn` | 英文标签特征 |
| 同版本 `textual/tokenizer.json` | `tokenizer.json` | 文本词表 |
| Rockchip RKNN Toolkit2，`rknn_api.h` | `rknn_api.h` | C 接口声明 |

```bash
sh fetch.sh
sha256sum -c assets.sha256
sh build.sh
bash install.sh
```

```text
/opt/r5a-preview-src/
├── fetch.sh   build.sh   setup.sh   assets.sha256
├── demo.py    bridge.c   bridge.so  rknn_api.h
├── textual.rknn   visual.rknn   tokenizer.json
└── live/
    ├── person.rknn   detect.c   attr.c
    ├── detect0.so    attr.so    attr1.so
    ├── worker.py     fast.py    panel_screen.py
    └── panel.py      index.html
```

两个 `model.rknn` 同名，手工准备时必须分别重命名。检测器要求 9 个 INT8 NCHW 输出，三个尺度各有 64、80、1 通道。随意替换模型可能导致初始化失败。

安装完成后，进入[运行与排障](run.md)。
