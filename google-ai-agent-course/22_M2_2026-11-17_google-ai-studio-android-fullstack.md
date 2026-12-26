---
id: "22"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 5 輪"
source_type: "Blog"
published_date: "2026-11-17"
title: "Google AI Studio 建置全端原生 Android App"
original_title: "Build full-stack Android apps with Gemini in Google AI Studio"
source_url: "https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#22] Google AI Studio 建置全端原生 Android App

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 5 輪 ｜ **來源**：Blog（2026-11-17）

- **完整標題**：`Build full-stack Android apps with Gemini in Google AI Studio`
- **來源類型與日期**：Google Developers Blog（Mike Taylor-Cai，Product Manager Google AI Studio，2026-11-17）
- **原始連結**：[https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/](https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/)

**核心痛點與定位**：過去 AI Studio 產出的 Android App 僅支援本地 Session 暫存，若要上線實機還得接 USB 除錯、管理簽章 keystore 與後端 API Key。本次更新結合 **Gemini 4 Carbon 與 Hydrogen**，讓單一 Prompt 即可生成含 Cloud Firestore、Google Sign-In 與 AI 功能的原生 Kotlin 全端 App，並直接簽署 `.aab` 推送到個人 Google Play 資料庫下載安裝。

**關鍵新功能與架構亮點**：

- **全端 Firebase 自動佈建與防外洩**：AI Studio Build Agent 會主動偵測持久化、登入與 AI 需求，經確認後自動建立 **Cloud Firestore**（含 Security Rules 與離線快取同步）、**Firebase Auth（Google Sign-In）** 以及 **Firebase AI Logic + App Check（Google Fraud Defense，原 reCAPTCHA Enterprise）**——徹底避免把 Gemini API Key 寫死在 APK 裡。
- **1200p HD 即時音訊模擬器**：瀏覽器內建模擬器啟動更快，支援 **1200p HD 畫質**檢查 Jetpack Compose 間距與動畫，並支援**即時音訊輸出**，可直接測試 Gemini Live API 語音伴侶或 TTS 教練類 App。
- **一鍵截圖餵給 Agent（Screenshot to Agent）**：看到畫面排版歪斜或對比不足，直接點擊工具列截圖附進 Prompt，讓 Gemini 帶著視覺脈絡精準修改 Kotlin UI 程式碼；同時支援自訂字型自動下載設定。
- **底層整合 Android CLI 與免線 Play 發佈**：Build Agent 底層呼叫官方 **Android CLI** 建立專案結構、查詢最新文件並執行 Gradle 建置；發佈時由 AI Studio 背景建置與簽署 `.aab`，幾下點擊即可從個人 Google Play 裝到手機。

**教學／企業 Demo 切角**：適合用來向非行動開發背景的產品經理或顧問示範「**從一句話 → 視覺截圖除錯 → Firebase 安全上雲 → 手機裝 App**」的 10 分鐘 Vibe Coding 全端閉環，並強調 App Check 的安全底線。

**去重評估**：保留（互補）。既有 M2 四篇涵蓋 Web Cloud Run App 與 Firestore Viewer（#02）、n8n 工作流（#07）、輕量分類器路由（#12）與 Web 新手教學（#17）；本篇首度切入 **原生 Kotlin Android 全端 App、1200p 音訊模擬器與直發 Google Play**，與既有教材完全互補。

**Podcast / 影片討論題**：
1. 當 PM 用一句話就能在 AI Studio 做出可登入、可存雲端資料庫、還能直裝手機的原生 App，傳統「Prototype vs. 正式開發」的界線該怎麼重新劃分？
2. 把 API Key 藏在 APK 裡一直是 Vibe Coding 上線的最大資安雷區；Firebase AI Logic 搭配 App Check 成為預設生成架構，代表什麼樣的平台演進？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
