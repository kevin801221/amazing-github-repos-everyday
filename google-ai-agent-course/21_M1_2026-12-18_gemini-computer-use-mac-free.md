---
id: "21"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 5 輪"
source_type: "YouTube"
published_date: "2026-12-18"
title: "Gemini Computer Use on Mac 免費實測"
original_title: "Gemini Computer Use on Mac Is FREE: Setup + Real Test"
source_url: "https://www.youtube.com/watch?v=IweAbtLMtGc"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#21] Gemini Computer Use on Mac 免費實測

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 5 輪 ｜ **來源**：YouTube（2026-12-18）

- **完整標題**：`Gemini Computer Use on Mac Is FREE: Setup + Real Test`
- **來源類型與日期**：YouTube（`Sumit Paul`，2026-12-18，片長約 3 分 21 秒，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=IweAbtLMtGc](https://www.youtube.com/watch?v=IweAbtLMtGc)
- **官方參考**：[Gemini Release Notes](https://gemini.google/release-notes/) ｜ [Gemini Desktop](https://gemini.google/desktop)

**核心痛點與定位**：2026-12-15 Google 將 Mac 版 **Gemini Computer Use** 開放給美國、印度、日本、韓國的免費個人帳號（須年滿 18 歲、Apple Silicon M1+ 與 macOS Sequoia 15+，目前尚未支援企業／學校帳號與台灣）。本片以 3 分多鐘完整實測「讀取 PDF 規格書 → 自動填寫 Safari 網頁表單 → 發布前停下來請使用者確認」，示範不搶滑鼠的虛擬螢幕代理體驗。

**設定與實測重點**：

- **兩項系統權限與 `Task` 啟動**：在 Gemini Mac App（`⌘,` → `Computer use`）開啟「Allow Gemini to work with your Mac」，授權「輔助使用（Accessibility）」與「螢幕與系統音訊錄製」；開新對話後點選 `Task`，輸入 `@Computer use` 即可派工。
- **虛擬螢幕（Virtual Display）隔離操作**：執行期間 Gemini 會建立虛擬螢幕在背景操作 Safari，**不會搶走使用者原本的螢幕與滑鼠游標**；聊天視窗提供即時畫面預覽、`Take control` 接手鈕與一鍵停止鈕。
- **三層授權關卡**：依序請求 (1) 搜尋檔案與資料夾名稱 → (2) 存取目標資料夾 → (3) App 存取權（`Don't allow` / `Allow once` / `Always allow`）。實測填完約 10 個欄位耗時約 **80 秒**，並在點擊 Publish 前主動停下來等待確認。
- **免費額度與誠實風險提醒**：官方未公開免費版精確次數，須在 `Settings → Usage limits` 查看即時與每週用量（講者實測前顯示 3% 與 7%）。官方同時提醒：**螢幕上的不可信內容可能挾持代理（Prompt Injection）**，且代理可觸及 Mac App 內已登入的帳號，建議優先選擇 `Allow once` 並在發布前逐欄覆核。

**教學／企業 Demo 切角**：適合用來讓學員 3 分鐘看懂「**AI 負責打字填表、人類保留最後一顆 Publish 按鈕**」的電腦操作代理範式，並順帶講解 `Virtual Display` 與 `Allow once` 資安設計。

**去重評估**：保留（互補）。既有 M1 教材涵蓋雲端 Workspace 跨終端（#01）、手機端邊緣推論（#06）、Antigravity 手機 App（#11）與桌面 LiteRT 加速（#16）；本片首度聚焦 **Gemini Desktop 原生 Mac Computer Use（虛擬螢幕 + 三層授權）**，無語意重疊。

**Podcast / 影片討論題**：
1. 比起直接搶走滑鼠的 RPA，Gemini 在背景開一個 `Virtual Display` 讓使用者同步繼續工作，對桌面代理的採用率有多大幫助？
2. 面對「螢幕上的不可信內容可能誘導代理操作已登入帳號」的風險，你會給團隊哪一條最簡單的權限守則？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
