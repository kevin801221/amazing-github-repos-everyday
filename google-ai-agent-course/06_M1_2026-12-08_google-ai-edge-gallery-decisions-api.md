---
id: "06"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 2 輪"
source_type: "Blog"
published_date: "2026-12-08"
title: "Google AI Edge Gallery 地端結構化決策"
original_title: "On-device structured decisions in Google AI Edge Gallery"
source_url: "https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#06] Google AI Edge Gallery 地端結構化決策

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 2 輪 ｜ **來源**：Blog（2026-12-08）

- **完整標題**：`On-device structured decisions in Google AI Edge Gallery`
- **來源類型與日期**：Google Developers Blog（Google AI Edge Team & Android ML Team，2026-12-08）
- **原始連結**：[https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)

**核心痛點與定位**：許多即時互動控制與裝置端合規檢查（例如遊戲操控、拍照前資格確認、敏感影像篩檢）如果都呼叫雲端 LLM 逐字生成 JSON，會面臨延遲過高、耗電、需要連網與隱私外洩風險。Google 推出 **單次前向傳播（Single-Pass）地端結構化決策模型**，直接對預定義選項給出校準後機率、連續分數與信心值，免除逐 Token 解碼成本。

**技術架構與量化表現**：

- **雙技術堆疊**：Android 平台採用 **ML Kit GenAI Decisions API（Alpha）**，透過 Android AICore 呼叫系統共用的 Gemini Nano（基於 Gemma 4），**APK 零額外模型體積增加**且支援 NPU／TPU 加速與 OTA 模型更新；跨平台（iOS、macOS、Windows、Linux、Web、Python、Flutter）則透過 **MediaPipe Decision Maker task**（底層 LiteRT）執行輕量 `.litertlm` 模型（如 EmbeddingGemma 2：270M 文字／440M 圖文／740M 影音、Gemma 4 E2B/E4B，以及 Laya、GLiNER2.5-Decide）。
- **三大決策原語與效能**：單次 `DecisionRequest` 可同時評估 `BooleanQuestion`、`ChoiceQuestion` 與 `ScoreQuestion`，零輸出 Token。官方數據指出單次評分比多 Token 文字生成 **快 3.8 倍至 5.5 倍**，且 **節省超過 50% 能耗**，並回傳 0 到 1 的校準信心分數（方便將低信心個案導流給雲端 Gemini Decisions API）。
- **三大實戰展示（Decision Lab）**：**AI Dino Run**（60 FPS 即時評分跳躍／蹲下／衝刺／等待）、**Photo Check**（本機端以自然語言規則即時檢驗證件照或收據清晰度與穩定度並自動拍照）、**Video Moment Finder**（在快取的 EmbeddingGemma 2 影片向量上以近零延遲排序動作片段）。
- **同場新增功能**：支援透過 Hugging Face 連結與 QR Code 直接在手機 App 試玩模型、iOS 27 以上支援 Apple Neural Engine（ANE）背景索引，以及在對話列輸入 `/` 快速呼叫本機 Agent Skills。

**教學／企業 Demo 切角**：適合用來對比「雲端大模型生成 JSON」與「地端決策模型做 Gatekeeper」的混合架構（Hybrid Edge-Cloud Routing），特別適合行動 App、零售掃碼與資安敏感的醫療／金融影像場景。

**去重評估**：保留（互補）。不同於 #01 的雲端協作 Agent，本篇切入「離線、低延遲、零雲端 Token 成本」的地端決策層。

**Podcast / 影片討論題**：
1. 如果 80% 的日常分類與閘門判斷都能在手機端 100ms 內完成、只有低信心案例才送雲端，這對企業 App 的雲端成本與隱私合規會帶來多大改變？
2. 為什麼「單次評分（Single-Pass Scoring）」比傳統的「請 LLM 輸出 JSON」在即時互動場景更可靠？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
