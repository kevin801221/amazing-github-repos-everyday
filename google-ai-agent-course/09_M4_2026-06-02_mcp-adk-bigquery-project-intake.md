---
id: "09"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 2 輪"
source_type: "YouTube"
published_date: "2026-06-02"
title: "MCP + ADK + BigQuery 自動化接案"
original_title: "Automate project intake with multi-agent AI using MCP, Google ADK, Cloud Run, and BigQuery"
source_url: "https://www.youtube.com/watch?v=okx6dUzDPRY"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#09] MCP + ADK + BigQuery 自動化接案

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 2 輪 ｜ **來源**：YouTube（2026-06-02）

- **完整標題**：`Automate project intake with multi-agent AI using MCP, Google ADK, Cloud Run, and BigQuery`
- **來源類型與日期**：YouTube（`@googlecloudtech`，Kevin Blanco，2026-06-02）
- **原始連結**：[https://www.youtube.com/watch?v=okx6dUzDPRY](https://www.youtube.com/watch?v=okx6dUzDPRY)

**核心痛點與定位**：企業每天收到大量專案提案與基礎設施申請，人工逐一評估歷史風險與資源狀況極度耗時。本片展示如何將 **Google ADK、A2A、MCP、Cloud Run 與 BigQuery** 串成完整的端到端自動化接案多代理系統，讓每個新提案在數秒內自動附上風險分數、資源檢查與 Go／No-Go 建議。

**系統架構拆解**：

- **事件觸發與容器化**：將 **Asana Webhooks** 安全連接至多個獨立部署的 **Cloud Run** 容器（按請求計費、易於擴充）。
- **ADK 協調器與 A2A 並行分派**：使用 Google ADK 建立協調者 `LlmAgent`，透過 **A2A Protocol** 並行派發任務給多個專家子代理。
- **MCP 開放資料連接**：透過 **Model Context Protocol（MCP）** 讓代理直接查詢 **BigQuery** 歷史模式資料以及即時 Asana 工作圖譜（Work Graph），搭配 Application Default Credentials（ADC）確保雲端存取安全。

**教學／企業 Demo 切角**：絕佳的「綜合實戰展示」，一次把 M3（ADK）、M4（MCP + A2A）與 M5（Cloud Run + BigQuery）全部接起來，很適合作為課程後半段的專題參考架構。

**去重評估**：保留（互補）。相較於 #04 聚焦單一 A2A Proxy 呼叫細節，本片提供完整的跨 SaaS（Asana）多代理端到端應用案例。

**Podcast / 影片討論題**：
1. 在這個接案自動化系統裡，A2A 與 MCP 各自扮演什麼不可取代的角色？
2. 若公司未來把 Asana 換成 Jira 或 ServiceNow，採用 MCP 與 A2A 的架構能省下多少重寫成本？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
