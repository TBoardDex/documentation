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

*Wired LAN layout · Illustration, not a capture. Replacement size 1200 × 675 px (16:9).*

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

## 3. Get the example

```bash
cd /opt
git clone --depth 1 --filter=blob:none --sparse https://github.com/TBoardDex/documentation.git r5a-guide
cd r5a-guide
git sparse-checkout set examples/r5a-ai-preview
cd examples/r5a-ai-preview
cat README.md
```

## 4. Fetch and compile

Review upstream terms in the example README first. `fetch.sh` downloads five pinned files from GitHub and Hugging Face and checks SHA-256. The repository includes code and checksums only.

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

Rename the two `model.rknn` files separately if placing them manually. The detector expects nine INT8 NCHW outputs with 64, 80 and 1 channels at each of three scales. An arbitrary replacement can fail initialization.

**Offline installation** — Run step 3 and `sh fetch.sh` on an online Linux host. From the example root, run `tar -czf ../r5a-preview.tar.gz .`. Copy the archive to `/tmp` on the board. Create and enter the root directory shown above, then run `tar -xzf /tmp/r5a-preview.tar.gz`, `sha256sum -c assets.sha256` and `sh build.sh`. Preinstall system and vendor dependencies. Compile on the board.

Once all five files pass and the script prints `R5A build OK`, continue to [Run and troubleshoot](run.md).
