---
id: "20"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-11-20"
title: "內部 Cloud Run MCP 安全連線至 Gemini Enterprise"
original_title: "How to securely connect internal Cloud Run MCP servers to Gemini Enterprise"
source_url: "https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#20] 內部 Cloud Run MCP 安全連線至 Gemini Enterprise

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-11-20）

- **完整標題**：`How to securely connect internal Cloud Run MCP servers to Gemini Enterprise`
- **來源類型與日期**：Google Developers Blog（Neeraj Agrawal，Forward Deployed Engineer Google Cloud，2026-11-20）
- **原始連結**：[https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/)

**核心痛點與定位**：企業把自訂 StreamableHTTP MCP Server 部署到 Cloud Run 後，一旦切到正式環境的 **internal-only ingress**（禁止公開連網），Gemini Enterprise 預設的公開呼叫會直接被擋成 HTTP 404；若共用 Shared VPC 又覆寫整組 `*.run.app` DNS，還會癱瘓其他服務。本文提供 5 步驟私網架構與雙重驗證設計，一次解決三大企業資安難題。

**三大核心機制與實戰重點**：

- **雙橋私網路由（Two-Bridge Private VPC Routing）**：Bridge 1 由 Google 受管的區域 **Egress Agent Gateway**（Agent-to-Anywhere 模式）透過 **PSC Network Attachment** 連進企業 VPC；Bridge 2 再連往無伺服器的 Cloud Run 前端，可選 **Option A：Subnet Private Google Access（`199.36.153.8/30`）**（標準保留預設路由 VPC）或 **Option B：Global PSC Endpoint for Google APIs（`240.0.0.10`）**（連 `0.0.0.0/0` 都被刪除的隔離 VPC 也能通）。
- **FQDN 單域名 Private Cloud DNS（Shared VPC 不撞名）**：只針對該 MCP 服務的**完整單一網域名稱（FQDN）**建立 Private Cloud DNS Zone 並與 Agent Gateway 做 DNS Peering，靠最長後綴匹配確保其他數百個 Cloud Run 服務完全不受影響；TLS SNI 與 HTTP `Host` header 仍保留原始服務域名以利精準導流。
- **雙標頭身分驗證（Dual-Header Auth）**：每次工具呼叫同時攜帶兩個標頭——基礎設施層 `X-Serverless-Authorization`（Gemini Enterprise 服務代理的 OIDC ID Token，由 Cloud Run IAM 驗簽後剝離）與應用層 `Authorization: Bearer`（終端使用者的 OAuth 2.0 Access Token，原封不動交給 MCP 內的 `OAuth2ValidationMiddleware` 驗證個人權限）。
- **5 步驟落地流程**：鎖定 Cloud Run `internal-only` + IAM → 建立 VPC / PSC Network Attachment / Egress Agent Gateway → 設定單一 FQDN Private Cloud DNS 與 Peering → 在 Gemini Enterprise 綁定 Gateway 並註冊 OAuth 2.0 與 Actions 模式 → 透過 Cloud Logging 驗證私網工具呼叫與雙重驗證皆通過。

**教學／企業 Demo 切角**：非常適合作為 M5 企業資安與網路架構壓軸案例，讓架構師與資安長直接看懂「**無公網暴露 + 服務級 IAM + 人員級 OAuth 2.0 + Shared VPC 零衝擊**」如何落地。

**去重評估**：保留（互補）。既有 M5 教材涵蓋基礎 Cloud Run 部署避坑（#05）、Token 濫用異常偵測（#10）與企業平台總覽（#15），本篇補齊先前最欠缺的 **VPC 私網路由（PSC / PGA）、DNS 隔離與雙標頭驗證** 實戰細節，與前三篇完全互補。

**Podcast / 影片討論題**：
1. 為什麼企業資安審查常常堅持「服務級 IAM 驗證」和「終端使用者 OAuth 2.0」缺一不可？少了其中一層各自會開出什麼破口？
2. 在 Shared VPC 動輒上百個微服務的環境裡，只針對單一 FQDN 做 Private DNS Peering 的做法，除了 MCP 之外還能套用在哪些 AI 元件？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
