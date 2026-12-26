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

## 先講結論

- AI Catalog 回答「我有哪些 AI 資源」，ARD 回答「怎麼搜尋和找到它們」。ARD 建立在 AI Catalog 之上。
- 四種資源可以被探索：Agent Plugins、Agent Skills、MCP Server、A2A 代理。
- **找得到不等於可以用。** 看得到描述和有權限執行，必須分開控管。
- 沒有信任機制的自動探索，只會擴大攻擊面。

## 背景與定位

**核心痛點與定位**：把 MCP Server URL 寫死在設定檔、手動複製靜態 Agent Card 或隨便從社群清單拉取工具，在企業正式環境中都會迅速崩潰並引入資安風險。Google 與 MIT Media Lab（Project NANDA）、Cisco Outshift（AGNTCY）、AWS、Microsoft／GitHub、SAP、Snowflake、Hugging Face 與 GoDaddy 等生態夥伴正共同對齊 **開放且具密碼學信任機制的 Agent 探索標準**。

## 重點整理

**核心雙標準與四層架構**：

- **AI Catalog（`/.well-known/ai-catalog.json`）**：發布機器可讀的 AI 資源清單。
- **Agentic Resource Discovery（ARD，`/.well-known/ard.json`）**：建構於 AI Catalog 之上，支援 `POST /search` 語意檢索與跨 Finder 聯邦轉介，索引四大資源類型：**Agent Plugins、Agent Skills（`SKILL.md` + `representativeQueries`）、MCP Server Cards、以及帶可驗證身分的 A2A Agents（`urn:air:<publisher>:...`）**。
- **企業落地案例**：**SAP Agent Gateway（GA）** 已整合 AI Catalog 與 ARD，外部採購 AI 客戶端可在通過身分與租戶 ACL 驗證後，透過 A2A 呼叫 SAP Ariba 起草 RFP 並經人工核准建立採購事件。Chrome Lighthouse 也已內建 `ard.json` 稽核。
- **四項企業信任防線（缺一不可）**：(1) 身分與命名空間所有權（DNS、SPIFFE/SPIRE、W3C DID、GoDaddy ANS）；(2) 密碼學來源證明（`trustManifest` 的 RFC 8785 + 分離式 JWS 簽章，或 Sigstore/OCI 透明日誌）；(3) 區分「公開中繼資料瀏覽」與「執行授權（OAuth、mTLS、付款 Token）」；(4) 所有跨域探索與呼叫必須經過 **Enterprise Gateway**（DLP、限流、白名單、稽核日誌）。
- **已上線公共 ARD Finders**：涵蓋 GitHub Agent Finder、Hugging Face Discover、Cisco AI Catalog、Ora Directory、AGNTCY Agent Directory Service、Desvela ARD Registry、Nevermined 與 NeuralWeb。

## 深入解析

### 兩個標準的分工

| 比較 | AI Catalog | ARD |
|:---|:---|:---|
| 白話 | 店家自己的型錄 | 能查很多型錄的搜尋服務 |
| 位置 | `/.well-known/ai-catalog.json` | `/.well-known/ard.json` |
| 功能 | 發布機器可讀的資源清單 | `POST /search` 查詢、跨服務轉介 |
| 誰需要 | 想被找到的發布者 | 要尋找能力的客戶端 |

### 從需求到呼叫

```mermaid
flowchart LR
    A["代理需要退款能力"] --> B["ARD 搜尋"]
    B --> C["取得候選與描述"]
    C --> D{"四項信任檢查"}
    D -->|"未通過"| X["拒絕並記錄"]
    D -->|"通過"| E["企業閘道"]
    E --> F["OAuth / mTLS<br/>授權後呼叫"]
```

### 四種可探索資源

| 類型 | 內容 | 找到之後做什麼 |
|:---|:---|:---|
| Agent Plugins | `plugin.json`，可包含技能和 MCP 設定 | 安裝整包能力 |
| Agent Skills | `SKILL.md` 和附屬檔案 | 需要時才載入該技能 |
| MCP Server | Server Card 說明傳輸方式和版本 | 連線並呼叫工具 |
| A2A 代理 | Agent Card，加上 `urn:air:…` 身分 | 委派多輪任務 |

技能的 `representativeQueries` 是搜尋排序的依據。寫法要像使用者真的會問的句子，不要只列功能名稱。

### 四項信任控制

| 控制 | 要回答的問題 | 可用機制 |
|:---|:---|:---|
| 身分與命名空間 | 發布者真的擁有這個名稱嗎？ | DNS、SPIFFE／SPIRE、W3C DID、ANS |
| 來源證明 | 描述在傳輸途中有沒有被改過？ | `trustManifest`（RFC 8785 加 JWS）、Sigstore |
| 描述與執行分開 | 看得到之後，誰可以真的呼叫？ | OAuth、mTLS、付款權杖 |
| 閘道政策 | 每次跨網域行為有沒有被檢查？ | 防外洩、限流、允許清單、稽核 |

