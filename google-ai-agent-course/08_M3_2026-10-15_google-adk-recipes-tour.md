---
id: "08"
module: "M3"
module_name: "代理開發框架"
cycle: "第 2 輪"
source_type: "Blog"
published_date: "2026-10-15"
title: "google/adk-recipes 三層式 Repo 導覽"
original_title: "Three layers, one repo: a tour of google/adk-recipes"
source_url: "https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#08] google/adk-recipes 三層式 Repo 導覽

> **模組**：M3 代理開發框架 ｜ **輪次**：第 2 輪 ｜ **來源**：Blog（2026-10-15）

- **完整標題**：`Three layers, one repo: a tour of google/adk-recipes`
- **來源類型與日期**：Google Developers Blog（Pier Paolo Ippolito & Shahin Saadati，2026-10-15）
- **原始連結**：[https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/](https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/)

**核心痛點與定位**：過去範例程式分散在不同倉庫且主要寫給人類閱讀。**`google/adk-recipes`** 作為 `google/adk-samples` 的重組繼任者，成為 Agents CLI、Agent Garden 與 Gemini Enterprise 共通的單一事實來源（Single Source of Truth），最大的設計轉變是 **「為 AI Coding Assistant 而寫（機器可讀優先）」**。

**三層式 Repository 架構**：

- **`core/`（參考模式層）**：供 Agents CLI 腳手架讀取（如 `uvx --from google-agents-cli agents-cli create my-agent`）。代表作為 **Horizon 長週期代理框架（`core/python/long-horizon-harness`）**，整合跨會話記憶（Memory Bank）、每使用者沙盒隔離、機密管理、防失控護欄，並內建 18 項行為評估量表（`tests/eval/evalsets/`）。
- **`plugins/`（垂直產業技能外掛層）**：遵循開放的 **Agent Plugins v1.0.0** 規範（`plugin.json`、`SKILL.md`、`EVAL.yaml`）。首發零售業外掛包含 **商品搜尋（`retail-product-search`）**（BigQuery + Vector Search 2.0 + 單一檢索工具，刻意不加複雜多代理層）與 **虛擬試穿（`retail-virtual-tryon`）**（`gemini-2.5-flash-image`／`pro-image` 靜態合成，加上 `veo-3.1-generate-001` Reference-to-Video 產出 8 秒動態展示）。外部工具（Claude Code、Antigravity、Cursor 等）可用 `npx skills add google/adk-recipes --skill <name> --full-depth` 一行安裝。
- **`contrib/`（端到端可部署服務層）**：收錄 12 個 Python 代理與 Java／Go／TypeScript／Kotlin 範例，涵蓋金融顧問、中小企業貸款審查、混合 RAG、簡報生成、品牌檢索最佳化等，並提供 `manifest.yaml`、`AGENTS.md`、Dockerfile 與 CI 驗證。

**教學／企業 Demo 切角**：極具顧問方法論價值——示範如何把領域知識打包成可安裝、附帶品質評估閘門（`EVAL.yaml`，低於 80% 通過率即中止）的 Plugin Recipe，讓任何 AI Coding Agent 都能透過問答式訪談（Q-MODE）自動完成建置。

**去重評估**：保留（互補）。補齊 ADK 專案組織、長週期 Harness 與跨平台 Skill 安裝標準，與 #03 的 Graph API 教學互補。

**Podcast / 影片討論題**：
1. 當倉庫裡的 `AGENTS.md`、`manifest.yaml` 與 `EVAL.yaml` 主要寫給 AI 讀、而不是寫給人讀時，軟體工程團隊的開發與 PR 審查流程會怎麼改變？
2. 為什麼零售商品搜尋範例「刻意維持單一 Agent + 單一檢索工具」，而不是做成炫技的多代理協作？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
