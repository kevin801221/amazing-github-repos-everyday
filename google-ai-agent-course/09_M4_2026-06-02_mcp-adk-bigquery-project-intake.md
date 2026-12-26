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

## 先講結論

- 新專案申請送出後約 20 秒，工作卡就自動補上風險分數、資源狀況、歷史模式和即時脈絡。
- A2A 負責**代理和代理**溝通，MCP 負責**代理和資料**溝通，兩者分工清楚。
- 協調器先並行呼叫三個代理，等資料齊全後，再請風險代理評分。
- 不把歷史資料全部塞進提示詞，而是讓代理在需要時自己查 BigQuery。

## 背景與定位

**核心痛點與定位**：企業每天收到大量專案提案與基礎設施申請，人工逐一評估歷史風險與資源狀況極度耗時。本片展示如何將 **Google ADK、A2A、MCP、Cloud Run 與 BigQuery** 串成完整的端到端自動化接案多代理系統，讓每個新提案在約 20 秒內自動附上風險分數、資源檢查與 Go／No-Go 建議。

## 重點整理

**系統架構拆解**：

- **事件觸發與容器化**：將 **Asana Webhooks** 安全連接至多個獨立部署的 **Cloud Run** 容器（按請求計費、易於擴充）。
- **ADK 協調器與 A2A 並行分派**：使用 Google ADK 建立協調者 `LlmAgent`，透過 **A2A Protocol** 先並行派發給三個專家子代理，再由風險評分代理彙整。
- **MCP 開放資料連接**：透過 **Model Context Protocol（MCP）** 讓代理直接查詢 **BigQuery** 歷史模式資料以及即時 Asana 工作圖譜（Work Graph），搭配 Application Default Credentials（ADC）確保雲端存取安全。

## 深入解析

### 使用者看到的流程

1. 填寫 Asana 專案申請表。影片例子是「機器學習平台遷移」：基礎設施類、預算 50 萬到 200 萬美元、20 週、高優先。
2. 表單建立工作，並觸發 Webhook。
3. 約 20 秒後，同一張工作卡出現分析結果。

使用者全程沒有離開 Asana，講者的說法是「情報自己來找人」。

### 系統架構

```mermaid
flowchart LR
    F["Asana 表單"] -->|"Webhook"| O["ADK 協調器"]
    O -->|"A2A 並行"| B["BigQuery 分析"]
    O -->|"A2A 並行"| R["資源顧問"]
    O -->|"A2A 並行"| C["Asana 脈絡"]
    B -->|"MCP"| BQ[("BigQuery<br/>歷史專案")]
    C -->|"MCP"| AW[("Asana<br/>即時工作圖譜")]
    B --> K["風險評分<br/>最後執行"]
    R --> K
    C --> K
    K --> T["更新工作卡"]
```

| 代理 | 負責什麼 | 執行時機 |
|:---|:---|:---|
| BigQuery 分析 | 從數百個歷史專案找出模式 | 並行 |
| 資源顧問 | 評估人力與資源 | 並行 |
| Asana 脈絡 | 找出可能重疊的進行中專案、團隊目前負載 | 並行 |
| 風險評分 | 綜合前三者，產出分數與建議 | 最後，循序 |

協調器加四個專家代理，共五個 Cloud Run 服務。閒置時縮到零，依請求計費。

### 三個關鍵設計

**1. 協調器不知道代理的內部做法。** 它只知道把工作送到某個網址，再等結果。更換或新增代理時，不必改協調器。

**2. 讓代理自己查資料。** 講者點名了不該做的方式：每次都把所有資料匯出成 CSV 塞進提示詞。

| 做法 | 脈絡長度 | 成本 | 資料新鮮度 |
|:---|:---|:---|:---|
| CSV 塞進提示詞 | 隨資料變長 | 每次都付全額 | 匯出後就過期 |
| 執行時查 BigQuery | 只有查詢結果 | 依查詢量 | 永遠最新 |

**3. 換資料來源只要換網址和憑證。** BigQuery 和 Asana 代理使用同一個 MCP 工具類別，差別只有 URL 和憑證。

