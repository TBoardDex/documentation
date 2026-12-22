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

*有线局域网接线 · 替代示意图，非现场实拍。替换尺寸 1200 × 675 px (16:9).*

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

## 3. 获取示例

```bash
cd /opt
git clone --depth 1 --filter=blob:none --sparse https://github.com/TBoardDex/documentation.git r5a-guide
cd r5a-guide
git sparse-checkout set examples/r5a-ai-preview
cd examples/r5a-ai-preview
cat README.md
```

## 4. 准备模型并编译

先阅读示例 README 中的上游许可。`fetch.sh` 从上游固定版本下载五个文件并核对 SHA-256。首次下载需要访问 GitHub 和 Hugging Face。仓库仅提供代码和校验清单。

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
```

```text
/opt/r5a-guide/examples/r5a-ai-preview/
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

**离线部署**：在联网 Linux 电脑上执行第 3 步和 `sh fetch.sh`，从示例根目录运行 `tar -czf ../r5a-preview.tar.gz .`。把压缩包复制到板端 `/tmp`，创建上图的根目录，进入后运行 `tar -xzf /tmp/r5a-preview.tar.gz`、`sha256sum -c assets.sha256` 和 `sh build.sh`。通用依赖和板厂运行库仍须预装。编译必须在板端完成。

看到五个文件校验通过及 `R5A build OK` 后，进入[运行与排障](run.md)。
