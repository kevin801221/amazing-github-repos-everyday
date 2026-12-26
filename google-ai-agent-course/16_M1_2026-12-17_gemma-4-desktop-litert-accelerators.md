---
id: "16"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-12-17"
title: "LiteRT 桌面端三大硬體加速器實測"
original_title: "Run Gemma 4 faster on desktop with new LiteRT accelerators"
source_url: "https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#16] LiteRT 桌面端三大硬體加速器實測

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-12-17）

- **完整標題**：`Run Gemma 4 faster on desktop with new LiteRT accelerators`
- **來源類型與日期**：Google Developers Blog（Marissa Ikonomidis、Jingjiang Li、Matt Kreileder，2026-12-17；LinkedIn 公開搜尋無結果遞補）
- **原始連結**：[https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)

**核心痛點與定位**：筆電與桌機跑本機 LLM／AI Agent 雖可省雲端費用並保護敏感程式碼，但長脈絡推論常面臨首字延遲高、耗電快與搶佔 GPU 資源。LiteRT 新增三大硬體後端，透過同一套 API 免改碼即可啟用加速。

**三大桌面加速器與實測基準**：

- **NVIDIA TensorRT RTX（Windows／Linux，Gemma 4 26B-A4B）**：RTX 5080（16 GB VRAM）64k context 測試下，prefill 達 **7,157 tokens/s（較 `llama.cpp v1.1.1` 快 1.6 倍，TTFT 15.1s → 9.0s）**，decode 達 **159.8 tokens/s（快 1.4 倍，+48%）**；最高支援 **256k context**（需 >= 20 GiB 可用主機記憶體），並已整合為 **Antigravity SDK** 離線後端。
- **Apple Core AI（Neural Engine，MacBook Pro M4 Pro 48GB，Gemma 4 E2B）**：16k-token（約 24 頁）摘要比 Metal GPU **快 1.5 倍** 且 **SoC 功耗降低 13.2 倍**；搭配離線會議助理 **Foresight** 展示。
- **Intel OpenVINO™ toolkit（Core Ultra 9 386H Series 3 NPU，Gemma 4 12B）**：32,640-token 測試達 332.5 tokens/s prefill、11.8 tokens/s decode，**decode 較 iGPU 快約 1.30 倍、每 token 能耗約減半**；搭配 Windows 版離線語音改寫應用 **Eloquent**。

**教學／企業 Demo 切角**：用來說明「把常駐摘要／聽寫卸載至 NPU、大型寫碼迴圈交給 RTX GPU、最重度推理才送雲端」的終端混合架構。

**去重評估**：保留（互補）。與 #06（手機／跨平台單次決策 API）互補，補足桌面端完整模型硬體加速數據。

**Podcast / 影片討論題**：
1. 當 26B 模型能在消費級 RTX 筆電跑到 159 tokens/s 與 256k context 時，機密程式碼全離線開發是否已過臨界點？
2. 為什麼在筆電日常情境中，「省電 13.2 倍」與「騰出 GPU 開視訊會議」比單純最高吞吐量更有感？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
