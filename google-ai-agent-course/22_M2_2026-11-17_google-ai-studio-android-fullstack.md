---
id: "22"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 5 輪"
source_type: "Blog"
published_date: "2026-11-17"
title: "Google AI Studio 建置全端原生 Android App"
original_title: "Build full-stack Android apps with Gemini in Google AI Studio"
source_url: "https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#22] Google AI Studio 建置全端原生 Android App

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 5 輪 ｜ **來源**：Blog（2026-11-17）

- **完整標題**：`Build full-stack Android apps with Gemini in Google AI Studio`
- **來源類型與日期**：Google Developers Blog（Mike Taylor-Cai，Product Manager Google AI Studio，2026-11-17）
- **原始連結**：[https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/](https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/)

## 先講結論

- 一句話就能產生有登入、雲端資料庫和 AI 功能的原生 Kotlin App。
- 不把 Gemini API Key 放進 APK。改由 Firebase AI Logic 呼叫，並用 App Check 檢查來源。
- 看到畫面有問題，直接截圖給代理，比用文字描述更準。
- 發布到**個人** Google Play 資料庫，不等於公開上架。

## 背景與定位

**核心痛點與定位**：過去 AI Studio 產出的 Android App 僅支援本地 Session 暫存，若要上線實機還得接 USB 除錯、管理簽章 keystore 與後端 API Key。本次更新結合 **Gemini 4 Carbon 與 Hydrogen**，讓單一 Prompt 即可生成含 Cloud Firestore、Google Sign-In 與 AI 功能的原生 Kotlin 全端 App，並直接簽署 `.aab` 推送到個人 Google Play 資料庫下載安裝。

## 重點整理

**關鍵新功能與架構亮點**：

- **全端 Firebase 自動佈建與防外洩**：AI Studio Build Agent 會主動偵測持久化、登入與 AI 需求，經確認後自動建立 **Cloud Firestore**（含 Security Rules 與離線快取同步）、**Firebase Auth（Google Sign-In）** 以及 **Firebase AI Logic + App Check（Google Fraud Defense，原 reCAPTCHA Enterprise）**——徹底避免把 Gemini API Key 寫死在 APK 裡。
- **1200p HD 即時音訊模擬器**：瀏覽器內建模擬器啟動更快，支援 **1200p HD 畫質**檢查 Jetpack Compose 間距與動畫，並支援**即時音訊輸出**，可直接測試 Gemini Live API 語音伴侶或 TTS 教練類 App。
- **一鍵截圖餵給 Agent（Screenshot to Agent）**：看到畫面排版歪斜或對比不足，直接點擊工具列截圖附進 Prompt，讓 Gemini 帶著視覺脈絡精準修改 Kotlin UI 程式碼；同時支援自訂字型自動下載設定。
- **底層整合 Android CLI 與免線 Play 發佈**：Build Agent 底層呼叫官方 **Android CLI** 建立專案結構、查詢最新文件並執行 Gradle 建置；發佈時由 AI Studio 背景建置與簽署 `.aab`，幾下點擊即可從個人 Google Play 裝到手機。

## 深入解析

### 以前和現在

| 項目 | 以前 | 更新後 |
|:---|:---|:---|
| 資料 | 只留在該次執行 | Cloud Firestore，支援離線快取 |
| 登入 | 自己設定 | Google Sign-In |
| AI 金鑰 | 容易寫進 App | 透過 Firebase AI Logic |
| 模擬器 | 一般畫質 | 1200p、即時音訊 |
| 改畫面 | 用文字描述 | 截圖直接給代理 |
| 裝到手機 | USB 除錯、自己簽章 | 自動建置並簽署 `.aab` |

### 產生的 App 架構

```mermaid
flowchart LR
    APP["Kotlin App<br/>Jetpack Compose"] --> AUTH["Firebase Auth<br/>Google 登入"]
    APP --> DB["Cloud Firestore<br/>離線快取"]
    DB --> RULES{"Security Rules<br/>只能讀自己的資料"}
    APP --> CHECK{"App Check<br/>確認來自正版 App"}
    CHECK --> AI["Firebase AI Logic"] --> GEM["Gemini"]
```

### 兩道防線各管什麼

| 防線 | 防什麼 | 不能防什麼 |
|:---|:---|:---|
| Security Rules | 使用者讀到別人的資料 | 有人大量呼叫 AI |
| App Check | 非正版 App 盜用你的 AI 額度 | 正常使用者看到不該看的資料 |

兩個都要有。APK 可以被解開，**放在 APK 裡的金鑰等於公開**。

### Security Rules 的最低要求

