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

## 先講結論

- 把代理註冊到 Gemini Enterprise 後，它就自動有受管的 A2A 端點，不必另外架 A2A Server。
- 給程式呼叫（Webhook、排程、Bot）時用 **A2A Proxy**。`v1 streamAssist` 呼叫自訂代理會停在「請確認執行」，代理的程式根本沒跑。
- 這個 Proxy 使用 **A2A 0.3.0 的 HTTP+JSON 格式**，文字放在 `content[].text`；送 A2A 1.0 的 `parts` 會得到 HTTP 400。
- 呼叫端只給 `roles/discoveryengine.user`。給到 editor 或 admin，會繞過單一代理的分享限制。

## 背景與定位

**核心痛點與定位**：把客製化 ADK Agent 發布到 Gemini Enterprise 後，業務部門很快會問：「ServiceNow、Slack／Teams Bot 或內部系統能不能直接呼叫它？」但團隊不想為了 API 呼叫另外部署一套重複副本，也不想繞過企業治理權限。Gemini Enterprise 內建 **受管 A2A 0.3.0（HTTP+JSON）Proxy**，無須自己架設獨立 A2A Server。

## 重點整理

**三大重點技術解析**：

- **免改碼取得三大 A2A 端點**：註冊於 Gemini Enterprise 的客製化 ADK、遠端 A2A、Dialogflow 與 Workflow Builder 聊天代理預設支援 A2A，自動暴露 `POST /v1/message:send`（同步回傳）、`POST /v1/message:stream`（串流）與 `GET /v1/card`（管理員或擁有者檢視 AgentCard）。
- **為何不該用 `v1 streamAssist` 呼叫客製化代理**：以無頭（Headless）Webhook 或後端作業呼叫 `v1 streamAssist` 指向客製化代理時，系統會停在交接確認關卡並回傳 `"Confirmation is required to execute the agent."`，導致程式碼無法執行；**受管 A2A Proxy 則可一步直達並原封不動回傳 Markdown 表格與機器可讀 JSON**（同時執行個別 Agent 分享權限控管，未分享者回 HTTP 403）。
- **最小權限 IAM 與生產避坑**：呼叫端應配置 `roles/discoveryengine.user`（切勿給 admin／editor，否則會繞過單一代理分享限制），並帶上 `X-Goog-User-Project` 標頭；跨專案 ADK 呼叫須設定 Discovery Engine 服務帳號。實戰常見四大陷阱：(1) 狀態中斷會回傳 `task`（如 `TASK_STATE_INPUT_REQUIRED`）而非 `message`；(2) 此 Proxy 遵循 **A2A 0.3.0 HTTP+JSON**（使用 `content[].text` 與 `"role": "ROLE_USER"`），若送出 JSON-RPC 或 A2A 1.0 SDK 的 `parts` 格式會噴 HTTP 400；(3) AgentCard 路徑為 `/v1/card` 而非 `/.well-known/agent-card.json`；(4) 即使 Card 裡 `capabilities.streaming` 標示為 false，`:stream` 仍可運作。

## 深入解析

### 四種常見的呼叫需求

原文列出代理上線後，業務部門最常提出的需求：

- ServiceNow 在 P1 事件建立時，自動叫用 SLA 稽核代理。
- 工程團隊想從 Slack 或 Teams Bot 查詢。
- 產品團隊想嵌入內部入口網站，並即時串流回應。
- 另一個 ADK 協調器想把它當成遠端子代理。

共同點是**沒有人坐在畫面前按確認**，所以需要一個能直接執行、又保留權限控管的入口。

### 三個端點

以下路徑都接在代理的 `A2A_ENDPOINT_URL` 後面：

| 端點 | 用途 | 一般呼叫者可用嗎 |
|:---|:---|:---:|
| `POST /v1/message:send` | 同步執行，一次回傳完整結果 | ✅ |
| `POST /v1/message:stream` | 逐段串流，適合聊天介面 | ✅ |
| `GET /v1/card` | 取得自動產生的 AgentCard | ❌ 限管理員或代理擁有者 |

適用對象包括自訂 ADK 代理、遠端 A2A 代理、Dialogflow 代理，以及 Workflow Builder 的聊天代理。

### `streamAssist` 和 A2A Proxy 怎麼選

```mermaid
flowchart TD
    Q1{"呼叫的是自訂代理嗎？<br/>ADK / A2A / Dialogflow"} -->|"是"| A["用 A2A Proxy"]
    Q1 -->|"否"| Q2{"Google 受管代理或<br/>多步驟 Workflow Builder 流程？"}
    Q2 -->|"是"| S["用 v1 streamAssist"]
    Q2 -->|"Workflow Builder 聊天代理"| A
```

| 比較 | `v1 streamAssist` | 受管 A2A Proxy |
|:---|:---|:---|
| 呼叫自訂代理 | 停在交接確認，回 HTTP 200 加一句確認訊息 | 直接執行 |
| 回應內容 | 經過助理層整合 | 代理的 Markdown 表格和 JSON 原樣回傳 |
| 權限 | 依助理流程 | 未獲分享的代理回 HTTP 403 |

最容易被騙的是第一列：**HTTP 狀態碼是 200**，監控看起來正常，但代理沒有執行。整合測試一定要檢查回應內容，不能只看狀態碼。

### 請求格式

端點網址的組法（`global` 應用程式不加地區前綴）：

```text
https://LOCATION-discoveryengine.googleapis.com/v1/projects/PROJECT_ID/locations/LOCATION/collections/default_collection/engines/ENGINE_ID/assistants/default_assistant/agents/AGENT_ID/a2a
```

最小請求：

