---
id: "04"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 1 輪"
source_type: "Blog"
published_date: "2026-12-17"
title: "以 A2A 呼叫 Gemini Enterprise 代理"
original_title: "Beyond the chat window: Calling Gemini Enterprise agents with A2A"
source_url: "https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#04] 以 A2A 呼叫 Gemini Enterprise 代理

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 1 輪 ｜ **來源**：Blog（2026-12-17）

- **完整標題**：`Beyond the chat window: Calling Gemini Enterprise agents with A2A`
- **來源類型與日期**：Google Developers Blog（Neeraj Agrawal & Madhav Sood，Forward Deployed Engineers，2026-12-17）
- **原始連結**：[https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/](https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/)

**核心痛點與定位**：把客製化 ADK Agent 發布到 Gemini Enterprise 後，業務部門很快會問：「ServiceNow、Slack／Teams Bot 或內部系統能不能直接呼叫它？」但團隊不想為了 API 呼叫另外部署一套重複副本，也不想繞過企業治理權限。Gemini Enterprise 內建 **受管 A2A 0.3.0（HTTP+JSON）Proxy**，無須自己架設獨立 A2A Server。

**三大重點技術解析**：

- **免改碼取得三大 A2A 端點**：註冊於 Gemini Enterprise 的客製化 ADK、遠端 A2A、Dialogflow 與 Workflow Builder 聊天代理預設支援 A2A，自動暴露 `POST /v1/message:send`（同步回傳）、`POST /v1/message:stream`（串流）與 `GET /v1/card`（管理員或擁有者檢視 AgentCard）。
- **為何不該用 `v1 streamAssist` 呼叫客製化代理**：以無頭（Headless）Webhook 或後端作業呼叫 `v1 streamAssist` 指向客製化代理時，系統會停在交接確認關卡並回傳 `"Confirmation is required to execute the agent."`，導致程式碼無法執行；**受管 A2A Proxy 則可一步直達並原封不動回傳 Markdown 表格與機器可讀 JSON**（同時執行個別 Agent 分享權限控管，未分享者回 HTTP 403）。
- **最小權限 IAM 與生產避坑**：呼叫端應配置 `roles/discoveryengine.user`（切勿給 admin／editor，否則會繞過單一代理分享限制），並帶上 `X-Goog-User-Project` 標頭；跨專案 ADK 呼叫須設定 Discovery Engine 服務帳號。實戰常見四大陷阱：(1) 狀態中斷會回傳 `task`（如 `TASK_STATE_INPUT_REQUIRED`）而非 `message`；(2) 此 Proxy 遵循 **A2A 0.3.0 HTTP+JSON**（使用 `content[].text` 與 `"role": "ROLE_USER"`），若送出 JSON-RPC 或 A2A 1.0 SDK 的 `parts` 格式會噴 HTTP 400；(3) AgentCard 路徑為 `/v1/card` 而非 `/.well-known/agent-card.json`；(4) 即使 Card 裡 `capabilities.streaming` 標示為 false，`:stream` 仍可運作。

**教學／企業 Demo 切角**：這是企業系統整合（B2B Webhook / ITSM）最常踩雷的一題，建議直接對照 `streamAssist` vs. `A2A Proxy` 的決策矩陣並展示最小 Python 呼叫範例。

**去重評估**：M4 核心協定實務來源，與 #09（多代理接案系統）及 #14（跨網域 ARD 探索）形成「點對點整合 → 系統串接 → 開放網路探索」三部曲。

**Podcast / 影片討論題**：
1. 為什麼企業在把 Agent 接到 ServiceNow 或後端排程時，需要區分「互動式助理端點（`streamAssist`）」與「無頭程式呼叫端點（A2A Proxy）」？
2. 面對 A2A 0.3.0 與 1.0 Payload 格式差異，企業內部架構團隊該怎麼做版本與介面防呆？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
