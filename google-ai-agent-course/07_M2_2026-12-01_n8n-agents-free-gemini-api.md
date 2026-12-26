---
id: "07"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 2 輪"
source_type: "YouTube"
published_date: "2026-12-01"
title: "n8n Agents 搭配免費 Gemini API 避坑"
original_title: "n8n Agents Tutorial: Free Setup With Gemini (2026)"
source_url: "https://www.youtube.com/watch?v=66L0WM9-hY4"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#07] n8n Agents 搭配免費 Gemini API 避坑

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 2 輪 ｜ **來源**：YouTube（2026-12-01）

- **完整標題**：`n8n Agents Tutorial: Free Setup With Gemini (2026)`
- **來源類型與日期**：YouTube（`@BuildThenBreak`，2026-12-01，實測環境 n8n 2.49.8 Docker Self-Hosted）
- **原始連結**：[https://www.youtube.com/watch?v=66L0WM9-hY4](https://www.youtube.com/watch?v=66L0WM9-hY4)（延伸討論串：[n8n Community Thread](https://community.n8n.io/t/n8n-agents-preview-on-a-free-gemini-key-7-places-it-stopped-me-and-the-fix-for-each/333041)）

**核心痛點與定位**：n8n 新推出的 **Agents（Preview）專區** 不同於傳統節點式的 AI Agent node，可整合工作流作為工具、掛載 Skills 並提供 API／排程與 Slack／Telegram／Teams 等通道。但實務上用免費 Gemini API Key（Gemini 3.5 Flash Lite）自架測試時，有許多容易卡關的細節。

**實作流程與 7 個常見卡關避坑清單**：

- **範例場景**：打造能評估潛在客戶、呼叫報價計算工作流（以頁面數與是否支援線上訂購計算測試報價）、依據 Skill 撰寫提案信件並支援排程與 API 回覆的 Agent。
- **7 個必避踩坑**：(1) n8n 可能自動選到舊的無效憑證，需在 Model → Google 手動確認 Key；(2) **工具工作流必須以「When Executed by Another Workflow」觸發器開頭**，否則不會出現在清單；(3) 網頁搜尋預設關閉（需另設 Brave Search 或 SearXNG 憑證）；(4) **跨會話記憶需要 OpenAI Embedding 憑證**（目前測試畫面無 Gemini 選項，僅單次對話內記憶可用 Gemini）；(5) Docker 內顯示埠號為 5678，外部呼叫須改用主機映射埠號（如 5682）；(6) 未 Publish 前測試聊天可用，但 API 與排程不會啟動；(7) **必須先發布工具工作流，才能發布 Agent**。
- **Token 耗用實測參考**：作者自測單次排程約 2,900 tokens、API 呼叫約 5,900 tokens、測試對話約 27,000 tokens（實際額度依 Google 免費層級變動）。

**教學／企業 Demo 切角**：非常適合給非工程學員或低程式碼團隊當作「n8n + Gemini 避坑檢核表」，尤其「跨會話記憶限制」與「先發布工具再發布 Agent」能省下大量課堂除錯時間。

**去重評估**：保留（互補）。相較於 #02 的純 Google AI Studio 生態，本篇補足開源自架低程式碼平台串接免費 Gemini API 的實戰細節。

**Podcast / 影片討論題**：
1. 為什麼在低程式碼平台上，作者反而建議把「計算報價」抽成獨立確定性工作流，而不是交給 LLM 自己心算？
2. 面對「跨會話記憶仍綁定特定 Embedding 供應商」的現實，導入混合模型架構時該如何評估資料流與合規？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
