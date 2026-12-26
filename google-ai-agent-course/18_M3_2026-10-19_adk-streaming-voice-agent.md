---
id: "18"
module: "M3"
module_name: "代理開發框架"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-10-19"
title: "ADK 串流工具與非阻塞語音代理"
original_title: "Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK"
source_url: "https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#18] ADK 串流工具與非阻塞語音代理

> **模組**：M3 代理開發框架 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-10-19）

- **完整標題**：`Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK`
- **來源類型與日期**：Google Developers Blog（Stephen Allen & Kaz Sato，2026-10-19）
- **原始連結**：[https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/](https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/)

**核心痛點與定位**：文字聊天遇到 13 秒資料庫查詢或 RAG 管線可以顯示轉圈圖示，但在即時語音對話（Gemini Live API 雙向串流 `run_live`）中，傳統阻塞式（blocking）Tool 會造成 13 秒完全死寂（dead air），使用者容易誤以為斷線而掛斷。本文示範如何在 `google-adk >= 2.10.0` 搭配 `gemini-3.8-live` 下，以原生 Python 實作非阻塞語音工具，實測將代理「第一句話」的延遲從 **14.4 秒降至 1.2 秒**。

**兩種非阻塞工具模式與關鍵機制**：

- **Pattern 1：Streaming Tools（`AsyncGenerator` + `yield`）**：適合「等待本身有進度故事」的情境（如連線資料倉儲、掃描訂單、彙總報表）。只要把工具的 `return` 改成 `yield`，ADK 會自動將宣告標記為 `NON_BLOCKING` 並立即回傳確認狀態，讓代理先回應「正在幫你查...」再逐段播報進度。
- **Pattern 2：Background Execution（背景執行）**：適合無需逐段回報的情境。做法 A 為「單次 `yield` 的 AsyncGenerator」，開頭立刻確認收到後安靜等待結果；做法 B 為將一般 coroutine 包進 `FunctionTool` 並設定 `response_scheduling`（ADK 2.10+ 也可設 `behavior = types.Behavior.NON_BLOCKING`）。
- **三種 `response_scheduling` 送達時機**：`WHEN_IDLE`（等當前說話回合結束再自然接話）、`INTERRUPT`（立即插話通報關鍵警示）、`SILENT`（靜默寫入對話紀錄供後續回合參考）。ADK 2.8+ 更支援每次 `yield types.FunctionResponse` 動態指定不同排程。
- **正式上線防呆提醒**：docstring 應明確要求「Call this ONCE」並搭配冪等鎖（single-flight）；使用者打斷說話（barge-in）只會中斷音訊播放（`interrupted=True`），**不會**取消背景執行中的工具，若要中止須在工具清單提供 `stop_streaming(function_name: str)` 觸發 `asyncio.CancelledError`。

**教學／企業 Demo 切角**：非常適合拿來比較「文字 Agent vs. 語音 Agent」的架構差異，並現場播放 13 秒查詢在 blocking、`WHEN_IDLE`、`INTERRUPT` 與 streaming 下的體感落差。

**去重評估**：保留（互補）。既有 M3 教材聚焦於 Graph Workflows（#03）、`google/adk-recipes`（#08）與 Antigravity CLI（#13），本篇首度切入 **即時語音雙向串流（`run_live`）與非阻塞工具排程**，無語意重疊。

**Podcast / 影片討論題**：
1. 「查詢時間依然是 13 秒，只是第一句話從 14.4 秒降到 1.2 秒」——在 AI 產品設計中，為什麼「感知延遲」有時比後端真實加速更決定使用者留存？
2. 當使用者插話打斷 AI 時，背景工具預設「繼續跑完」而不是跟著取消，在企業客服或查帳場景裡是優點還是風險？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
