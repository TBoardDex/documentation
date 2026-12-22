# R5A AI preview · 双路 AI 预览

[English](../../docs/main/projects/r5a-ai-preview/overview.md) · [中文教程](../../i18n/zh/docusaurus-plugin-content-docs/current/main/projects/r5a-ai-preview/overview.md)

Run on a trusted, isolated test LAN with the TBoard RK3588S Linux image. Read the build and run guides before starting. The sample runs with elevated privileges, uses one shared access code and does not implement production access controls. Do not expose port 8443 to the Internet. Do not commit generated keys, access codes or footage.

## Third-party assets / 第三方资源

Review the upstream terms before downloading or deploying. This folder contains no third-party weights, RKNN headers or sample recordings. The fetch script retrieves pinned files from the original publishers and checks SHA-256. Keep the same layout for offline installation.

- [RKNNAI RK3588 YOLOv8n](https://huggingface.co/RKNNAI/RK3588-CNN-yolov8n/tree/5d57505a54edb67997caef03a5273c61081ca6ed) — person detection, see upstream LICENSE.
- [Immich OpenAI CLIP ViT-B/32](https://huggingface.co/immich-app/ViT-B-32__openai/tree/a857c8de2c07bbcfa6646adfcf31b798845afa1e) — paired image/text encoders and tokenizer.
- [Rockchip RKNN Toolkit2](https://github.com/airockchip/rknn-toolkit2/tree/2c723177a94fac65cbc036d722907ddbc91980cf) — rknn_api.h. Use the board vendor's matching runtime and drivers.

请在下载和使用前阅读上述上游项目的许可条款。仅在隔离的可信测试网使用。示例需高权限运行，使用共享访问码，勿暴露到公网。不要提交生成的密钥、访问码或视频。
