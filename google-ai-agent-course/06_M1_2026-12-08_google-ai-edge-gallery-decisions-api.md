---
id: "06"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 2 輪"
source_type: "Blog"
published_date: "2026-12-08"
title: "Google AI Edge Gallery 地端結構化決策"
original_title: "On-device structured decisions in Google AI Edge Gallery"
source_url: "https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#06] Google AI Edge Gallery 地端結構化決策

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 2 輪 ｜ **來源**：Blog（2026-12-08）

- **完整標題**：`On-device structured decisions in Google AI Edge Gallery`
- **來源類型與日期**：Google Developers Blog（Google AI Edge Team & Android ML Team，2026-12-08）
- **原始連結**：[https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)

## 先講結論

- 很多判斷只需要「是不是、選哪個、幾分」，不需要模型寫一段文字。
- 決策模型只做**一次前向計算**，就替預先定義的選項打分數，不逐字產生 JSON。
- Android 用 ML Kit，其他平台用 MediaPipe。兩條路都能離線執行，沒有雲端 Token 費用。
- 回傳的信心分數可以當分流依據：有把握的在手機處理，沒把握的才送雲端。

## 背景與定位

**核心痛點與定位**：許多即時互動控制與裝置端合規檢查（例如遊戲操控、拍照前資格確認、敏感影像篩檢）如果都呼叫雲端 LLM 逐字生成 JSON，會面臨延遲過高、耗電、需要連網與隱私外洩風險。Google 推出 **單次前向傳播（Single-Pass）地端結構化決策模型**，直接對預定義選項給出校準後機率、連續分數與信心值，免除逐 Token 解碼成本。

## 重點整理

**技術架構與量化表現**：

- **雙技術堆疊**：Android 平台採用 **ML Kit GenAI Decisions API（Alpha）**，透過 Android AICore 呼叫系統共用的 Gemini Nano（基於 Gemma 4），**APK 零額外模型體積增加**且支援 NPU／TPU 加速與 OTA 模型更新；跨平台（iOS、macOS、Windows、Linux、Web、Python、Flutter）則透過 **MediaPipe Decision Maker task**（底層 LiteRT）執行輕量 `.litertlm` 模型（如 EmbeddingGemma 2：270M 文字／440M 圖文／740M 影音、Gemma 4 E2B/E4B，以及 Laya、GLiNER2.5-Decide）。
- **三大決策原語與效能**：單次 `DecisionRequest` 可同時評估 `BooleanQuestion`、`ChoiceQuestion` 與 `ScoreQuestion`，零輸出 Token。官方數據指出單次評分比多 Token 文字生成 **快 3.8 倍至 5.5 倍**，且 **節省超過 50% 能耗**，並回傳 0 到 1 的校準信心分數（方便將低信心個案導流給雲端 Gemini Decisions API）。
- **三大實戰展示（Decision Lab）**：**AI Dino Run**（60 FPS 即時評分跳躍／蹲下／衝刺／等待）、**Photo Check**（本機端以自然語言規則即時檢驗證件照或收據清晰度與穩定度並自動拍照）、**Video Moment Finder**（在快取的 EmbeddingGemma 2 影片向量上以近零延遲排序動作片段）。
- **同場新增功能**：支援透過 Hugging Face 連結與 QR Code 直接在手機 App 試玩模型、iOS 27 以上支援 Apple Neural Engine（ANE）背景索引，以及在對話列輸入 `/` 快速呼叫本機 Agent Skills。

## 深入解析

### 決策和生成的差別

| 比較 | 請 LLM 產生 JSON | 單次決策模型 |
|:---|:---|:---|
| 計算方式 | 逐 Token 產生 | 一次算完所有選項分數 |
| 輸出 Token | 有 | **0** |
| 格式錯誤 | 可能出現，要驗證和重試 | 選項是預先定義的，沒有格式問題 |
| 信心程度 | 通常沒有可靠數字 | 有校準後的機率與 0 到 1 的信心分數 |
| 適合 | 開放式回答、解釋、摘要 | 分類、閘門、排序、即時控制 |

官方數據：在 Android 上，單次評分比多 Token 文字生成**快 3.8 到 5.5 倍**，並**節省超過 50% 能耗**。預熱後的單題文字判斷，在多數裝置上可在數百毫秒內完成。

### 三種問題型態

| 型態 | 問法 | 例子 |
|:---|:---|:---|
| `BooleanQuestion` | 是或不是 | 照片裡只有一個人嗎？ |
| `ChoiceQuestion` | 從清單選一個 | 恐龍該跳、蹲、衝刺還是等待？ |
| `ScoreQuestion` | 依標準打分 | 收據清晰度幾分？ |

多個問題可以放進同一個 `DecisionRequest`，共用同一份脈絡，一次算完。

### 選哪一套

```mermaid
flowchart TD
    A{"只做 Android？"} -->|"是"| B["ML Kit GenAI Decisions API<br/>Gemini Nano，由系統管理"]
    A -->|"否，或要自己選模型"| C["MediaPipe Decision Maker<br/>.litertlm 模型"]
    B --> D{"信心夠高？"}
    C --> D
    D -->|"是"| E["在裝置上直接處理"]
    D -->|"否"| F["送雲端 Gemini Decisions API"]
```

