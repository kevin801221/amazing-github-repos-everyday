---
id: "23"
module: "M3"
module_name: "代理開發框架"
cycle: "第 5 輪"
source_type: "YouTube"
published_date: "2026-06-05"
title: "用 Antigravity 2.0 與 Agents CLI 自動化完整代理開發生命週期（ADLC）"
original_title: "Automate Agent Development Life Cycle Using Antigravity 2.0 and Gemini Enterprise Agent Platform"
source_url: "https://www.youtube.com/watch?v=lB96_tdvdow"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#23] 用 Antigravity 2.0 與 Agents CLI 自動化完整代理開發生命週期（ADLC）

> **模組**：M3 代理開發框架 ｜ **輪次**：第 5 輪 ｜ **來源**：YouTube（2026-06-05）

- **完整標題**：`Automate Agent Development Life Cycle Using Antigravity 2.0 and Gemini Enterprise Agent Platform`
- **來源類型與日期**：YouTube（`Google Cloud` 官方頻道，2026-06-05，片長約 5 分 11 秒，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=lB96_tdvdow](https://www.youtube.com/watch?v=lB96_tdvdow)

**核心痛點與定位**：開發一個能正式上線的企業級 AI Agent，往往要在腳手架工具、測試介面、評測腳本、雲端部署與企業註冊之間反覆切換。本片示範如何在**完全不離開 Antigravity 2.0 Coding Agent** 的前提下，透過 **`google-agents-cli`（注入 Agent Skills）** 於不到 10 分鐘內完成 SRE Triage Agent 的端到端 ADLC 閉環。

**六大自動化階段與實戰重點**：

- **1. 安裝 `google-agents-cli` 與 Skills**：直接請 Coding Agent 檢查並自動安裝 `google-agents-cli`，取得涵蓋腳手架、評測與部署的標準化技能（Skills）。
- **2. 產生 ADK 專案計畫與程式碼**：以自然語言指定打造 **SRE Triage Agent**（解析伺服器 Log、分類事件並產出事件報告，使用 Gemini 3.5 Flash），先審閱實作計畫，確認後自動生成完整 ADK 專案結構與工具邏輯。
- **3. 本地 ADK Web UI 互動測試**：一句話啟動本地開發伺服器，在瀏覽器貼上真實伺服器 Log 檢視中介推理步驟與最終報告。
- **4. 20 組情境自動化評測（Agent Evaluation）**：請 Agent 建立涵蓋邊界案例、雜訊 Log 與嚴重錯誤的 **20 個多樣化測試案例**，自動執行量化評測並輸出 scorecard 成績單。
- **5. 一鍵部署至 Agent Runtime 與 Cloud Playground**：評測通過後自動配置並部署到 Google Cloud **Agent Runtime**（約 5–10 分鐘），直接取得雲端儀表板與 Playground 驗證網址。
- **6. 註冊至 Gemini Enterprise**：最後請 Agent 自動將部署好的服務註冊至企業端 **Gemini Enterprise App**，讓全公司員工都能直接呼叫與使用。

**教學／企業 Demo 切角**：非常適合作為「**Agent 幫你造 Agent**」的 5 分鐘開場示範，讓主管與工程師一眼看懂 **ADK + `google-agents-cli` Skills + 20 題量化評測 + Agent Runtime** 的標準交付流程。

**去重評估**：保留（互補）。既有 M3 四篇涵蓋圖形工作流（#03）、三層範例倉庫（#08）、終端機 `agy` 入門（#13）與語音串流工具（#18）；本片首度完整串接 **「想法 → 評測 → Agent Runtime → 註冊進 Gemini Enterprise」的端到端 ADLC 流程**，與既有教材完全互補。

**Podcast / 影片討論題**：
1. 當 Coding Agent 透過 `google-agents-cli` Skills 就能自行完成腳手架、20 題評測與雲端部署，工程師最該花力氣把關哪個關卡？
2. 影片中特意在「本地 Web UI 跑通」與「部署上雲」之間插入「20 個情境的量化評測 scorecard」，在企業導入專案裡如何避免這個步驟被跳過？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
