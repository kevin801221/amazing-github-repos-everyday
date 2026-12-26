---
id: "02"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 1 輪"
source_type: "Blog"
published_date: "2026-12-15"
title: "Google AI Studio 免費發布與資料分析"
original_title: "Google AI Studio: Publish more, see your data, track usage"
source_url: "https://developers.googleblog.com/publish-more-apps-google-ai-studio/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#02] Google AI Studio 免費發布與資料分析

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 1 輪 ｜ **來源**：Blog（2026-12-15）

- **完整標題**：`Google AI Studio: Publish more, see your data, track usage`
- **來源類型與日期**：Google Developers Blog（Mike Taylor-Cai，Product Manager，2026-12-15）
- **原始連結**：[https://developers.googleblog.com/publish-more-apps-google-ai-studio/](https://developers.googleblog.com/publish-more-apps-google-ai-studio/)

## 先講結論

- 符合條件的 Google Cloud Starter Tier 帳號，可以免費同時維持 **10 個**線上 App（原本是 2 個），而且不必綁帳單。
- Build 工作區內建 Firestore 檢視器，預設唯讀，要改時才逐欄編輯。
- App 分享或發布後自動開始統計流量、錯誤率、來源、裝置和國家。
- 三項更新合起來，補上「做出來之後怎麼知道有沒有人用、資料對不對」這一段。

## 背景與定位

**核心痛點與定位**：開發者與顧問團隊在 Google AI Studio 完成原型開發後，常受限於免費部署名額太少、無法直接檢視後端資料庫，以及發布後看不見實際使用量與錯誤率。2026 年 12 月 15 日的三項更新，直接把 AI Studio 推向「Prompt-to-Production」輕量一體化工作台。

## 重點整理

**三大核心更新**：

- **免費發布上限提高至 10 個 Cloud Run App**：符合條件的 Google Cloud Starter Tier 帳號，無須綁定帳單帳戶即可同時維持 **最多 10 個線上 App**（原為 2 個），方便同時並行多個客戶 Demo 與實驗專案。
- **內建 Cloud Firestore Database Viewer**：在 Build 工作區直接瀏覽 collections 與 subcollections，預設採唯讀檢視避免誤改；點選欄位即可依資料型態（timestamp、geopoint、boolean、map、array）進行安全行內編輯。
- **Published App Analytics**：上線即自動追蹤 **24 小時、7 天、14 天、30 天** 的流量與健康狀態，涵蓋總造訪數與尖峰時段、錯誤率時間軸、主要推薦來源（Referrers）、裝置比例（桌面／手機／平板）以及訪客國家分布。

## 深入解析

### 三項更新逐一拆解

#### 1. 免費發布 10 個 App

在 AI Studio 按下 **Publish**，App 就會部署到 Cloud Run 並取得公開網址。名額從 2 個變成 10 個，差別不只是數量：

| 以前（2 個名額） | 現在（10 個名額） |
|:---|:---|
| 要上新 Demo 就得先下架舊的 | 舊 Demo 可以留著給客戶回頭看 |
| 不敢為小實驗佔用名額 | 可以同時放兩三個版本比較 |
| 一班學員共用一個成果 | 每週作業都能保留線上版本 |

#### 2. Firestore Database Viewer

只要 App 使用 Cloud Firestore，Build 工作區就會出現 Database 檢視：

- 可以瀏覽 collection，並往下走到 subcollection。
- 文件預設以唯讀開啟，避免瀏覽時誤改線上資料。
- 點欄位就能直接編輯，並依型別提供控制項：timestamp、geopoint、boolean、map、array。

最實用的情境是**驗證表單**：送出一筆測試資料，立刻在旁邊看它有沒有寫進正確的 collection、型別對不對。

#### 3. Published App Analytics

| 指標 | 可以回答的問題 | 看到異常時先查什麼 |
|:---|:---|:---|
| 造訪數與尖峰時段 | 有沒有人用？什麼時候用？ | 尖峰是否剛好是你發通知的時間 |
| 錯誤率與時間軸 | 哪次改版之後開始壞？ | 對照 Versions 裡的修改時間 |
| 主要推薦來源 | 使用者從哪裡來？ | 分享連結是否放對地方 |
| 裝置比例 | 要不要優先做手機版？ | 用手機寬度重新檢查版面 |
| 國家分布 | 是不是目標客群？ | 是否有不明來源的流量 |

統計區間有 24 小時、7 天、14 天和 30 天。

### 從提示詞到可追蹤的 App

```mermaid
flowchart LR
    P["寫提示詞"] --> B["Build 產生 App"]
    B --> D["Firestore 檢視器<br/>確認資料寫入"]
    D --> U["Publish<br/>Cloud Run 網址"]
    U --> A["Analytics<br/>流量與錯誤"]
    A -->|"依數據修改"| P
```

### 什麼時候該離開 AI Studio

原文沒有給出搬遷門檻，以下是本課程的判斷建議：

| 訊號 | 建議 |
|:---|:---|
| 只有內部少數人試用，資料可以重建 | 留在 AI Studio |
| 需要自訂網域、CI/CD 或多環境 | 匯出到 GitHub，改用自管的 Cloud Run |
| 流程有多個步驟、需要人工核准 | 改用 ADK，見 #03 |
| 存放個資或受法規管制的資料 | 先過資安審查，再決定平台 |

## 動手做

### 練習：30 分鐘交付一個可追蹤的報名表

1. 在 AI Studio Build 輸入：「做一個工作坊報名頁，欄位有姓名、Email、想學的主題，資料存到 Firestore，送出後顯示感謝訊息。」
2. 同意啟用 Firestore，等它完成。
3. 送出三筆測試資料，其中一筆故意不填 Email。
4. 打開 Database 檢視，確認筆數、欄位型別，以及不完整的那筆有沒有被擋下。
5. 發布 App，用手機和電腦各開一次。
6. 打開 Analytics，確認看得到造訪數和裝置比例。

**完成標準**：能指出資料存在哪個 collection，並用 Analytics 說出一個具體的改善方向。

> 練習請用假資料。#17 的講者提醒，免費層的輸入可能被 Google 用來改善產品。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 發布時要求購買點數或綁帳單 | 帳號有其他計費專案，或不符合 Starter Tier 條件 | 確認帳號資格；#17 的講者就遇過這個情況 |
| 看不到 Database 檢視 | App 沒有使用 Firestore | 在提示詞明確要求把資料存到 Firestore |
| 欄位改不動 | 文件預設唯讀 | 點選欄位後再編輯 |
| Analytics 沒有數據 | App 還沒分享或發布 | 先發布，再開網址產生流量 |

## 限制與注意事項

- 名額只適用於「符合條件」的 Starter Tier 帳號，原文沒有列出完整條件。
- 原文沒有提供 Cloud Run 的用量上限，也沒有說明統計的延遲時間。
- 公開網址任何人都能開啟。沒有登入機制時，不要存放真實個資。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合用來示範「沒有後端與 DevOps 團隊也能在課堂 30 分鐘內交付可追蹤、有資料庫的小型 AI 應用」。

## 和其他教材的關係

**去重評估**：M2 應用層基準來源，與 #07（n8n 工作流串接）及 #12（模型成本路由）形成完整原型開發到最佳化光譜。

## 討論題

**Podcast / 影片討論題**：
1. 免費上線名額從 2 個放寬到 10 個並內建 Firestore 檢視與分析，對顧問或獨立開發者做概念驗證（PoC）的節奏有什麼影響？
2. 哪些類型的企業內部工具可以直接留在 AI Studio 發布，什麼規模才需要搬移到自管 Cloud Run 或 ADK？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 免費名額從幾個變成幾個？</summary>

從 2 個變成 10 個，限符合條件的 Starter Tier 帳號。

</details>

<details>
<summary>2. 為什麼 Firestore 檢視器預設唯讀？</summary>

避免瀏覽線上資料時誤改，要點選欄位才會進入編輯。

</details>

<details>
<summary>3. 改版後錯誤率上升，應該先看哪兩個地方？</summary>

Analytics 的錯誤時間軸，以及 Build 工作區的版本紀錄。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/publish-more-apps-google-ai-studio/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #01 Inside the Gemini Agent：跨終端雲端代理](./01_M1_2026-10-10_inside-the-gemini-agent.md) ｜ [#03 Google ADK 2.0 Graph Workflows 實戰 →](./03_M3_2026-12-19_google-adk-2-graph-workflows.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
