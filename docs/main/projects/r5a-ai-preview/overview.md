---
title: "Two-camera AI preview on R5A"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/projects/r5a-ai-preview"
---

# Two-camera AI preview on R5A

Connect one or two IP cameras to an R5A and view live video in a LAN browser. Select **开启 AI** (Enable AI) to overlay person boxes, track IDs and a live count. The side panel shows clothing and accessories for the selected feed. All inference runs on the board.

## Use case: bus entrance and aisle

![Camera coverage at the entrance and along the bus aisle](/img/r5a-ai-bus.png)

At a stop, staff can check whether passengers are still boarding and see how crowded the aisle is. Adjust both cameras while the bus is parked.

| Channel | Aim | Check during setup |
|---|---|---|
| CH 01 · Entrance | Look down from above the door toward the steps and boarding area | Does the box follow a person through the doorway? |
| CH 02 · Interior | Look along the aisle, keeping poles and partitions out of the way | Are nearby standing passengers and distant seated passengers marked separately? |

Enable AI independently on each channel. Select the entrance view and click **Sync to HDMI** to show it on the local display. The views can overlap, so adding the two counts will not give the total number of passengers.

![Video and inference pipeline](/img/r5a-ai-overview.svg)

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

1. [Connect the hardware and check prerequisites](build.md). Choose either the offline kit or the source build.
2. [Retrieve the access code and add cameras](run.md). Start with one camera.
3. Check motion in both feeds before enabling AI and HDMI.

[Source repository](https://github.com/TBoardDex/r5a-ai-preview) · [v1.0.0 release](https://github.com/TBoardDex/r5a-ai-preview/releases/tag/v1.0.0)