### A2A 和 MCP 分工

| 問題 | A2A | MCP |
|:---|:---|:---|
| 誰和誰溝通 | 代理 ↔ 代理 | 代理 ↔ 工具或資料 |
| 對方會思考嗎 | 會，自己決定怎麼完成 | 不會，照參數執行 |
| 這個案例 | 協調器派工給專家 | 查 BigQuery 和 Asana |
| 換掉對方時 | 更新代理網址 | 更新 MCP 網址和憑證 |

### 安全與觀測

- 使用 Application Default Credentials 和 Secret Manager，不把金鑰寫在程式裡。
- 每個代理的請求、內容、回應和彼此溝通都記在 Cloud Logging，可以重建某張卡片的分析過程。

## 動手做

### 練習：先用假資料做出並行再彙整（90 分鐘）

1. 準備 10 筆歷史專案的 JSON：類型、預算、週數、是否延遲。
2. 寫三個純 Python 函式，分別模擬歷史分析、資源檢查、重疊檢查。
3. 用 #03 的 `JoinNode` 讓三個函式並行，再接一個評分節點。
4. 評分規則先寫成程式，例如「同類專案延遲率 × 50 ＋ 人力缺口 × 30 ＋ 重疊數 × 20」。
5. 最後才加上 LLM，只負責把分數寫成主管看得懂的說明。
6. 故意讓其中一個函式失敗，決定要重試、略過，還是整張卡標記為「資料不足」。

**完成標準**：同一筆輸入跑 5 次，分數都一樣；少一項資料時，不會假裝有完整結論。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 同一張申請被處理兩次 | Webhook 會重送 | 用工作 ID 去重 |
| 更新工作卡又觸發 Webhook | 回寫也算事件 | 過濾由代理帳號造成的更新 |
| 風險分數每次不同 | 由模型直接打分 | 分數用程式算，模型只寫說明 |
| 查詢費用過高 | 代理產生的 SQL 掃描範圍太大 | 限制可用資料表，並設定查詢上限 |
| 第一次請求特別慢 | 服務從零啟動 | 重要服務保留最少一個實例 |

## 限制與注意事項

- 「約 20 秒」來自影片示範，不是壓力測試結果。
- 影片說原始碼在 GitHub 上，連結要從影片說明取得，本課程沒有執行過該專案。
- Go／No-Go 是建議。實際核准仍應由人決定，影片的結論也是「人訂政策，代理做資料工作」。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：絕佳的「綜合實戰展示」，一次把 M3（ADK）、M4（MCP + A2A）與 M5（Cloud Run + BigQuery）全部接起來，很適合作為課程後半段的專題參考架構。

## 和其他教材的關係

**去重評估**：保留（互補）。相較於 #04 聚焦單一 A2A Proxy 呼叫細節，本片提供完整的跨 SaaS（Asana）多代理端到端應用案例。

## 討論題

**Podcast / 影片討論題**：
1. 在這個接案自動化系統裡，A2A 與 MCP 各自扮演什麼不可取代的角色？
2. 若公司未來把 Asana 換成 Jira 或 ServiceNow，採用 MCP 與 A2A 的架構能省下多少重寫成本？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼風險評分不和其他三個代理一起並行？</summary>

它需要前三者的結果當輸入，必須等資料齊全。

</details>

<details>
<summary>2. 把 Asana 換成 Jira，主要改哪裡？</summary>

觸發的 Webhook，以及脈絡代理使用的 MCP 網址和憑證；協調器和其他代理大多不用動。

</details>

<details>
<summary>3. 為什麼不把歷史資料塞進提示詞？</summary>

會撐大脈絡、提高成本，而且資料一變就過期。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=okx6dUzDPRY)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #08 google/adk-recipes 三層式 Repo 導覽](./08_M3_2026-10-15_google-adk-recipes-tour.md) ｜ [#10 Agent Anomaly Detection 異常偵測 →](./10_M5_2026-12-03_agent-anomaly-detection.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
