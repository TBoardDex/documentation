---
title: "Wiring, dependencies and models"
sidebar_label: "Build"
sidebar_position: 2
slug: "/projects/r5a-ai-preview/build"
---

# Wiring, dependencies and models

## 1. Connect and boot

Follow the [R5A quick start](/quick-start) to [download](/download-firmware), [flash](/flashing) and [boot](/first-boot) the image. Connect one camera, the board Ethernet port and a computer to the same router or downstream switch. Power the camera separately. The computer may use Wi-Fi on the same LAN with client isolation disabled.

![Wired LAN layout](/img/r5a-ai-build.svg)

Replace the example board address `192.168.1.50` and camera addresses `.51` and `.52` with the actual DHCP leases. Reserve the board address if possible. Start with the wired address if Wi-Fi and Ethernet share a subnet.

## 2. Check the board

Tested on Debian 13 arm64, Linux 6.12.81, Python 3.13.5, GStreamer 1.26.10, RKNPU driver 0.9.8 and librknnrt 2.3.2. Use system Python 3.12 or newer for `math.sumprod`. Run the following as root on the board locally or over SSH.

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

Expect `aarch64`, `librknnrt.so` and `libgstrockchipmpp.so`. The apt packages cover generic dependencies. Obtain the matching RKNN runtime, NPU driver and MPP plugin from the board image or vendor SDK if missing. For monitoring, check `test -r /sys/kernel/debug/rknpu/load && test -w /proc/mpp_service/load_interval && echo OK`.

## 3. Offline installation (recommended)

Download the [ARM64 offline kit](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-offline-arm64-v1.0.0.tar.gz) and [SHA256SUMS](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/SHA256SUMS) on a connected computer. Transfer both to an empty directory on the board. The kit includes three RKNN models, the tokenizer, web UI and four ARM64 libraries. Preinstall the runtime dependencies from step 2. Git, compiler tools and model downloads are unnecessary on the target.

Run these commands in that directory. Stop if the checksum fails.

```bash
grep 'offline-arm64' SHA256SUMS | sha256sum -c - &&
tar -xzf r5a-ai-preview-offline-arm64-v1.0.0.tar.gz &&
cd r5a-ai-preview &&
bash install.sh
```

The installer selects the board IP. On a multi-interface board, replace the last line with `bash install.sh 192.168.1.50` using the actual IP. Continue directly to [Run and troubleshoot](run.md). If a previous service uses port 8443 the installer exits without replacing it.

The [models archive](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-models-v1.0.0.tar.gz) and [source archive](https://github.com/TBoardDex/r5a-ai-preview/releases/download/v1.0.0/r5a-ai-preview-source-v1.0.0.tar.gz) use the same checksum file. Both are already included in the offline kit.

## 4. Build from source (optional)

Use a separate working directory. Leave `/opt/r5a-ai-preview` free for installation. Review the [third-party notices](https://github.com/TBoardDex/r5a-ai-preview/blob/v1.0.0/THIRD_PARTY_NOTICES.md). Fetching requires GitHub and Hugging Face access.

```bash
cd /opt
git clone --depth 1 --branch v1.0.0 https://github.com/TBoardDex/r5a-ai-preview.git r5a-preview-src
cd r5a-preview-src
```

| Upstream file | Destination relative to the example root | Purpose |
|---|---|---|
| RKNNAI RK3588 YOLOv8n, `yolov8n-640x640-w8a8-1/yolov8n.rknn` | `live/person.rknn` | 640 × 640 detection, COCO class 0 |
| Immich ViT-B-32__openai, `visual/rknpu/rk3588/model.rknn` | `visual.rknn` | Image features from person crops |
| Same revision, `textual/rknpu/rk3588/model.rknn` | `textual.rknn` | English label features |
| Same revision, `textual/tokenizer.json` | `tokenizer.json` | Vocabulary |
| Rockchip RKNN Toolkit2, `rknn_api.h` | `rknn_api.h` | C interface |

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

Rename the two `model.rknn` files separately if placing them manually. The detector expects nine INT8 NCHW outputs with 64, 80 and 1 channels at each of three scales. An arbitrary replacement can fail initialization.

After installation, continue to [Run and troubleshoot](run.md).
