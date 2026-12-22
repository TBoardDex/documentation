---
title: "运行与排障"
sidebar_label: "运行与排障"
sidebar_position: 3
slug: "/projects/r5a-ai-preview/run"
---

# 运行与排障

## 1. 生成访问码并启动

在[编译完成](build.md)后，用板卡实际 IPv4 替换示例地址。只在隔离的可信测试网使用。进程以高权限运行，访问码由管理员共享，禁止将端口映射到公网。

```bash
cd /opt/r5a-guide/examples/r5a-ai-preview
sh setup.sh 192.168.1.50
cat live/access
systemd-run --unit=r5a-preview --collect -p WorkingDirectory="$PWD/live" \
  -p KillMode=control-group -p LimitCORE=0 /usr/bin/python3 panel.py
systemctl is-active r5a-preview
```

`setup.sh` 在 `live/` 创建 `key.pem`、`cert.pem` 和 `access`，已有文件不会被覆盖。记下证书 SHA-256 指纹，单独保管访问码。服务启动后不需要保持 SSH 连接。本例不配置开机自启。

登录框和预览页右上角都可以切换「中文 / English」。浏览器会记住选择。也可以在地址末尾加 `#lang=zh` 或 `#lang=en`，直接打开指定语言。

## 2. 在浏览器接入第一路

1. 打开 `https://192.168.1.50:8443/`。浏览器可能提示自签名证书。对照板端指纹和地址，确认后再信任该设备并输入访问码。
2. 点击「接入摄像头」，等待约两秒。勾选可信设备，输入摄像头账号和密码。没有发现时手填 IPv4。设备应已激活且与板卡同网段。
3. 在「取流设置」检查路径。海康主码流通常使用 `/Streaming/Channels/101`。输入路径即可，账号密码填写在独立字段。当前仅支持 H.264、TCP、554 端口。
4. 点击「连接并预览」，等到 `1 / 1 在线`，移动物体确认画面在更新。先不要打开 AI。

![车门和车厢双路预览，右侧为选中通道的人物属性](/img/r5a-ai-run-zh.png)

## 3. 双路、标注和 HDMI

- 重复接入步骤添加另一台摄像头。看到 `2 / 2 在线` 且左右画面都在更新才算双路成功。两台账号不同请分开添加。
- 点击任一路「开启 AI」，让一名测试人员走入画面。检查框、编号、人数和右栏的上装、下装、款式、背包、眼镜、帽子与口罩。点击另一画面切换右栏。
- 顶栏显示整板 CPU、NPU、硬解和内存。NPU 和硬解取各自核心的平均值。点击展开各核心、最高温度和最近 60 次采样趋势。
- 要使用 HDMI，先在板端登录 Wayland 桌面，确认 `test -S /run/user/1000/wayland-0 && echo OK`。选择一路并点击「同步到 HDMI」。切换通道或标注会更新现场屏幕。关闭浏览器后，板端保持最后一路直播。新页面需再次同步才能接管。

## 4. 诊断和停止

```bash
ip -br -4 addr
ss -ltn | grep 8443
ss -tn | grep ':554'
journalctl -u r5a-preview -n 30 --no-pager
cat /proc/mpp_service/sessions-summary
cat /sys/kernel/debug/rknpu/load
```

| 现象 | 处理 |
|---|---|
| 发现两台，仅一路在线 | 发现与取流是两个步骤。检查失败通道的 IP、账号、路径、编码及 RTSP 权限。首次连接失败后移除该路再添加，保留正常通道。 |
| 能 ping 通，视频不动 | 先检查 554 端口会话和服务日志。确认摄像头主码流为 H.264，必要时用已设为 H.264 的子码流路径 `/Streaming/Channels/102` 验证。 |
| 模型初始化失败 | 回示例根目录执行 `sha256sum -c assets.sha256`，核对 5 项和 RKNN 运行库。即使只看原始画面，当前程序也会预加载模型。 |
| 更换 IP 后证书不匹配 | 停止服务，备份并移走 `live/key.pem` 和 `live/cert.pem`，保留 `access`，用新地址重做第 1 步。 |
| 网页正常，HDMI 无画面 | 检查桌面用户 UID 和 Wayland 套接字。其他会话需调整 `live/panel.py` 的 `XDG_RUNTIME_DIR` 和 `WAYLAND_DISPLAY`，重启后再同步。 |

停止示例使用 `systemctl stop r5a-preview`。连接参数仅在内存中，重启后需重新添加摄像头。如果运行前 MPP 采样间隔为 0 且没有其他监控任务，结束后可执行 `echo 0 > /proc/mpp_service/load_interval` 恢复。

**验证范围**：两台实物摄像头同时显示过两路 960 × 576 的网页视频。另用多人测试视频验证标注与属性侧栏。网页预览分辨率和 HDMI 输出分辨率各自独立。
