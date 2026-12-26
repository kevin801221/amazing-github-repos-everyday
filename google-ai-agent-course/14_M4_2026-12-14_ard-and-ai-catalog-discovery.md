---
id: "14"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 3 輪"
source_type: "Blog"
published_date: "2026-12-14"
title: "ARD 與 AI Catalog 信任探索標準"
original_title: "Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog"
source_url: "https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#14] ARD 與 AI Catalog 信任探索標準

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 3 輪 ｜ **來源**：Blog（2026-12-14）

- **完整標題**：`Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog`
- **來源類型與日期**：Google Developers Blog（Junjie Bu & Alan Blount，2026-12-14）
- **原始連結**：[https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)

**核心痛點與定位**：把 MCP Server URL 寫死在設定檔、手動複製靜態 Agent Card 或隨便從社群清單拉取工具，在企業正式環境中都會迅速崩潰並引入資安風險。Google 與 MIT Media Lab（Project NANDA）、Cisco Outshift（AGNTCY）、AWS、Microsoft／GitHub、SAP、Snowflake、Hugging Face 與 GoDaddy 等生態夥伴正共同對齊 **開放且具密碼學信任機制的 Agent 探索標準**。

**核心雙標準與四層架構**：

- **AI Catalog（`/.well-known/ai-catalog.json`）**：發布機器可讀的 AI 資源清單。
- **Agentic Resource Discovery（ARD，`/.well-known/ard.json`）**：建構於 AI Catalog 之上，支援 `POST /search` 語意檢索與跨 Finder 聯邦轉介，索引四大資源類型：**Agent Plugins、Agent Skills（`SKILL.md` + `representativeQueries`）、MCP Server Cards、以及帶可驗證身分的 A2A Agents（`urn:air:<publisher>:...`）**。
- **企業落地案例**：**SAP Agent Gateway（GA）** 已整合 AI Catalog 與 ARD，外部採購 AI 客戶端可在通過身分與租戶 ACL 驗證後，透過 A2A 呼叫 SAP Ariba 起草 RFP 並經人工核准建立採購事件。Chrome Lighthouse 也已內建 `ard.json` 稽核。
- **四項企業信任防線（缺一不可）**：(1) 身分與命名空間所有權（DNS、SPIFFE/SPIRE、W3C DID、GoDaddy ANS）；(2) 密碼學來源證明（`trustManifest` 的 RFC 8785 + 分離式 JWS 簽章，或 Sigstore/OCI 透明日誌）；(3) 區分「公開中繼資料瀏覽」與「執行授權（OAuth、mTLS、付款 Token）」；(4) 所有跨域探索與呼叫必須經過 **Enterprise Gateway**（DLP、限流、白名單、稽核日誌）。
- **已上線公共 ARD Finders**：涵蓋 GitHub Agent Finder、Hugging Face Discover、Cisco AI Catalog、Ora Directory、AGNTCY Agent Directory Service、Desvela ARD Registry、Nevermined 與 NeuralWeb。

**教學／企業 Demo 切角**：把 AI Agent 的演進比喻為早期網際網路（HTTP + HTML + DNS）的「Agentic Web 基礎建設時刻」，非常適合用於高階主管與企業架構師講座，解釋為何「能被找到，更要能被驗證」。

**去重評估**：保留（互補）。將 M4 的視野從「呼叫單一企業 Agent（#04）」拉升到「跨雲、跨組織的聯邦式安全探索」。

**Podcast / 影片討論題**：
1. 文章提到「沒有信任的探索，只是擴大攻擊面」，這句話對企業導入外部 MCP Server 或 Skills 有什麼直接警訊？
2. 當 Google、AWS、Microsoft、SAP 與 Cisco 都選擇共用 ARD 與 AI Catalog 而不是各自圈地，這代表哪些市場機會已經成熟？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