```bash
curl -s -X POST "$A2A_ENDPOINT_URL/v1/message:send" \
  -H "Authorization: Bearer $(gcloud auth application-default print-access-token)" \
  -H "Content-Type: application/json" \
  -H "X-Goog-User-Project: $PROJECT_ID" \
  -d '{"message": {"messageId": "inc-10042", "role": "ROLE_USER",
       "content": [{"text": "回傳 P1 的 SLA 升級表"}]}}'
```

- 回覆在 `message.content[].text`。
- 想延續同一段對話，下次呼叫帶上回應裡的 `message.contextId`。
- 每則訊息都要有唯一的 `messageId`。

### 接進 ADK 協調器

代理如果也登錄在 Agent Registry，就能當成遠端子代理使用（需要 `google-adk[a2a]>=1.29.0`）：

```python
from google.adk.agents import Agent
from google.adk.integrations.agent_registry import AgentRegistry

registry = AgentRegistry(project_id="PROJECT_ID", location="LOCATION")
auditor = registry.get_remote_a2a_agent(agent_name="agents/AGENT_RESOURCE_ID")

root_agent = Agent(
    name="incident_orchestrator",
    model="gemini-3.5-flash",
    instruction="把 SLA 稽核交給遠端代理處理。",
    sub_agents=[auditor],
)
```

### 最小權限檢查表

- [ ] 呼叫端使用 `roles/discoveryengine.user`、`roles/discoveryengine.agentspaceUser`，或只含 `discoveryengine.assistants.assist` 的自訂角色。
- [ ] 沒有給 `roles/discoveryengine.editor` 或 `roles/discoveryengine.agentspaceAdmin`。這兩個角色含有 `discoveryengine.agents.manage`，會繞過單一代理的分享設定。
- [ ] 受限的代理已經分享給這個呼叫者。
- [ ] 使用 ADC 或聯合憑證時，帶上 `X-Goog-User-Project`。自訂角色還需要 `serviceusage.services.use`。
- [ ] ADK 代理在另一個專案時，已在該專案授權 Discovery Engine 服務代理 `roles/discoveryengine.serviceAgent`。
- [ ] 執行期不呼叫 `/v1/card`。

## 動手做

### 練習：幫 ITSM Webhook 選對入口（45 分鐘）

1. 用 `curl` 對同一個自訂代理各呼叫一次 `streamAssist` 和 `message:send`，把兩份回應並排貼出來。
2. 寫一段最小的 Python 程式，同時處理 `message` 和 `task` 兩種回應。
3. 故意把 `content` 改成 `parts`，記下錯誤訊息。
4. 換成沒有被分享的帳號再呼叫一次，確認得到 403。
5. 把四種結果整理成一頁的「整合驗收表」。

**完成標準**：測試能抓到「HTTP 200 但代理沒執行」這種假成功。

沒有 Gemini Enterprise 環境時，可以改做紙上練習：給學員五個情境，請他們依決策圖選端點並說明理由。

## 常見問題與排查

| 訊息或現象 | 原因 | 處理方式 |
|:---|:---|:---|
| `Confirmation is required to execute the agent.` | 用 `streamAssist` 呼叫自訂代理 | 改用 A2A Proxy |
| HTTP 400 `Unknown name "parts"` | 送了 JSON-RPC 或 A2A 1.0 格式 | 改成 0.3.0 的 `content[].text` |
| HTTP 400，`role` 無效 | 角色名稱寫法不同 | 使用 `ROLE_USER` |
| `/.well-known/agent-card.json` 回 404 | 路徑不對 | 改用 `/v1/card`，並確認有管理權限 |
| 回傳 `task` 而不是 `message` | 代理中途需要輸入或授權 | 處理 `TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_AUTH_REQUIRED` |
| Card 寫著不支援串流 | `capabilities.streaming` 可能省略或為 false | 直接測試 `message:stream`，實際上可以用 |
| 系統內建代理回 501 或 400 | 支援的方法因代理而異 | 只有 `core_assistant` 三個端點都支援 |

## 限制與注意事項

- Proxy 說的是 A2A **0.3.0**，不是 1.0。直接套用新版 SDK 會失敗，升級前先確認官方文件。
- 上面的無狀態寫法不處理中途暫停。代理需要使用者補資料或做 OAuth 授權時，要另外設計流程。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：這是企業系統整合（B2B Webhook / ITSM）最常踩雷的一題，建議直接對照 `streamAssist` vs. `A2A Proxy` 的決策矩陣並展示最小 Python 呼叫範例。

## 和其他教材的關係

**去重評估**：M4 核心協定實務來源，與 #09（多代理接案系統）及 #14（跨網域 ARD 探索）形成「點對點整合 → 系統串接 → 開放網路探索」三部曲。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼企業在把 Agent 接到 ServiceNow 或後端排程時，需要區分「互動式助理端點（`streamAssist`）」與「無頭程式呼叫端點（A2A Proxy）」？
2. 面對 A2A 0.3.0 與 1.0 Payload 格式差異，企業內部架構團隊該怎麼做版本與介面防呆？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼 Webhook 不能用 streamAssist 呼叫自訂代理？</summary>

它會停在交接確認，但沒有人能按確認，所以代理不會執行。

</details>

<details>
<summary>2. 為什麼不能圖方便給呼叫端 editor 角色？</summary>

該角色含有 `discoveryengine.agents.manage`，會繞過單一代理的分享限制。

</details>

<details>
<summary>3. 看到 Unknown name "parts" 代表什麼？</summary>

送了 A2A 1.0 或 JSON-RPC 的格式，但 Proxy 只接受 0.3.0 的 HTTP+JSON。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #03 Google ADK 2.0 Graph Workflows 實戰](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) ｜ [#05 Deploy ADK to Cloud Run 避坑 →](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