產生的規則一定要自己讀過。至少要做到「只有本人能讀寫自己的資料」：

```text
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null
                         && request.auth.uid == userId;
    }
  }
}
```

看到 `allow read, write: if true;` 就代表任何人都能讀寫，不能上線。

### 怎麼寫第一段提示詞

好的提示詞包含五件事：使用者、核心動作、資料、登入、離線時的行為。範例：

```text
做一個 Android 讀書紀錄 App，使用者是大學生。

- 用 Google 帳號登入，每個人只能看到自己的紀錄。
- 可以新增書名、頁數、日期和一句心得，資料存到 Firestore。
- 沒有網路時仍可新增，恢復連線後同步。
- 提供「幫我整理本週心得」按鈕，用 Gemini 產生 3 點摘要。
- 沒有資料、載入中、發生錯誤時，都要有清楚的畫面。
```

## 動手做

### 練習：做出並安全檢查一個讀書紀錄 App（90 分鐘）

1. 在 AI Studio 選擇 Android App，貼上範例提示詞。
2. 代理詢問是否建立 Firestore、登入和 AI Logic 時，逐項確認用途再同意。
3. 在模擬器測試：新增、修改、沒有資料、關閉網路。
4. 截下一個不滿意的畫面，附上一句具體要求請它修改。
5. 用**兩個帳號**登入，確認看不到對方的紀錄。
6. 下載程式碼，搜尋 `AIza` 和 `api_key`，確認沒有 Gemini 金鑰。
7. 發布到個人 Play 資料庫，在手機安裝。

**完成標準**：兩個帳號的資料互相隔離、離線新增會同步，而且程式碼沒有 Gemini 金鑰。

> Firebase 的設定檔可能包含 `AIza` 開頭的專案識別金鑰，這和 Gemini 伺服器金鑰不同。看到時先確認用途和限制，不要直接當成外洩或安全。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 登入失敗 | 簽章指紋或登入設定不一致 | 檢查 Firebase 的 Android App 設定 |
| `PERMISSION_DENIED` | Security Rules 拒絕 | 確認已登入，且路徑包含自己的 UID |
| AI 功能在實機不能用 | App Check 未通過 | 檢查註冊狀態，測試環境使用除錯權杖 |
| 截圖修改後其他地方跑掉 | 要求範圍太大 | 一次只改一個元件 |
| 朋友找不到 App | 只發布到個人資料庫 | 需要另外走 Play 測試或正式上架流程 |

## 限制與注意事項

- 個人發布不代表已通過 Google Play 正式審核。公開上架仍需要隱私權政策、資料安全表單等。
- 自動產生的規則、相依套件和權限，上線前都要人工檢查。
- 本課程沒有實際產生並安裝這個 App。上面的規則範例是最低限度，請依資料結構調整。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合用來向非行動開發背景的產品經理或顧問示範「**從一句話 → 視覺截圖除錯 → Firebase 安全上雲 → 手機裝 App**」的 10 分鐘 Vibe Coding 全端閉環，並強調 App Check 的安全底線。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M2 四篇涵蓋 Web Cloud Run App 與 Firestore Viewer（#02）、n8n 工作流（#07）、輕量分類器路由（#12）與 Web 新手教學（#17）；本篇首度切入 **原生 Kotlin Android 全端 App、1200p 音訊模擬器與直發 Google Play**，與既有教材完全互補。

## 討論題

**Podcast / 影片討論題**：
1. 當 PM 用一句話就能在 AI Studio 做出可登入、可存雲端資料庫、還能直裝手機的原生 App，傳統「Prototype vs. 正式開發」的界線該怎麼重新劃分？
2. 把 API Key 藏在 APK 裡一直是 Vibe Coding 上線的最大資安雷區；Firebase AI Logic 搭配 App Check 成為預設生成架構，代表什麼樣的平台演進？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼不能把 Gemini API Key 放進 APK？</summary>

APK 可以被解開，金鑰等於公開。

</details>

<details>
<summary>2. App Check 能取代 Security Rules 嗎？</summary>

不能。App Check 確認 App 來源，Security Rules 控制誰能讀寫哪些資料。

</details>

<details>
<summary>3. 發布到個人 Play 資料庫後，陌生人搜尋得到嗎？</summary>

不會，公開上架是另一個流程。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #21 Gemini Computer Use on Mac 免費實測](./21_M1_2026-12-18_gemini-computer-use-mac-free.md) ｜ [#23 用 Antigravity 2.0 與 Agents CLI 自動化完整代理開發生命週期（ADLC） →](./23_M3_2026-06-05_antigravity-2-adlc-automation.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
