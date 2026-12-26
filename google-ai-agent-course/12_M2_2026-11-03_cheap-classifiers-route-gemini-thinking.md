---
id: "12"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 3 輪"
source_type: "Blog"
published_date: "2026-11-03"
title: "用輕量分類器路由 Gemini 與思考層級"
original_title: "Cost per task: Using cheap classifiers to route across Gemini models and thinking levels"
source_url: "https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#12] 用輕量分類器路由 Gemini 與思考層級

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 3 輪 ｜ **來源**：Blog（2026-11-03）

- **完整標題**：`Cost per task: Using cheap classifiers to route across Gemini models and thinking levels`
- **來源類型與日期**：Google Developers Blog（Sergio Villani，Technical Solutions Google Cloud AI，2026-11-03）
- **原始連結**：[https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/](https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/)

**核心痛點與定位**：雖然每百萬 Token 價格持續下降，但自主代理的總帳單卻不斷攀升。真正決定生產經濟效益的指標不再是 Token 單價，而是 **「每成功完成一項任務的成本（Cost per successful task）」**（包含重試、工具呼叫與內部 Thinking Token）。

**50 題 Coding-Agent 基準測試關鍵發現**：

- **Regex／長度啟發式路由會在新任務崩盤**：在 16 題開發集上，寫死的關鍵字與超過 35 字規則達 93.8% 一致率；但在 34 題未見過的新任務上 **暴跌 23.2 個百分點至 70.6%**（例如從 YAML 抓 port 因超過 35 字被誤判複雜，而精簡的 Python 可變預設參數陷阱卻被誤判簡單）。改用 **單一原子的是非題（Noul）** 詢問 TypeSafe Jev 分類器（「是否需要多步驟計算、模擬或邏輯推演？」），在未見測試集達成 **34/34（100%）**，整體達 **48/50（96.0%）**。
- **`maxOutputTokens` 不是思考預算旋鈕**：將 `gemini-3.8-flash` 的 `maxOutputTokens` 壓低到 300 並不能減少簡單任務的 Thinking Token 消耗，反而截斷了 7 題困難任務（6 題無答案、1 題錯誤）。正確做法是直接調整 **`thinkingLevel: "LOW"`**。
- **最佳路由組合**：測試中最強的單一無路由基準是 **Gemini 3.8 Flash（`LOW` 思考）**，答對全部 50 題。加上 Jev 路由後（簡單題先送 **Flash-Lite**，複雜題升級至 **Flash `LOW`**），同樣維持 **50/50（100%）正確率**，同時降低延遲與成本。
- **Routing 與 Context Caching 的拉鋸**：Context Caching 可省下 75%–90% 重送大型脈絡的費用，但快取綁定單一模型；若每輪都在 Flash-Lite 與 Flash 間切換會損失快取優勢。實務解法：**短小獨立任務（如 Log 解析、Schema 檢查）做路由；長脈絡對話維持單一模型**。此外也可考慮將開源權重模型 DiffusionGemma 透過 Cloud Run／GPU 自行部署為分類路由器。

**教學／企業 Demo 切角**：可做成「FinOps × AI 架構」的經典教材，直接打破開發者常見的兩個迷思——「調低 `maxOutputTokens` 能省錢」與「用 Regex 判斷 prompt 難易度」。

**去重評估**：保留（互補）。從「成本與模型路由」角度深度強化 M2 應用層設計，與 M5 的 Token 濫用偵測（#10）前後呼應。

**Podcast / 影片討論題**：
1. 為什麼在評估 AI Agent 成本時，「每成功任務成本」比「每百萬 Token 單價」重要得多？
2. 面對「模型路由省運算費」與「Context Caching 省脈絡費」的衝突，實務團隊該怎麼切分任務流？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
