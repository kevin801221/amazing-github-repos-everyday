---
id: "19"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 4 輪"
source_type: "YouTube"
published_date: "2026-11-02"
title: "當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）"
original_title: "Building Interoperable Agents: When A2A meets MCP - Luiz Carneiro | DevFest Venezia 2026"
source_url: "https://www.youtube.com/watch?v=9koM2YAJGIw"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#19] 當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 4 輪 ｜ **來源**：YouTube（2026-11-02）

- **完整標題**：`Building Interoperable Agents: When A2A meets MCP - Luiz Carneiro | DevFest Venezia 2026`
- **來源類型與日期**：YouTube（`GDG Venezia`，2026-11-02，片長約 45 分鐘，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=9koM2YAJGIw](https://www.youtube.com/watch?v=9koM2YAJGIw)
- **講者與開源倉庫**：Luiz Carneiro（PhD, GDE Cloud & AI；[github.com/carneiroDotDev/ducktAIpe](https://github.com/carneiroDotDev/ducktAIpe)）

**核心痛點與定位**：本場 DevFest Venezia 2026 實戰議程以「腳踏車爆胎＋摔破手機螢幕」的真實需求打造開源多代理維修助理 **ducktAIpe**（5 隻獨立 Agent＋1 個共用 MCP Server＋前端，共 7 個 Docker 容器部署於 Cloud Run）。核心重點在於示範如何全數採用 **Apache 2.0 開源標準（Google ADK、MCP、A2A）**，在多代理架構中劃清「確定性程式碼」與「非確定性 LLM 推論」的邊界。

**架構拆解與實戰重點**：

- **Gatekeeper 守門代理與 `output_schema`**：第一關先由 Gatekeeper 判斷需求是否可維修（例如輸入「請修好我的婚姻」會直接擋下，避免浪費後續代理資源），透過 ADK `Agent` 的 `output_schema` 強制輸出結構化 JSON，並清楚區分給外部代理閱讀的 `description` 與控制自身行為的 `instruction`。
- **MCP 保持「100% 確定性」，避開 `Agent as a Tool` 反模式**：只有部分代理（Researcher、Content Creator）透過 `MCPToolset` 接上 FastMCP 實作的 MCP Server（例如 `find_youtube_video`）。講者強調：**不要在 MCP Tool 裡面再包一層 LLM 呼叫（Agent as a Tool）**，因為 MCP 層應當作系統的確定性邊界——維持傳統單元／整合測試覆蓋率，並將 API Key 等機密完全隔離在 MCP Server 內部。
- **A2A Agent Card 與 Lifecycle Callback**：講者以「XML vs. JSON」比喻 IBM 的 ACP 整併進 JSON 為核心的 A2A 協定（兩者與 MCP 皆已捐贈 Linux Foundation）。每個遠端代理只透過 Agent Card URL 揭露必要能力而不暴露內部實作，並可在呼叫端掛上 `after_callback` 等生命週期回呼函式，針對不完全信任的外部代理回應進行驗證與稽核。
- **Orchestrator 控管執行順序**：即使每個代理都能獨立透過 A2A 互通，仍由 Orchestrator 明確安排順序（Gatekeeper → Researcher → Content Creator），避免在未通過可行性判斷前就先生成整份維修教學。

**教學／企業 Demo 切角**：非常適合用在企業架構課中，以「`Agent as a Tool` vs. `MCP + A2A` 分層」為主軸，並直接搭配開源 `docker-compose` 專案讓學員本地端跑起來。

**去重評估**：保留（互補）。既有 M4 教材涵蓋企業受管 A2A Proxy（#04）、BigQuery/Asana 接案自動化（#09）與 ARD/AI Catalog 探索標準（#14）；本片以 **完整開源 7 容器實戰案例** 深度剖析「確定性 MCP 邊界」與「反對 Agent as a Tool」的軟體工程觀點，並附 A2A `after_callback` 實務設計，與前三篇明顯互補。

**Podcast / 影片討論題**：
1. 講者把「MCP 維持 100% 確定性、把 LLM 溝通交給 A2A」當作工程鐵律；在實務專案中，什麼情況下大家還是忍不住用 `Agent as a Tool`？代價是什麼？
2. 用「XML vs. JSON」來比喻早期 ACP 與 A2A 的整併，你覺得現在的企業多代理協定是否已經走到 JSON 統一的階段了？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
