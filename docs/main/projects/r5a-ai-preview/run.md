---
title: "Run and troubleshoot"
sidebar_label: "Run and troubleshoot"
sidebar_position: 3
slug: "/projects/r5a-ai-preview/run"
---

# Run and troubleshoot

## 1. Generate credentials and start

After the [build](build.md), replace the example IP with the actual board IPv4 address. Use an isolated, trusted test LAN. This privileged sample uses a shared access code. Keep the port off the public Internet.

```bash
cd /opt/r5a-guide/examples/r5a-ai-preview
sh setup.sh 192.168.1.50
cat live/access
systemd-run --unit=r5a-preview --collect -p WorkingDirectory="$PWD/live" \
  -p KillMode=control-group -p LimitCORE=0 /usr/bin/python3 panel.py
systemctl is-active r5a-preview
```

`setup.sh` creates `key.pem`, `cert.pem` and `access` under `live/` and preserves existing files. Record the certificate SHA-256 fingerprint and protect the access code. The service survives SSH disconnects. It does not start at boot.

Switch between **English** and **中文** in the login dialog or the top-right corner of the preview. The browser remembers your choice. Append `#lang=en` or `#lang=zh` to the board URL to open a specific language.

## 2. Connect the first feed

1. Open `https://192.168.1.50:8443/`. The browser may flag the self-signed certificate. Verify the fingerprint and address against the board before trusting it and entering the access code.
2. Click **Add camera**. Allow about two seconds for discovery. Select a trusted unit and enter its camera credentials. If missing, enter its IPv4 address manually. Activate the camera first and use the same subnet as the board.
3. Check **Stream settings**. The typical Hikvision main stream path is `/Streaming/Channels/101`. Enter only the path and use the separate credential fields. This version supports H.264 over TCP on port 554.
4. Click **Connect and preview**. Wait for `1 / 1 online` and verify motion before enabling AI.

![Entrance and aisle feeds with attributes for the selected channel](/img/r5a-ai-run-en.png)

## 3. Dual view, overlays and HDMI

- Add the second camera. Confirm `2 / 2 online` and motion in both panes. Add cameras separately if credentials differ.
- Click **Enable AI** on one channel. Have a test participant enter the view. Check boxes, IDs, count and the side panel for upper and lower garment colors, style, backpack, glasses, hat and mask. Select the other pane to switch the panel.
- The header reports board CPU, NPU, decoder and memory load. NPU and decoder values are averages across their respective cores. Expand for per-core readings, highest temperature and the last 60 samples.
- For HDMI, log into the Wayland desktop and check `test -S /run/user/1000/wayland-0 && echo OK`. Select a feed and click **Sync to HDMI**. Channel and overlay changes follow that page. Closing the browser leaves the last feed live. Sync again from a new page to take control.

## 4. Diagnose and stop

```bash
ip -br -4 addr
ss -ltn | grep 8443
ss -tn | grep ':554'
journalctl -u r5a-preview -n 30 --no-pager
cat /proc/mpp_service/sessions-summary
cat /sys/kernel/debug/rknpu/load
```

| Symptom | Action |
|---|---|
| Two discovered, one online | Discovery and streaming are separate. Check IP, credentials, path, codec and RTSP permissions. Remove and re-add only the failed channel after a failed first connection. |
| Ping works but no video | Check port 554 sessions and service logs. Select H.264 on the main stream or test an H.264 substream at `/Streaming/Channels/102`. |
| Model initialization fails | Run `sha256sum -c assets.sha256` at the example root and verify the runtime. The application preloads models even for raw preview. |
| Certificate mismatch after IP change | Stop the service, move `live/key.pem` and `live/cert.pem` to a secure backup, keep `access` and repeat step 1 with the new address. |
| Web works but HDMI is blank | Check desktop UID and Wayland socket. For a different session adjust `XDG_RUNTIME_DIR` and `WAYLAND_DISPLAY` in `live/panel.py`, restart and sync again. |

Stop with `systemctl stop r5a-preview`. Camera settings live in memory. Add cameras again after restarting. If MPP sampling was initially disabled and no other monitor uses it, restore it with `echo 0 > /proc/mpp_service/load_interval` after stopping.

**Verification** — Two physical cameras delivered concurrent 960 × 576 web previews. A separate multi-person test clip exercised overlays and attribute cards. HDMI resolution is independent of browser preview resolution.
