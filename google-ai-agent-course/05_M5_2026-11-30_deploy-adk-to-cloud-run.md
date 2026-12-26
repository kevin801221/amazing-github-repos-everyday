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

## 先講結論

- Cloud Run 會縮容到零，也會回收實例。沒有設定外部會話服務，對話紀錄就會消失。
- 正式環境至少要處理四件事：會話存放、存取權限、逾時上限、關閉時的收尾。
- 長時間工作要選對資源：互動請求用 Services，批次用 Jobs，持續拉取佇列用 Worker Pools。
- 會話黏著（session affinity）只是「盡量」，不能拿來當記憶。

## 背景與定位

**核心痛點與定位**：把本機測試正常的 ADK Agent 直接丟上無狀態（Stateless）且會縮容至零（Scale-to-Zero）的 Cloud Run，最常遇到的問題是「容器重啟後對話記憶蒸發」、公開暴露端點的安全風險，以及誤選執行環境導致逾時或成本暴增。

## 重點整理

**技術與認證考點（GCP-PAA Section 4.2）**：

- **解決會話遺失**：啟動時驗證 `--session_service_uri`（支援 `postgresql+asyncpg://`、`sqlite+aiosqlite://` 或 `agentengine://`），以 `DatabaseSessionService` 或 `VertexAiSessionService` 取代僅供測試的 `InMemorySessionService`。
- **容器加固與多層防禦**：比較 `adk deploy cloud_run` 與客製化非 root `Dockerfile`（`exec` 格式 `CMD` 以直接接收 `SIGTERM`）；搭配 `--ingress` 網路限制、`--no-allow-unauthenticated`、IAM `roles/run.invoker`（OIDC）、最小權限執行期服務帳號、Direct VPC Egress 與 Cloud SQL Auth Proxy。
- **Cloud Run 工作負載邊界**：清楚區分 **Services**（最長 60 分鐘 HTTP／gRPC／WebSockets 請求）、**Jobs**（最長 168 小時／7 天批次作業、最多 10,000 task、12 小時 GPU Preview）與 **Worker Pools（GA）**（持續拉取 Kafka／Pub/Sub／RabbitMQ，無 HTTP 端點）。
- **四大成本與架構陷阱**：(1) 記憶體會話遺失與僅屬最佳努力的 `--session-affinity`；(2) Service 60 分鐘請求上限；(3) `--allow-unauthenticated` 造成公開暴露；(4) **Cloud SQL 閒置公有 IPv4 每小時仍收費 $0.01 美元**（停止執行時亦然）。

## 深入解析

