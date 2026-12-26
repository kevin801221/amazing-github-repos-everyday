---
id: "03"
module: "M3"
module_name: "代理開發框架"
cycle: "第 1 輪"
source_type: "YouTube"
published_date: "2026-12-19"
title: "Google ADK 2.0 Graph Workflows 實戰"
original_title: "Google ADK 2.0 Graph Workflows: Sequential, Parallel, Conditional & Loop Patterns"
source_url: "https://www.youtube.com/watch?v=mo-BeSnVZX4"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#03] Google ADK 2.0 Graph Workflows 實戰

> **模組**：M3 代理開發框架 ｜ **輪次**：第 1 輪 ｜ **來源**：YouTube（2026-12-19）

- **完整標題**：`Google ADK 2.0 Graph Workflows: Sequential, Parallel, Conditional & Loop Patterns`
- **來源類型與日期**：YouTube（CampusX，`@campusx-official`，2026-12-19，完整長課約 1 小時 20 分）
- **原始連結**：[https://www.youtube.com/watch?v=mo-BeSnVZX4](https://www.youtube.com/watch?v=mo-BeSnVZX4)

**核心痛點與定位**：純粹依靠 LLM 自主決定商業邏輯流程時，常面臨三大問題：**執行不可靠、極難除錯、產生額外成本**。Google ADK 2.0 導入全新 **Graph Workflows（圖形工作流）引擎**，取代 ADK 1.0 的基礎流程類別，讓「語言任務」交給 LLM、「確定性商業邏輯」交給 Python 函式與明確邊界。

**核心元件與 5 大實作模式**：

- **六大核心元件**：`Workflow`、`Node`、`Edge`、`START`、`Router` 與 `Join Node`；並深入解析節點間資料傳遞（`node_input`）、狀態更新自動注入（State Updates）以及隱式／顯式事件回傳（`output`、`message`、`state`、`route`）。
- **5 個循序漸進實作練習**：
  1. 基礎循序管線（Sequential Math Pipeline）。
  2. 混合式循序工作流（Python 確定性函式 + LLM Agent 協作）。
  3. 條件分支路由（客服工單分類與分派 Router）。
  4. 並行工作流（Fan-Out 與 `JoinNode` Fan-In 彙整）。
  5. 迭代迴圈自我修正（Writer-Reviewer 迴圈）。

**教學／企業 Demo 切角**：適合當作 ADK 工程課的核心主幹，直接搭配退款審核或客服分派案例，示範「何時該用 Graph 控制流，而非把所有判斷丟進 System Prompt」。

**去重評估**：M3 核心程式碼架構來源，與 #08（官方 Repo 範本與外掛架構）及 #13（CLI 操作）分屬不同層次。

**Podcast / 影片討論題**：
1. 為什麼 ADK 2.0 要改採圖形工作流（Graph Workflows），而不是繼續堆疊越來越長的 Prompt 來控管多步驟任務？
2. 在實際專案中，應該怎麼畫分哪些節點用純 Python 函式寫死、哪些節點才交給 LLM？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
