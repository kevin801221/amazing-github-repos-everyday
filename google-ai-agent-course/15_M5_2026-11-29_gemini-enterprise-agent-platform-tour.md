---
id: "15"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 3 輪"
source_type: "YouTube"
published_date: "2026-11-29"
title: "Gemini Enterprise Agent Platform 全景"
original_title: "Gemini Enterprise Agent Platform Tour: Build, Scale, Govern, Optimize"
source_url: "https://www.youtube.com/watch?v=mb3SLPZxRcE"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#15] Gemini Enterprise Agent Platform 全景

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 3 輪 ｜ **來源**：YouTube（2026-11-29）

- **完整標題**：`Gemini Enterprise Agent Platform Tour: Build, Scale, Govern, Optimize | Agentic Architect 2`
- **來源類型與日期**：YouTube（`@genai-guru`，2026-11-29，片長約 12 分 20 秒，公開可存取）
- **原始連結**：[https://www.youtube.com/watch?v=mb3SLPZxRcE](https://www.youtube.com/watch?v=mb3SLPZxRcE)

## 先講結論

- 用四個問題記住四大支柱：怎麼做出來（Build）、怎麼跑起來（Scale）、怎麼管（Govern）、怎麼變好（Optimize）。
- Sessions 是「這次對話」，Memory Bank 是「跨對話要記住的事」。
- 每個代理都應該有自己的身分，不要共用同一個服務帳號。
- 名稱一直在變：Vertex AI Agent Engine → Agent Runtime。API 資源仍叫 `ReasoningEngine`。

## 背景與定位

**核心痛點與定位**：Google Cloud 在 2026 年 4 月 22 日宣布推出 **Gemini Enterprise Agent Platform**（官方定位為 Vertex AI 的演進版，支援超過 200 個基礎模型）。本片以四大官方支柱為框架，一次整理最新更名對照與單一企業 Agent 的完整生命週期。

## 重點整理

**四大官方支柱全景圖**：

- **Build（建置）**：Agent Development Kit（ADK）、Agent Studio、Agent Garden、Model Garden、RAG Engine、Vector Search、CodeMender 與 Managed Agents API。
- **Scale（擴展與部署）**：**Agent Runtime**（原 Vertex AI Agent Engine；API 資源名稱仍為 `ReasoningEngine`）、Sessions（短期單次會話）、Memory Bank（跨會話長期記憶）與 Code Execution。
- **Govern（治理）**：Agent Registry、Agent Identity、Agent Gateway、Model Armor 與官方治理政策。
- **Optimize（最佳化）**：評估（Evaluation）、模擬（Simulation）、可觀測性（Observability）與 Prompt 最佳化。

## 深入解析

### 四大支柱地圖

```mermaid
flowchart LR
    B["Build<br/>ADK、Agent Studio<br/>Garden、RAG Engine"] --> S["Scale<br/>Agent Runtime<br/>Sessions、Memory Bank"]
    S --> G["Govern<br/>Registry、Identity<br/>Gateway、Model Armor"]
    G --> O["Optimize<br/>評估、模擬<br/>觀測、提示最佳化"]
    O -->|"改進"| B
```

| 支柱 | 要解決的問題 | 沒做會怎樣 | 本課程對應篇 |
|:---|:---|:---|:---|
| Build | 用什麼做？用現成的還是自己寫？ | 重造輪子 | #03、#08、#23 |
| Scale | 誰來跑？狀態放哪裡？ | 一重啟就失憶 | #05 |
| Govern | 它是誰？能碰什麼？ | 出事查不到責任 | #04、#14、#20 |
| Optimize | 有沒有變好？錢花在哪？ | 憑感覺改提示詞 | #10、#12、#23 |

### 容易混淆的產品

| 名稱 | 用途 | 分辨方法 |
|:---|:---|:---|
| Agent Studio | 用畫面建立代理 | 不想寫程式時 |
| ADK | 用程式建立代理 | 需要控制流程時 |
| Agent Garden | 現成的代理範例 | 找起點 |
| Model Garden | 模型清單 | 選模型 |
| Agent Registry | 企業內部的代理和工具清單 | 誰有哪些代理 |
| Agent Gateway | 進出流量的檢查點 | 能不能連過去 |
| Model Armor | 檢查提示和回應內容 | 內容安不安全 |

### Sessions 還是 Memory Bank

| 資料 | 放哪裡 | 原因 |
|:---|:---|:---|
| 購物車裡的商品 | Sessions | 這次結帳後就不需要 |
| 剛才問的訂單編號 | Sessions | 只和這次對話有關 |
| 使用者希望用印地語回覆 | Memory Bank | 下次仍然適用 |
| 退款規則 | 都不是，放程式或知識庫 | 這是公司規則，不是個人記憶 |
| 信用卡號 | 都不是，不要保存 | 沒有必要，風險又高 |

判斷句：「下個月使用者回來，還需要知道這件事嗎？」

### 為什麼每個代理要有獨立身分

如果十個代理共用一個服務帳號，紀錄上只看得到「服務帳號讀了客戶資料」，查不出是哪一個。任何一個代理需要新權限，其他九個也會跟著拿到。

獨立身分搭配 Gateway 的「預設拒絕」，才能做到：這個代理只能連這三個服務，而且每次都有紀錄。

### 完整例子：客服代理走過四支柱

1. **Build**：用 ADK 寫出查訂單和退款流程，退款規則寫在程式裡。
2. **Scale**：部署到 Agent Runtime，對話存 Sessions，語言偏好存 Memory Bank。
3. **Govern**：登錄到 Registry，取得自己的 Identity，Gateway 只允許連訂單系統。
4. **Optimize**：用模擬情境評估，從追蹤紀錄找失敗原因，再回到第 1 步。

### 名稱對照

這些名稱已經換過兩次。完整表格見[課程索引的更名對照](./README.md#2026-官方更名對照)，最常用的是：

| Vertex AI 時期 | Agent Platform 時期 | Gemini platform 時期 |
|:---|:---|:---|
| Vertex AI Studio | Agent Studio | Studio |
| Vertex AI Agent Engine | Agent Runtime | Agent runtime |
| Vertex AI Search | Agent Search | Agent search |

## 動手做

### 練習：用四支柱檢查一個代理提案（40 分鐘）

1. 選一個真實提案，例如「人資問答代理」。
2. 四個支柱各寫三個必須回答的問題。
3. 列出 10 種資料，分類到 Sessions、Memory Bank、知識庫或「不保存」。
4. 寫出這個代理的允許清單：能連哪些系統、只能讀還是能寫。
5. 訂出兩個上線指標和一個停用條件。

**完成標準**：四個支柱都有答案。任何一欄空白，就先不要上線。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 文件裡找不到 Agent Runtime 的 API | API 資源沿用舊名 | 搜尋 `ReasoningEngine` |
| 代理記住過時的偏好 | Memory Bank 沒有更新或刪除機制 | 讓使用者能查看和刪除記憶 |
| 代理呼叫不到外部服務 | Gateway 預設封鎖 | 加進允許清單，不要直接關掉 Gateway |
| 評估分數高但使用者不滿意 | 測試情境太單純 | 從真實失敗紀錄補測試題 |

## 限制與注意事項

- 影片屬於認證考試準備系列，客服案例是教學用的虛構情境。
- 產品名稱以[官方更名頁](https://docs.cloud.google.com/gemini/platform/name-changes)為準，本篇查證日為 2026-12-26。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合作為 M5 甚至整門課程的「總複習地圖」，將前面分散在各章的工具（ADK、A2A、Registry、Identity、Gateway、Observability）全部放回同一個官方四宮格中。

## 和其他教材的關係

**去重評估**：保留（架構互補）。與 #05（Cloud Run 容器化部署）及 #10（異常偵測）重疊度低，補足託管平台全景與最新官方命名體系。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼 Google 把「Govern（Identity／Registry／Gateway／Model Armor）」獨立成支柱，而不是當成部署後的選配外掛？
2. 設計長週期企業助理時，團隊該怎麼判斷哪些狀態放進短期 Sessions、哪些才寫入 Memory Bank？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 使用者偏好的回覆語言該放哪裡？</summary>

Memory Bank，因為跨對話仍然有用。

</details>

<details>
<summary>2. 想限制代理能連到哪些服務，屬於哪個支柱？</summary>

Govern，由 Agent Gateway 控制。

</details>

<details>
<summary>3. 遇到「如何擴展並保存狀態」的考題，先想到哪個支柱？</summary>

Scale，對應 Agent Runtime、Sessions 和 Memory Bank。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=mb3SLPZxRcE)；另參考 官方[更名對照頁](https://docs.cloud.google.com/gemini/platform/name-changes)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #14 ARD 與 AI Catalog 信任探索標準](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) ｜ [#16 LiteRT 桌面端三大硬體加速器實測 →](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
