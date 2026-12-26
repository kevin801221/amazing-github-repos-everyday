---
id: "07"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 2 輪"
source_type: "YouTube"
published_date: "2026-12-01"
title: "n8n Agents 搭配免費 Gemini API 避坑"
original_title: "n8n Agents Tutorial: Free Setup With Gemini (2026)"
source_url: "https://www.youtube.com/watch?v=66L0WM9-hY4"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#07] n8n Agents 搭配免費 Gemini API 避坑

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 2 輪 ｜ **來源**：YouTube（2026-12-01）

- **完整標題**：`n8n Agents Tutorial: Free Setup With Gemini (2026)`
- **來源類型與日期**：YouTube（`@BuildThenBreak`，2026-12-01，實測環境 n8n 2.49.8 Docker Self-Hosted）
- **原始連結**：[https://www.youtube.com/watch?v=66L0WM9-hY4](https://www.youtube.com/watch?v=66L0WM9-hY4)（延伸討論串：[n8n Community Thread](https://community.n8n.io/t/n8n-agents-preview-on-a-free-gemini-key-7-places-it-stopped-me-and-the-fix-for-each/333041)）

## 先講結論

- n8n 新的 **Agents（Preview）** 是獨立專區，和舊的 AI Agent 節點不同，可以掛工作流程、技能、排程和 API。
- 免費 Gemini Key 就能做出可用的業務代理，但有 7 個地方會卡住。
- 最常見的順序錯誤：要**先發布工具工作流程，再發布代理**。
- API 通道**預設沒有驗證**，放到公開網路前一定要處理。

## 背景與定位

**核心痛點與定位**：n8n 新推出的 **Agents（Preview）專區** 不同於傳統節點式的 AI Agent node，可整合工作流作為工具、掛載 Skills 並提供 API／排程與 Slack／Telegram／Teams 等通道。但實務上用免費 Gemini API Key（Gemini 3.5 Flash Lite）自架測試時，有許多容易卡關的細節。

## 重點整理

**實作流程與 7 個常見卡關避坑清單**：

- **範例場景**：打造能評估潛在客戶、呼叫報價計算工作流（以頁面數與是否支援線上訂購計算測試報價）、依據 Skill 撰寫提案信件並支援排程與 API 回覆的 Agent。
- **7 個必避踩坑**：(1) n8n 可能自動選到舊的無效憑證，需在 Model → Google 手動確認 Key；(2) **工具工作流必須以「When Executed by Another Workflow」觸發器開頭**，否則不會出現在清單；(3) 網頁搜尋預設關閉（需另設 Brave Search 或 SearXNG 憑證）；(4) **跨會話記憶需要 OpenAI Embedding 憑證**（目前測試畫面無 Gemini 選項，僅單次對話內記憶可用 Gemini）；(5) Docker 內顯示埠號為 5678，外部呼叫須改用主機映射埠號（如 5682）；(6) 未 Publish 前測試聊天可用，但 API 與排程不會啟動；(7) **必須先發布工具工作流，才能發布 Agent**。
- **Token 耗用實測參考**：作者自測單次排程約 2,900 tokens、API 呼叫約 5,900 tokens、測試對話約 27,000 tokens（實際額度依 Google 免費層級變動）。

## 深入解析

### 成品長什麼樣子

講者做的是小型網頁公司的業務助理：

```mermaid
flowchart LR
    L["客戶需求"] --> A["Lead Assistant<br/>Gemini 3.5 Flash Lite"]
    A -->|"需要報價時"| W["報價工作流程<br/>固定公式"]
    A -->|"需要寫信時"| S["提案信技能"]
    T1["聊天測試"] --> A
    T2["排程"] --> A
    T3["API"] --> A
```

| 能力 | 怎麼做到 | 實測結果 |
|:---|:---|:---|
| 判斷客戶熱度 | 寫在代理的 Instructions | 預算 12,000 美元、本週要開始 → Hot |
| 計算報價 | 呼叫另一個工作流程 | 8 頁加線上訂購 → 6,200 美元、5 週 |
| 寫提案信 | 載入技能 | 大致照格式，但多加了主旨 |
| 自動執行 | 每兩分鐘排程 | 發布後才會啟動 |

### 報價工具只有兩個節點

1. 觸發器：**When Executed by Another Workflow**，輸入 `pages`（數字）和 `online_orders`（布林值）。
2. Edit Fields：兩個欄位。

```text
quote_usd      = {{ $json.pages * 400 + ($json.online_orders ? 3000 : 0) }}
delivery_weeks = {{ Math.ceil($json.pages / 3) + ($json.online_orders ? 2 : 0) }}
```

驗算：8 頁含線上訂購＝8 × 400 ＋ 3,000 ＝ 6,200 美元；`ceil(8/3) + 2` ＝ 5 週。這些是測試價格，不是真實報價。

**數字由公式算，模型只負責決定何時呼叫。** 報價不會因為模型心情而改變，出錯時也查得到原因。

### 7 個卡關點與修法

| # | 看到什麼 | 原因 | 修法 |
|:---:|:---|:---|:---|
| 1 | `API key not valid` | n8n 自動選了第一把 Google 憑證，剛好是舊的 | Model → Google，手動選正確憑證 |
| 2 | `No workflows available` | 只列出以指定觸發器開頭的工作流程 | 改用 When Executed by Another Workflow |
| 3 | 代理不會搜尋網頁 | 預設關閉 | 設定 Brave Search 或 SearXNG |
| 4 | 跨會話記憶要求 OpenAI 憑證 | 需要 Embedding，畫面上沒有 Gemini 選項 | 接受只有單次對話記憶，或另備憑證 |
| 5 | API 連不上 5678 埠 | 顯示的是容器內的埠 | 改用 `docker run -p` 對外開的埠 |
| 6 | API 回 404 `No published agent with this URL` | 代理還沒發布 | 測試聊天可用，不代表已上線 |
| 7 | `Publish the workflows first` | 工具工作流程還沒發布 | 先發布工具，再發布代理 |

### 影片另外提醒的三件事

- **API 沒有驗證**：Authentication 預設是 None，知道網址的人都能傳訊息給代理。
- **工具可以要求核准**：設定頁有 Require approval 開關，打開後會暫停等人同意。有副作用的工具都應該打開。
- **技能是引導，不是強制**：要求「剛好四行」，代理還是多加了主旨。格式必須準確時，要用程式檢查。

### Token 用在哪裡

| 執行方式 | 約略用量 |
|:---|---:|
| 一次排程 | 2,900 |
| 一次 API 呼叫 | 5,900 |
| 5 則訊息的測試聊天 | 27,000 |

社群回覆指出，聊天比較貴主要是因為**每一輪都會重送整段對話**。系統提示保持精簡、每位客戶開新會話，可以減緩成長。

每兩分鐘跑一次、每次 2,900 Token，一天就是 720 次、約 209 萬 Token。測試完記得**取消發布**。

## 動手做

### 練習：做一個不會亂報價的業務助理（60 分鐘）

1. 建立報價工作流程，用上面的公式，先單獨測試三組輸入。
2. 建立代理，指定 Gemini 憑證，寫下 Hot／Warm／Cold 的判斷標準。
3. 掛上報價工作流程，在說明欄寫清楚「什麼時候該呼叫」。
4. 先發布工作流程，再發布代理。
5. 為 API 加上驗證，確認沒帶憑證的請求會被拒絕。
6. 送 5 筆客戶資料，比對代理說的金額和公式是否一致。
7. 到 Sessions 查看每次的 Token，完成後取消發布。

**完成標準**：5 筆報價和公式完全相同，且未授權的 API 請求被擋下。

## 常見問題與排查

除了上面的 7 點，課堂上還常遇到：

| 狀況 | 處理方式 |
|:---|:---|
| 代理不呼叫工具，自己亂報價 | 在 Instructions 寫明「報價一律使用工具」，並改善工具說明 |
| 工作流程太多，選錯 | 為工具工作流程加上固定前綴，例如 `tool_` |
| 額度很快用完 | 檢查是否有忘記關閉的排程 |

## 限制與注意事項

- 測試環境是 n8n 2.49.8 自架 Docker 版，功能仍是 Preview，畫面和限制可能已改變。
- 影片使用全部未發布的 n8n 副本測試，避免真的寄出信件。學員練習也應該這樣做。
- 免費額度由 Google 決定，會隨時間調整。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：非常適合給非工程學員或低程式碼團隊當作「n8n + Gemini 避坑檢核表」，尤其「跨會話記憶限制」與「先發布工具再發布 Agent」能省下大量課堂除錯時間。

## 和其他教材的關係

**去重評估**：保留（互補）。相較於 #02 的純 Google AI Studio 生態，本篇補足開源自架低程式碼平台串接免費 Gemini API 的實戰細節。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼在低程式碼平台上，作者反而建議把「計算報價」抽成獨立確定性工作流，而不是交給 LLM 自己心算？
2. 面對「跨會話記憶仍綁定特定 Embedding 供應商」的現實，導入混合模型架構時該如何評估資料流與合規？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼有 15 個工作流程，清單卻是空的？</summary>

代理只能使用以 When Executed by Another Workflow 觸發器開頭的工作流程。

</details>

<details>
<summary>2. 發布順序是什麼？</summary>

先發布工具工作流程，再發布代理。

</details>

<details>
<summary>3. 把 API 放到公開伺服器前，最重要的一步是什麼？</summary>

開啟驗證，或在反向代理擋下未授權請求，因為預設是 None。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=66L0WM9-hY4)；另參考 作者在 [n8n 社群的整理與回覆](https://community.n8n.io/t/n8n-agents-preview-on-a-free-gemini-key-7-places-it-stopped-me-and-the-fix-for-each/333041)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #06 Google AI Edge Gallery 地端結構化決策](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) ｜ [#08 google/adk-recipes 三層式 Repo 導覽 →](./08_M3_2026-10-15_google-adk-recipes-tour.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