> [!NOTE]
> 原影片目前限頻道會員觀看，這次無法重看。以下技術內容改以 [ADK 的 Cloud Run 部署文件](https://adk.dev/deploy/cloud-run/)和 [Cloud Run 官方文件](https://docs.cloud.google.com/run/docs)重新查證，查證日為 2026-12-26。

### 為什麼先壞的是記憶

```mermaid
sequenceDiagram
    participant U as 使用者
    participant A as 實例 A
    participant B as 實例 B
    participant D as 外部會話服務
    U->>A: 第一輪對話
    Note over A: 只存在記憶體
    Note over A: 閒置後被回收
    U->>B: 第二輪對話
    Note over B: 找不到先前內容
    U->>B: 改用外部會話服務後
    B->>D: 讀取會話
    D-->>B: 先前內容
```

ADK 文件明確提醒：沒有設定 `--session_service_uri` 和 `--artifact_service_uri` 時，容器會退回記憶體版的服務，**實例一回收，會話和產出檔案就遺失**。

### 會話服務怎麼選

| URI 寫法 | 適合 | 注意 |
|:---|:---|:---|
| `memory://` | 本機測試 | 重啟就消失 |
| `sqlite+aiosqlite:///./sessions.db` | 單機開發 | 需要非同步驅動；Cloud Run 的本機檔案不會保留 |
| `postgresql+asyncpg://…` | 自管正式環境 | 需要 Cloud SQL 和連線管理 |
| `agentengine://<資源 ID>` | 想用託管會話 | 使用 Agent Runtime 的會話服務 |

### Services、Jobs、Worker Pools

| 項目 | Services | Jobs | Worker Pools |
|:---|:---|:---|:---|
| 觸發方式 | HTTP 請求 | 手動、排程或工作流程 | 自己持續拉取工作 |
| 對外網址 | 有 | 沒有 | 沒有 |
| 時間上限 | 預設 5 分鐘，最長 60 分鐘 | 每個 task 預設 10 分鐘，最長 168 小時 | 適合持續執行 |
| 自動擴縮 | 有 | 依 task 數量 | 預設自己設定實例數；CPU 自動擴縮為預覽 |
| 代理情境 | 聊天、API | 夜間評測、大量文件處理 | 佇列消費者 |

幾個容易漏掉的細節：

- Services 的逾時超過 15 分鐘時，官方建議加上重試，並讓請求可以安全重複執行。
- 使用 GPU 的 Job 上限是 12 小時（預覽），而且維護時會被中斷，要自己存檢查點。
- Worker Pools 於 2026-04-14 正式推出。[CPU 自動擴縮](https://docs.cloud.google.com/run/docs/release-notes)在 2026-11-18 進入預覽，但官方總覽頁仍寫「不支援自動擴縮」，使用前請以更新紀錄為準。
- Pub/Sub、Cloud Tasks、Cloud Scheduler 各有自己的上限，會比 Cloud Run 的 60 分鐘更早到期。

### 部署指令

```bash
adk deploy cloud_run \
  --project="$PROJECT_ID" \
  --region="$REGION" \
  --session_service_uri="agentengine://$AGENT_ENGINE_ID" \
  path/to/my_agent \
  -- --no-allow-unauthenticated --min-instances=1
```

`--` 後面的參數會直接交給 `gcloud`。`--with_ui` 會一起部署開發用介面，正式環境不要加。

### 上線前檢查表

- [ ] 會話和產出檔案都放在外部服務，重新部署後對話還在。
- [ ] 使用 `--no-allow-unauthenticated`，呼叫者有 `roles/run.invoker`。
- [ ] 只給內部使用時，`--ingress` 限制為內部流量。
- [ ] 服務使用專屬的執行期服務帳號，只給必要權限。
- [ ] 容器不用 root 執行，`CMD` 使用 exec 格式，程式才收得到 `SIGTERM`。
- [ ] 超過 60 分鐘的工作已改用 Jobs 或 Worker Pools。
- [ ] 機密放在 Secret Manager，不寫進映像檔。
- [ ] 用不到的 Cloud SQL 公有 IP 已移除。官方價目表列出閒置 IPv4 每小時 0.01 美元。

## 動手做

### 練習：親眼看到記憶消失，再把它修好（60 分鐘）

1. 建立最小的 ADK 代理，先用預設設定部署，並限制需要驗證。
2. 告訴代理「我叫小明」，再問一次確認它記得。
3. 部署一個新版本，用同一個會話 ID 再問「我叫什麼？」，記錄結果。
4. 加上 `--session_service_uri` 重新部署，重複第 2、3 步。
5. 不帶身分權杖呼叫服務，確認得到拒絕。
6. 結束後刪除服務和資料庫，避免持續計費。

**完成標準**：交出「修正前／修正後」對照，並說明為什麼不能只靠 session affinity。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 部署新版本後對話消失 | 使用記憶體會話 | 設定 `--session_service_uri` |
| SQLite 連線報錯 | 用了同步驅動 | 改成 `sqlite+aiosqlite` |
| HTTP 504 | 超過請求逾時 | 調高逾時，或把工作改成非同步 |
| 開了 affinity 仍然失憶 | 實例被回收或達到併發上限 | affinity 只當快取最佳化，狀態放外部 |
| 任何人都能呼叫 | 使用了 `--allow-unauthenticated` | 改成需要驗證，並檢查 IAM |

## 限制與注意事項

- 這篇以官方文件為主，和原影片的講解順序、範例可能不同。
- 價格、逾時和預覽功能會變動，上課前請重新查官方頁面。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：把本篇作為 M5 的「Cloud Run 自管避坑檢核表」，並與 #15 的託管型 Agent Runtime 做選型對照。

## 和其他教材的關係

**去重評估**：M5 實作部署基準來源，與 #10（資安異常偵測）及 #15（平台四大支柱總覽）互補。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼把 AI Agent 部署到無狀態容器服務上，第一個壞掉的往往不是模型能力，而是「會話狀態管理」？
2. 面對長達數小時的非同步代理任務，開發者應該怎麼在 Cloud Run Services、Jobs 與 Worker Pools 之間選型？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. Session affinity 為什麼不能取代會話資料庫？</summary>

它只是盡量把同一個使用者導到同一個實例，實例被回收或滿載就會失效。

</details>

<details>
<summary>2. 要處理 3 小時的批次文件，該選哪一種？</summary>

Jobs。Services 最長只有 60 分鐘。

</details>

<details>
<summary>3. Worker Pools 和 Services 最大的差別是什麼？</summary>

Worker Pools 沒有對外網址，不靠請求觸發，適合持續拉取佇列。

</details>

## 來源與查證

- **依據**：原影片限會員觀看，無法重看；「重點整理」沿用先前筆記，其餘依 ADK 的 [Cloud Run 部署文件](https://adk.dev/deploy/cloud-run/)、[Cloud Run 文件](https://docs.cloud.google.com/run/docs)、[配額](https://docs.cloud.google.com/run/quotas)與 [Cloud SQL 價目](https://cloud.google.com/sql/pricing)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #04 以 A2A 呼叫 Gemini Enterprise 代理](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) ｜ [#06 Google AI Edge Gallery 地端結構化決策 →](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
