---
title: "Two-camera AI preview on R5A"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/projects/r5a-ai-preview"
---

# Two-camera AI preview on R5A

Connect one or two IP cameras to an R5A and view live video in a LAN browser. Select **开启 AI** (Enable AI) to overlay person boxes, track IDs and a live count. The side panel shows clothing and accessories for the selected feed. All inference runs on the board.

![Video and inference pipeline](/img/r5a-ai-overview.svg)

*Video and inference pipeline · Illustration, not a capture. Replacement size 1200 × 675 px (16:9).*

## Equipment

| Item | Requirements |
|---|---|
| [TBoard R5A (RK3588S)](/tboard-r5a) | Suitable power supply, bootable Debian image and at least 2 GB free space |
| One or two IP cameras | H.264, RTSP over TCP on port 554. Tested with two Hikvision DS-2CD3T56WD-I3 units |
| Router or switch and Ethernet cables | Start on one LAN. Power cameras with a compatible supply or PoE equipment |
| Computer or phone | Browser access to the board. Dual preview was tested in Edge |
| Optional HDMI display | Tested at 1024 × 600, 59.85 Hz |

## Data flow

GStreamer pulls H.264 streams. MPP decodes the video and the pipeline scales it to 960 pixels wide while preserving the aspect ratio. With AI enabled, the NPU detects people. The application matches overlapping boxes across frames and uses CLIP to estimate clothing and accessories. The browser receives JPEG frames with matching annotations. HDMI can retain the last selected feed independently.

Track IDs are local to a stream and may change during occlusion or crossing. Attributes are predictions from a fixed vocabulary. The count describes the current frame. This sample has no cumulative passenger counter, video archive or public integration API.

## Reproduction path

1. [Connect hardware, prepare models and compile](build.md). Look for `R5A build OK`.
2. [Start the service, add cameras and troubleshoot](run.md). Start with one camera.
3. Check that both feeds update before enabling AI and HDMI. This isolates video, inference and display issues.