| 比較 | ML Kit（Android） | MediaPipe Tasks |
|:---|:---|:---|
| 平台 | Android | iOS、macOS、Windows、Linux、Web、Python、Flutter |
| 模型 | 系統共用的 Gemini Nano（以 Gemma 4 為基礎） | EmbeddingGemma 2、Gemma 4 E2B／E4B、Laya、GLiNER2.5-Decide |
| App 體積 | 不增加模型體積 | 要自己處理模型檔 |
| 更新 | 由 Android AICore 推送 | 自己更新 |
| 階段 | Alpha | 依官方文件 |

**MediaPipe 的模型怎麼挑**

- **EmbeddingGemma 2**（270M 文字、440M 圖文、740M 影音）：要最快的速度。
- **Gemma 4 E2B／E4B**：規則多、需要一點推理。
- **Laya、GLiNER2.5-Decide**：只處理文字，而且要輕量。

`prewarm` 會先把選項算好放著，選項很多時，正式判斷仍然很快。`evaluateJson` 可以直接讀取 Jev 格式和 OpenAI 的 `json_schema`。

### 三個示範教了什麼

| 示範 | 做法 | 可以搬到哪裡用 |
|:---|:---|:---|
| **AI Dino Run** | 60 FPS 遊戲中，每次替四個動作打分 | 即時控制、輔助操作 |
| **Photo Check** | 用日常語言寫規則，全部通過就自動拍照 | 證件照、收據、工地檢查 |
| **Video Moment Finder** | 對已快取的影片向量做動作排序 | 監視畫面檢索、教學影片找片段 |

Photo Check 還加了**清晰度和晃動檢查**。模型說「合格」不代表畫面沒有糊掉，所以模型判斷外面還是要有傳統程式把關。

### 同場更新

- 掃描 Hugging Face 的 QR Code，就能在手機開啟相容的 `.litertlm` 模型。
- iOS 27 以上可使用 Apple Neural Engine 在背景建立索引。
- 在聊天列輸入 `/` 就能選用本機技能。

## 動手做

### 練習：設計一個「先地端、後雲端」的檢查流程（45 分鐘）

1. 在手機安裝 Google AI Edge Gallery，打開 Decision Lab 的 Photo Check。
2. 為「可報帳的收據」寫 5 條日常語言規則，例如「看得到總金額」「四個角都在畫面內」。
3. 準備 20 張測試照片：10 張合格、10 張不合格，至少包含模糊、反光和裁切。
4. 記錄每張的判斷結果和信心分數。
5. 選一個信心門檻，計算三個數字：直接在手機完成的比例、誤放行數、誤擋數。

**完成標準**：能用數字說明門檻為什麼設在這裡，以及哪些照片應該送雲端或人工。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 第一次判斷特別慢 | 模型還沒預熱 | 進入畫面時先呼叫 `prewarm` |
| 畫面模糊仍判定通過 | 只問了內容，沒檢查品質 | 加上清晰度和晃動檢查 |
| 分數都落在中間 | 規則太模糊，或一題問兩件事 | 拆成單一條件的問題 |
| 裝置不支援 | 沒有 AICore 或 Gemini Nano | 改走 MediaPipe，或退回雲端 |

## 限制與注意事項

- ML Kit GenAI Decisions API 是 **Alpha**，介面可能改變，正式上線前要評估。
- 3.8 到 5.5 倍和省電 50% 是官方測試數據，自己的裝置和題目要重新量。
- 討論題中的「80%」和「100ms」是**假設情境**，不是原文的實測結果。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合用來對比「雲端大模型生成 JSON」與「地端決策模型做 Gatekeeper」的混合架構（Hybrid Edge-Cloud Routing），特別適合行動 App、零售掃碼與資安敏感的醫療／金融影像場景。

## 和其他教材的關係

**去重評估**：保留（互補）。不同於 #01 的雲端協作 Agent，本篇切入「離線、低延遲、零雲端 Token 成本」的地端決策層。

## 討論題

**Podcast / 影片討論題**：
1. 如果 80% 的日常分類與閘門判斷都能在手機端 100ms 內完成、只有低信心案例才送雲端，這對企業 App 的雲端成本與隱私合規會帶來多大改變？
2. 為什麼「單次評分（Single-Pass Scoring）」比傳統的「請 LLM 輸出 JSON」在即時互動場景更可靠？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼單次決策沒有 JSON 格式錯誤？</summary>

選項是預先定義的，模型只負責打分數，不產生文字。

</details>

<details>
<summary>2. 信心分數最實用的地方是什麼？</summary>

決定分流：高信心直接在裝置處理，低信心送雲端或人工。

</details>

<details>
<summary>3. App 要同時支援 iOS 和 Web，該選哪一套？</summary>

MediaPipe Decision Maker。ML Kit 這條路只適用於 Android。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #05 Deploy ADK to Cloud Run 避坑](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) ｜ [#07 n8n Agents 搭配免費 Gemini API 避坑 →](./07_M2_2026-12-01_n8n-agents-free-gemini-api.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