### 一筆目錄長什麼樣子

欄位取自原文範例，值已改成示意內容：

```json
{
  "identifier": "urn:air:example.com:catalog:root",
  "displayName": "Example.com Enterprise AI Catalog",
  "type": "application/ai-catalog+json",
  "url": "https://example.com/.well-known/ai-catalog.json",
  "description": "對外公開的代理、工具與技能清單。",
  "tags": ["enterprise", "ai-catalog"],
  "publisher": {
    "identifier": "example.com",
    "displayName": "Example.com",
    "identityType": "dns"
  }
}
```

### 落地案例：SAP Agent Gateway

1. 需求暴增，造成庫存不足。
2. 採購人員在外部 AI 工具要求建立緊急詢價單。
3. SAP 閘道驗證身分和租戶權限，透過 A2A 在 SAP Ariba 起草。
4. 採購人員審閱並確認。
5. SAP Ariba 建立採購事件，回傳編號和連結。

第 4 步仍保留人工核准。探索和起草可以自動化，建立採購案則由人決定。

### 誰最需要跨目錄探索

有自己網域的企業，直接用 `/.well-known` 就夠了。真正有困難的是：

- 以 DNS 紀錄發布服務的大型組織。
- 網站、代理和卡片分散在不同平台的小店家。
- 只有 Email 或 GitHub 帳號、沒有網域的個人開發者。
- 醫療、金融、電信等有獨立登錄處的產業。

原文引用的論文為此提出四層模型：表示、探索、基礎設施、解析。文中的 NandaIndex 只是**研究範例**，不是必要服務，也不是 Google 背書的標準。

## 動手做

### 練習：查詢公開目錄，再替自己寫一份（60 分鐘）

1. 用公開的 GitHub Agent Finder 查詢能力：

```bash
curl -s -X POST "https://agentfinder.github.com/api/v1/search" \
  -H "Content-Type: application/json" \
  -d '{"query": {"text": "send email"}, "pageSize": 5}'
```

2. 從結果挑兩筆，記錄發布者、資源類型，以及有沒有信任資訊。
3. 只閱讀描述，**不要安裝或連線**。
4. 為自己的團隊寫一份目錄草稿，至少包含一個技能和一個 MCP Server。
5. 為每筆資源標記：誰能看到、誰能執行、由誰審核。

**完成標準**：每筆資源的「可見範圍」和「可執行範圍」都分開寫清楚。

> 查詢會把文字送到外部服務，請不要輸入公司機密。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 自己的資源搜尋不到 | 描述太抽象 | 補上真實問句當 `representativeQueries` |
| 用戶端讀不到清單 | 檔案位置錯誤，或沒有使用 HTTPS | 檢查 `/.well-known/` 路徑，並用 Lighthouse 的稽核檢查 |
| 找到同名的兩個工具 | 名稱可以冒用 | 以網域身分和簽章判斷，不看顯示名稱 |
| 代理自動用了陌生工具 | 探索後直接執行 | 所有外部呼叫都經過閘道與允許清單 |

## 限制與注意事項

- 標準仍在發展，端點和欄位可能改變。完整清單以 `agenticresourcediscovery.org` 為準。
- 本課程沒有逐一測試文中的公開 Finder。
- 簽章能證明內容沒被改過、由誰發布，**不能證明工具本身是安全的**。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：把 AI Agent 的演進比喻為早期網際網路（HTTP + HTML + DNS）的「Agentic Web 基礎建設時刻」，非常適合用於高階主管與企業架構師講座，解釋為何「能被找到，更要能被驗證」。

## 和其他教材的關係

**去重評估**：保留（互補）。將 M4 的視野從「呼叫單一企業 Agent（#04）」拉升到「跨雲、跨組織的聯邦式安全探索」。

## 討論題

**Podcast / 影片討論題**：
1. 文章提到「沒有信任的探索，只是擴大攻擊面」，這句話對企業導入外部 MCP Server 或 Skills 有什麼直接警訊？
2. 當 Google、AWS、Microsoft、SAP 與 Cisco 都選擇共用 ARD 與 AI Catalog 而不是各自圈地，這代表哪些市場機會已經成熟？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. AI Catalog 和 ARD 的關係是什麼？</summary>

AI Catalog 發布清單，ARD 建立在它上面，提供搜尋和跨服務轉介。

</details>

<details>
<summary>2. MCP Server 有正確簽章，就能直接使用嗎？</summary>

不能。簽章只證明來源和完整性，仍要經過授權和安全審查。

</details>

<details>
<summary>3. 為什麼描述和執行權限要分開？</summary>

讓夥伴能知道有這項能力，但只有獲授權的人可以真的呼叫。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #13 Antigravity CLI（agy）入門教學](./13_M3_2026-12-01_antigravity-cli-agy-tutorial.md) ｜ [#15 Gemini Enterprise Agent Platform 全景 →](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
