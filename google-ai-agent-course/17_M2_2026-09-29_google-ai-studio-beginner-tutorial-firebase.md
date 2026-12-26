---
id: "17"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 4 輪"
source_type: "YouTube"
published_date: "2026-09-29"
title: "Google AI Studio 端到端實作（含 Firebase）"
original_title: "Google AI Studio Tutorial for Beginners (2026): Build Apps for Free"
source_url: "https://www.youtube.com/watch?v=-jU3k4aqswQ"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#17] Google AI Studio 端到端實作（含 Firebase）

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 4 輪 ｜ **來源**：YouTube（2026-09-29）

- **完整標題**：`Google AI Studio Tutorial for Beginners (2026): Build Apps for Free`
- **來源類型與日期**：YouTube（`@jamesnocode`，2026-09-29，片長約 26 分鐘）
- **原始連結**：[https://www.youtube.com/watch?v=-jU3k4aqswQ](https://www.youtube.com/watch?v=-jU3k4aqswQ)

## 先講結論

- AI Studio 是給開發者的工作台：左手測提示詞（Playground），右手做 App（Build）。
- 先在 Playground 把模型、思考層級和輸出格式定下來，再開始做畫面。
- 好的測試要故意挑**做不到的情況**，例如三個人裡有兩個人互相不能抽到。
- 影片說免費上線 2 個 App，**2026-12-15 起已提高到 10 個**（見 #02）。

## 背景與定位

**核心痛點與定位**：許多學員只在 Google AI Studio 用純聊天測 Prompt，不熟悉 Thinking level、Structured outputs、Grounding 參數、Secrets 管理、接真實資料庫（Firebase）與發布實測的完整流程。

## 重點整理

**三段式實作架構**：

- **Part 1（00:36）**：Google AI Studio 介面導覽。
- **Part 2（02:24–13:33）**：Playground 核心參數（模型選擇、System Instructions、檔案上傳、Thinking level、Grounding、Structured outputs）與 API Key 用量；Build 工作區的 Edit tool、Code／Versions／Secrets 管理，以及 Share／GitHub／Export／Publish 流程。
- **Part 3（13:33–26:20）**：實戰打造 Secret Santa 交換禮物 App——故意測出「無解抽籤」邊界條件後整合 **Firebase** 真實資料庫與 Gemini 禮物建議，最後以訪客視角實測發布網址。

## 深入解析

### Gemini App 和 AI Studio 差在哪裡

| 比較 | Gemini App | Google AI Studio |
|:---|:---|:---|
| 給誰用 | 一般使用者 | 想做產品或調整參數的人 |
| 能調什麼 | 選模式、對話 | 模型、思考層級、輸出格式、工具 |
| 產出 | 答案 | 答案、程式碼、可發布的 App |
| 資料使用 | 依帳號設定 | **免費層的輸入可能用來改善產品** |

### Playground 參數速查

| 參數 | 作用 | 建議起點 |
|:---|:---|:---|
| Model | 選擇能力和速度 | 先用 Flash 系列 |
| System instructions | 固定角色和規則 | 寫不會變的規則 |
| Thinking level | 思考深度，影片中預設為中 | 簡單任務調低 |
| Grounding | 用 Google 搜尋查證，影片中預設開啟 | 需要最新資訊時才開 |
| Structured outputs | 強制輸出固定欄位 | 結果要給程式使用時必開 |
| Get code | 匯出目前設定的程式碼 | 測好之後再匯出 |

### Build 工作區

| 功能 | 用途 |
|:---|:---|
| Edit | 點選畫面元件，直接描述要怎麼改 |
| Annotate | 在畫面上圈出問題 |
| Versions | 還原到之前的版本 |
| Secrets | 保存金鑰，不寫在程式碼裡 |
| GitHub、ZIP、Antigravity | 匯出後繼續開發 |
| Share、Publish | 分享連結或公開上線 |

注意 **Share 會用到你的額度**：別人透過分享連結使用時，消耗的是你的用量。

### Secret Santa 專案拆解

```mermaid
flowchart LR
    A["輸入名單<br/>與互斥規則"] --> B{"有合法配對？"}
    B -->|"沒有"| C["說明無解"]
    B -->|"有"| D["寫入 Firebase"]
    D --> E["每人獨立連結"]
    E --> F["伺服器端 Gemini<br/>建議 3 個禮物"]
```

值得學的四個做法：

1. **先測無解的情況。** 三個人裡兩個互斥時沒有合法抽法，App 應該說明無解，不是一直轉圈。
2. **再測正常情況。** 用 6 人加 2 組互斥，確認結果都符合規則。
3. **每人只看到自己的結果。** 使用獨立連結，不在同一頁顯示所有配對。
4. **AI 呼叫放在伺服器端。** 金鑰不會出現在瀏覽器。

## 動手做

### 練習：做一個有規則的抽籤 App（75 分鐘）

1. 先手寫三組測試：有解、無解、只有一個人。
2. 在 Playground 開啟 Structured outputs，定義禮物建議的欄位：名稱、理由、價格範圍。
3. 到 Build 建立 App，提示詞包含互斥規則和「無解時要說明原因」。
4. 跑完三組測試，失敗就先修正再加功能。
5. 接上 Firebase，用無痕視窗打開兩個人的連結，確認看不到彼此的結果。
6. 匯出到 GitHub，搜尋程式碼裡有沒有金鑰。

**完成標準**：三組測試都正確，兩個連結互相看不到，程式碼沒有金鑰。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 有時抽到自己 | 規則只寫在提示詞 | 要求用程式檢查配對結果 |
| 改版後原本功能壞了 | 一次要求太多修改 | 從 Versions 還原，一次改一項 |
| 換瀏覽器資料就不見 | 只存在瀏覽器 | 接上 Firebase |
| 額度莫名減少 | 其他人透過 Share 使用 | 停止分享，或改用正式部署 |
| 猜得到別人的連結 | 連結使用流水號 | 改用難以猜測的隨機值，並檢查資料庫規則 |

## 限制與注意事項

- 影片錄製於 2026 年 9 月，介面、預設值和免費名額後來都有更新。
- 免費層請不要貼上公司機密或個資。
- 原影片沒有做完整的資安檢查，正式使用前要檢查 Firebase Security Rules。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：搭配 #02（12 月免費 10 個 Cloud Run App 與內建 Firestore Viewer／Analytics）一起作為 M2 實作藍圖，示範如何從零建出有資料庫的 AI Web App 並匯出至 GitHub。

## 和其他教材的關係

**去重評估**：保留（操作互補）。補足 #02 官方公告部落格以外的手把手 26 分鐘完整操作與邊界測試。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼先設好 **Structured outputs** 與 **Thinking level** 比反覆重寫 UI Prompt 更有價值？
2. 從 AI Studio 匯出到 GitHub 後，團隊該怎麼判斷何時該切進 IDE／ADK 開發？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼先測「三人兩人互斥」？</summary>

這是無解情況，可以確認 App 會說明原因，而不是產生錯誤配對。

</details>

<details>
<summary>2. 結果要給程式使用時，該開啟什麼？</summary>

Structured outputs，讓欄位固定。

</details>

<details>
<summary>3. 現在符合條件的帳號可以免費上線幾個 App？</summary>

10 個，影片中的 2 個是舊規則。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=-jU3k4aqswQ)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #16 LiteRT 桌面端三大硬體加速器實測](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) ｜ [#18 ADK 串流工具與非阻塞語音代理 →](./18_M3_2026-10-19_adk-streaming-voice-agent.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
