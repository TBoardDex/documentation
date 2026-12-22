---
title: "Projects"
sidebar_label: "Overview"
sidebar_position: 1
slug: "/projects"
---

# Projects

[Two-camera AI preview on R5A](r5a-ai-preview/overview.md)

Connect two IP cameras, view live video, person overlays and hardware load in a browser, and mirror one channel to HDMI.

## How a project is documented

One subdirectory per project under `projects/<project-name>/` (lower case):

| Page | Contents |
|---|---|
| `overview.md` | Goal, bill of materials, system block diagram |
| `build.md` | Step-by-step wiring, image flashing and configuration |
| `run.md` | Deploy the application, expected output, troubleshooting |

Start from the board's [Quick Start](/quick-start) before following a project,
and keep the project pages linked to the interfaces they use.

## Related pages

- [Boards](/tboard-r5a) — choose the right board.
- [Common](/common) — platform-level interface usage.
- [Downloads](/downloads) — images, SDK and design files.
