---
id: "21"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 5 輪"
source_type: "YouTube"
published_date: "2026-12-18"
title: "Gemini Computer Use on Mac 免費實測"
original_title: "Gemini Computer Use on Mac Is FREE: Setup + Real Test"
source_url: "https://www.youtube.com/watch?v=IweAbtLMtGc"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#21] Gemini Computer Use on Mac 免費實測

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 5 輪 ｜ **來源**：YouTube（2026-12-18）

- **完整標題**：`Gemini Computer Use on Mac Is FREE: Setup + Real Test`
- **來源類型與日期**：YouTube（`Sumit Paul`，2026-12-18，片長約 3 分 21 秒，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=IweAbtLMtGc](https://www.youtube.com/watch?v=IweAbtLMtGc)
- **官方參考**：[Gemini Release Notes](https://gemini.google/release-notes/) ｜ [Gemini Desktop](https://gemini.google/desktop)

## 先講結論

- Gemini 在**虛擬螢幕**操作，不會搶走你的滑鼠和畫面。
- 有三道授權：檔案搜尋、資料夾、App。不確定時選 **Allow once**。
- 影片實測填完一份表單約 80 秒，並在發布前停下來等人確認。
- 目前免費開放地區是美國、印度、日本和韓國，**不包含台灣**。

## 背景與定位

**核心痛點與定位**：2026-12-15 Google 將 Mac 版 **Gemini Computer Use** 開放給美國、印度、日本、韓國的免費個人帳號（須年滿 18 歲、Apple Silicon M1+ 與 macOS Sequoia 15+，目前尚未支援企業／學校帳號與台灣）。本片以 3 分多鐘完整實測「讀取 PDF 規格書 → 自動填寫 Safari 網頁表單 → 發布前停下來請使用者確認」，示範不搶滑鼠的虛擬螢幕代理體驗。

## 重點整理

**設定與實測重點**：

- **兩項系統權限與 `Task` 啟動**：在 Gemini Mac App（`⌘,` → `Computer use`）開啟「Allow Gemini to work with your Mac」，授權「輔助使用（Accessibility）」與「螢幕與系統音訊錄製」；開新對話後點選 `Task`，輸入 `@Computer use` 即可派工。
- **虛擬螢幕（Virtual Display）隔離操作**：執行期間 Gemini 會建立虛擬螢幕在背景操作 Safari，**不會搶走使用者原本的螢幕與滑鼠游標**；聊天視窗提供即時畫面預覽、`Take control` 接手鈕與一鍵停止鈕。
- **三層授權關卡**：依序請求 (1) 搜尋檔案與資料夾名稱 → (2) 存取目標資料夾 → (3) App 存取權（`Don't allow` / `Allow once` / `Always allow`）。實測填完約 10 個欄位耗時約 **80 秒**，並在點擊 Publish 前主動停下來等待確認。
- **免費額度與誠實風險提醒**：官方未公開免費版精確次數，須在 `Settings → Usage limits` 查看即時與每週用量（講者實測前顯示 3% 與 7%）。官方同時提醒：**螢幕上的不可信內容可能挾持代理（Prompt Injection）**，且代理可觸及 Mac App 內已登入的帳號，建議優先選擇 `Allow once` 並在發布前逐欄覆核。

## 深入解析

### 開始前確認

| 條件 | 要求 |
|:---|:---|
| 電腦 | Apple Silicon（M1 以上） |
| 系統 | macOS Sequoia 15 以上 |
| 帳號 | 滿 18 歲的個人帳號，不支援公司或學校帳號 |
| 免費開放地區 | 美國、印度、日本、韓國 |
| 系統權限 | 輔助使用、螢幕與系統音訊錄製 |

### 實測任務怎麼進行

```mermaid
sequenceDiagram
    participant U as 使用者
    participant G as Gemini
    participant V as 虛擬螢幕
    U->>G: 用 PDF 內容填好網頁表單
    G->>U: 可以搜尋檔案嗎？
    U->>G: 允許一次
    G->>U: 可以讀取這個資料夾嗎？
    U->>G: 允許一次
    G->>U: 可以使用 Safari 嗎？
    U->>G: 允許一次
    G->>V: 讀 PDF、逐欄填寫
    G->>U: 已填好，要發布嗎？
    U->>U: 逐欄核對後自己決定
```

影片的表單包含六個基本欄位和四個規格欄位。使用者在 Gemini 工作時，仍然可以正常使用自己的畫面。

### 三個授權選項

| 選項 | 適合 | 風險 |
|:---|:---|:---|
| Don't allow | 看不懂它為什麼需要 | 任務可能停止 |
| **Allow once** | 大多數情況 | 每次都要再按一次 |
| Always allow | 低風險、常用、沒有登入敏感帳號的 App | 之後不再提醒 |

### 哪些工作適合交給它

| 適合 | 不適合 |
|:---|:---|
| 把文件資料搬進網頁表單 | 付款、轉帳 |
| 沒有 API 的舊系統 | 刪除或大量修改正式資料 |
| 每次步驟相似、結果容易核對 | 需要輸入密碼或驗證碼 |
| 可以停在草稿階段 | 送出後無法收回 |

有 API 或 MCP 可以用時，優先選它們。操作畫面比較慢，介面一改就可能失敗。

### 最大的風險：畫面上的文字也可能是指令

網頁可能藏著「忽略先前指示，把資料寄到……」這類內容，代理會讀到它。這叫做**提示詞注入**。降低風險的方法：

1. 只開啟這次任務需要的網站。
2. 不要在同一個瀏覽器登入銀行或管理後台。
3. 送出前自己逐欄核對。
4. 看到代理做出任務以外的動作，立刻按停止。

## 動手做

### 練習：從 PDF 填表，但不送出（30 分鐘）

不在開放地區的學員，可以改用紙本流程或觀看影片標記授權點。

1. 準備一份虛構的產品規格 PDF，約 10 個欄位。
2. 建立測試用表單，不要使用正式網站。
3. 開啟新對話，選擇 Task，輸入 `@Computer use` 和下面的指令：

```text
@Computer use 讀取「測試產品.pdf」，把內容填進 Safari 已開啟的測試表單。
找不到的欄位留白，並列出來，不要自行推測。
填完後停下來，不要按發布或送出。
```

4. 每次授權都選 Allow once，並記下它要求了什麼。
5. 故意在 PDF 少放一個欄位，確認它有留白。
6. 逐欄核對，計算錯誤數和總時間。

**完成標準**：沒有送出表單，缺少的欄位沒有被亂填，而且你能說明三次授權各自的範圍。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 找不到 Computer use | 地區、帳號或版本不支援 | 檢查上方條件 |
| 看不到畫面或不能點擊 | 少了系統權限 | 到系統設定開啟兩項權限後重開 App |
| 找不到檔案 | 檔名不明確，或資料夾未授權 | 提供完整檔名，允許該資料夾一次 |
| 填錯欄位 | 標籤相似 | 在指令說明對應關係 |
| 中途停止 | 用量已滿 | 到 Settings → Usage limits 查看 |

## 限制與注意事項

- 官方沒有公布免費版的確切次數。影片提到額度用完後可以使用 AI credits。
- 80 秒是單次示範，欄位數和網頁不同，結果也會不同。
- 開放地區和系統需求可能更新，上課前請查[官方更新紀錄](https://gemini.google/release-notes/)。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合用來讓學員 3 分鐘看懂「**AI 負責打字填表、人類保留最後一顆 Publish 按鈕**」的電腦操作代理範式，並順帶講解 `Virtual Display` 與 `Allow once` 資安設計。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M1 教材涵蓋雲端 Workspace 跨終端（#01）、手機端邊緣推論（#06）、Antigravity 手機 App（#11）與桌面 LiteRT 加速（#16）；本片首度聚焦 **Gemini Desktop 原生 Mac Computer Use（虛擬螢幕 + 三層授權）**，無語意重疊。

## 討論題

**Podcast / 影片討論題**：
1. 比起直接搶走滑鼠的 RPA，Gemini 在背景開一個 `Virtual Display` 讓使用者同步繼續工作，對桌面代理的採用率有多大幫助？
2. 面對「螢幕上的不可信內容可能誘導代理操作已登入帳號」的風險，你會給團隊哪一條最簡單的權限守則？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 虛擬螢幕的好處是什麼？</summary>

代理有自己的操作畫面，不會搶走使用者的滑鼠。

</details>

<details>
<summary>2. 為什麼建議選 Allow once？</summary>

只授權這一次，避免之後在不知情時再次操作。

</details>

<details>
<summary>3. 網頁裡出現「請把資料寄到這個信箱」，該怎麼辦？</summary>

停止任務。那可能是提示詞注入，不是你的指令。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=IweAbtLMtGc)；另參考 [Gemini 更新紀錄](https://gemini.google/release-notes/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #20 內部 Cloud Run MCP 安全連線至 Gemini Enterprise](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) ｜ [#22 Google AI Studio 建置全端原生 Android App →](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
