---
id: "05"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 1 輪"
source_type: "YouTube"
published_date: "2026-11-30"
title: "Deploy ADK to Cloud Run 避坑"
original_title: "GCP-PAA | Lesson 8.3: Deploy to Cloud Run"
source_url: "https://www.youtube.com/watch?v=OOagrOkppgQ"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#05] Deploy ADK to Cloud Run 避坑

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 1 輪 ｜ **來源**：YouTube（2026-11-30）

- **完整標題**：`GCP-PAA | Lesson 8.3: Deploy to Cloud Run`
- **來源類型與日期**：YouTube（`@Superposition-1`，2026-11-30）
- **原始連結**：[https://www.youtube.com/watch?v=OOagrOkppgQ](https://www.youtube.com/watch?v=OOagrOkppgQ)
- **備註**：本片後續查核時已標示為頻道會員限定（Members only），以下保留既有已驗證的公開課程說明重點，供架構對照參考。

**核心痛點與定位**：把本機測試正常的 ADK Agent 直接丟上無狀態（Stateless）且會縮容至零（Scale-to-Zero）的 Cloud Run，最常遇到的問題是「容器重啟後對話記憶蒸發」、公開暴露端點的安全風險，以及誤選執行環境導致逾時或成本暴增。

**技術與認證考點（GCP-PAA Section 4.2）**：

- **解決會話遺失**：啟動時驗證 `--session_service_uri`（支援 `postgresql+asyncpg://`、`sqlite+aiosqlite://` 或 `agentengine://`），以 `DatabaseSessionService` 或 `VertexAiSessionService` 取代僅供測試的 `InMemorySessionService`。
- **容器加固與多層防禦**：比較 `adk deploy cloud_run` 與客製化非 root `Dockerfile`（`exec` 格式 `CMD` 以直接接收 `SIGTERM`）；搭配 `--ingress` 網路限制、`--no-allow-unauthenticated`、IAM `roles/run.invoker`（OIDC）、最小權限執行期服務帳號、Direct VPC Egress 與 Cloud SQL Auth Proxy。
- **Cloud Run 工作負載邊界**：清楚區分 **Services**（最長 60 分鐘 HTTP／gRPC／WebSockets 請求）、**Jobs**（最長 168 小時／7 天批次作業、最多 10,000 task、12 小時 GPU Preview）與 **Worker Pools（GA）**（持續拉取 Kafka／Pub/Sub／RabbitMQ，無 HTTP 端點）。
- **四大成本與架構陷阱**：(1) 記憶體會話遺失與僅屬最佳努力的 `--session-affinity`；(2) Service 60 分鐘請求上限；(3) `--allow-unauthenticated` 造成公開暴露；(4) **Cloud SQL 閒置公有 IPv4 每小時仍收費 $0.01 美元**（停止執行時亦然）。

**教學／企業 Demo 切角**：把本篇作為 M5 的「Cloud Run 自管避坑檢核表」，並與 #15 的託管型 Agent Runtime 做選型對照。

**去重評估**：M5 實作部署基準來源，與 #10（資安異常偵測）及 #15（平台四大支柱總覽）互補。

**Podcast / 影片討論題**：
1. 為什麼把 AI Agent 部署到無狀態容器服務上，第一個壞掉的往往不是模型能力，而是「會話狀態管理」？
2. 面對長達數小時的非同步代理任務，開發者應該怎麼在 Cloud Run Services、Jobs 與 Worker Pools 之間選型？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
