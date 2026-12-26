---
id: "15"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 3 輪"
source_type: "YouTube"
published_date: "2026-11-29"
title: "Gemini Enterprise Agent Platform 全景"
original_title: "Gemini Enterprise Agent Platform Tour: Build, Scale, Govern, Optimize"
source_url: "https://www.youtube.com/watch?v=mb3SLPZxRcE"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#15] Gemini Enterprise Agent Platform 全景

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 3 輪 ｜ **來源**：YouTube（2026-11-29）

- **完整標題**：`Gemini Enterprise Agent Platform Tour: Build, Scale, Govern, Optimize | Agentic Architect 2`
- **來源類型與日期**：YouTube（`@genai-guru`，2026-11-29，片長約 12 分 20 秒，公開可存取）
- **原始連結**：[https://www.youtube.com/watch?v=mb3SLPZxRcE](https://www.youtube.com/watch?v=mb3SLPZxRcE)

**核心痛點與定位**：Google Cloud 在 2026 年 4 月 22 日宣布推出 **Gemini Enterprise Agent Platform**（官方定位為 Vertex AI 的演進版，支援超過 200 個基礎模型）。本片以四大官方支柱為框架，一次整理最新更名對照與單一企業 Agent 的完整生命週期。

**四大官方支柱全景圖**：

- **Build（建置）**：Agent Development Kit（ADK）、Agent Studio、Agent Garden、Model Garden、RAG Engine、Vector Search、CodeMender 與 Managed Agents API。
- **Scale（擴展與部署）**：**Agent Runtime**（原 Vertex AI Agent Engine；API 資源名稱仍為 `ReasoningEngine`）、Sessions（短期單次會話）、Memory Bank（跨會話長期記憶）與 Code Execution。
- **Govern（治理）**：Agent Registry、Agent Identity、Agent Gateway、Model Armor 與官方治理政策。
- **Optimize（最佳化）**：評估（Evaluation）、模擬（Simulation）、可觀測性（Observability）與 Prompt 最佳化。

**教學／企業 Demo 切角**：適合作為 M5 甚至整門課程的「總複習地圖」，將前面分散在各章的工具（ADK、A2A、Registry、Identity、Gateway、Observability）全部放回同一個官方四宮格中。

**去重評估**：保留（架構互補）。與 #05（Cloud Run 容器化部署）及 #10（異常偵測）重疊度低，補足託管平台全景與最新官方命名體系。

**Podcast / 影片討論題**：
1. 為什麼 Google 把「Govern（Identity／Registry／Gateway／Model Armor）」獨立成支柱，而不是當成部署後的選配外掛？
2. 設計長週期企業助理時，團隊該怎麼判斷哪些狀態放進短期 Sessions、哪些才寫入 Memory Bank？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
