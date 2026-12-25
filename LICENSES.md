# 第三方来源和许可

各组件的版权及许可归其权利人所有。以下列出安装包使用的第三方内容，Jarvis 自有部分保留权利。Android 打包时会清理 MediaPipe、ONNX Runtime 和 sherpa-onnx 原生库中记录的构建机器路径。

- **openWakeWord v0.5.1**，David Scripka。“嘿 Jarvis”唤醒使用 `mel.onnx`、`embed.onnx`、`hey.onnx`。文件仅重命名，内容未修改。模型按 **CC BY-NC-SA 4.0 许可，仅限非商业使用**。分享时保留署名和许可说明，改编后分享须沿用同一许可。[openWakeWord](https://github.com/dscripka/openWakeWord) · [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- **sherpa-onnx-kws-zipformer-wenetspeech-3.3M-2024-01-01**，中文关键词模型，含 `encoder.onnx`、`decoder.onnx`、`joiner.onnx` 和 `tokens.txt`。随包包含 **sherpa-onnx 运行时 2.0.4**，按 Apache License 2.0 许可。[模型及项目来源](https://github.com/k2-fsa/sherpa-onnx) · [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **ONNX Runtime**，Copyright (c) Microsoft Corporation，按 MIT License 许可。[项目及许可](https://github.com/microsoft/onnxruntime/blob/main/LICENSE)
- **中国地名表**，用 GeoNames 数据整理为 `places.txt`，按 CC BY 4.0 许可。[GeoNames 数据](https://download.geonames.org/export/dump/) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **天气数据**由 Open-Meteo 提供，按 CC BY 4.0 授权。[Open-Meteo 数据说明](https://open-meteo.com/en/docs)
- **B612 字体**，Copyright 2012 The B612 Project Authors，按 SIL Open Font License 1.1 许可。字体许可全文随 APK 提供。[B612](https://github.com/polarsys/b612) · [SIL OFL 1.1](https://openfontlicense.org/open-font-license-official-text/)
- **AndroidX 与 Jetpack Compose**，按 Apache License 2.0 许可。[AndroidX](https://github.com/androidx/androidx) · [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **MediaPipe Tasks Vision**，按 Apache License 2.0 许可。[MediaPipe](https://github.com/google-ai-edge/mediapipe) · [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **WebRTC**，使用 webrtc-sdk 的 Android 构建。WebRTC 源码按 BSD 许可，附带组件沿用各自的许可。[webrtc-sdk](https://github.com/webrtc-sdk/webrtc) · [WebRTC 许可](https://webrtc.googlesource.com/src/+/refs/heads/main/LICENSE)
