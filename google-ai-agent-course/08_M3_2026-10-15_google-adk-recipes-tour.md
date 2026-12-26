---
id: "08"
module: "M3"
module_name: "代理開發框架"
cycle: "第 2 輪"
source_type: "Blog"
published_date: "2026-10-15"
title: "google/adk-recipes 三層式 Repo 導覽"
original_title: "Three layers, one repo: a tour of google/adk-recipes"
source_url: "https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#08] google/adk-recipes 三層式 Repo 導覽

> **模組**：M3 代理開發框架 ｜ **輪次**：第 2 輪 ｜ **來源**：Blog（2026-10-15）

- **完整標題**：`Three layers, one repo: a tour of google/adk-recipes`
- **來源類型與日期**：Google Developers Blog（Pier Paolo Ippolito & Shahin Saadati，2026-10-15）
- **原始連結**：[https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/](https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/)

## 先講結論

- `google/adk-recipes` 是 `google/adk-samples` 的後繼者，同時供應 Agents CLI、Agent Garden 和 Gemini Enterprise。
- 分成三層：`core/` 看設計模式，`plugins/` 安裝領域技能，`contrib/` 部署完整服務。
- `AGENTS.md`、`manifest.yaml`、`SKILL.md` 主要寫給 AI 編程助理讀，`README.md` 才是給人看的。
- 每個外掛技能都附品質閘門 `EVAL.yaml`，通過率低於 80% 就停止。

## 背景與定位

**核心痛點與定位**：過去範例程式分散在不同倉庫且主要寫給人類閱讀。**`google/adk-recipes`** 作為 `google/adk-samples` 的重組繼任者，成為 Agents CLI、Agent Garden 與 Gemini Enterprise 共通的單一事實來源（Single Source of Truth），最大的設計轉變是 **「為 AI Coding Assistant 而寫（機器可讀優先）」**。

## 重點整理

**三層式 Repository 架構**：

- **`core/`（參考模式層）**：供 Agents CLI 腳手架讀取（如 `uvx --from google-agents-cli agents-cli create my-agent`）。代表作為 **Horizon 長週期代理框架（`core/python/long-horizon-harness`）**，整合跨會話記憶（Memory Bank）、每使用者沙盒隔離、機密管理、防失控護欄，並內建 18 項行為評估量表（`tests/eval/evalsets/`）。
- **`plugins/`（垂直產業技能外掛層）**：遵循開放的 **Agent Plugins v1.0.0** 規範（`plugin.json`、`SKILL.md`、`EVAL.yaml`）。首發零售業外掛包含 **商品搜尋（`retail-product-search`）**（BigQuery + Vector Search 2.0 + 單一檢索工具，刻意不加複雜多代理層）與 **虛擬試穿（`retail-virtual-tryon`）**（`gemini-2.5-flash-image`／`pro-image` 靜態合成，加上 `veo-3.1-generate-001` Reference-to-Video 產出 8 秒動態展示）。外部工具（Claude Code、Antigravity、Cursor 等）可用 `npx skills add google/adk-recipes --skill <name> --full-depth` 一行安裝。
- **`contrib/`（端到端可部署服務層）**：收錄 12 個 Python 代理與 Java／Go／TypeScript／Kotlin 範例，涵蓋金融顧問、中小企業貸款審查、混合 RAG、簡報生成、品牌檢索最佳化等，並提供 `manifest.yaml`、`AGENTS.md`、Dockerfile 與 CI 驗證。

## 深入解析

### 三層怎麼選

```mermaid
flowchart TD
    Q{"你現在需要什麼？"} -->|"學架構、建新代理"| C["core/<br/>參考模式"]
    Q -->|"把領域能力裝進編程助理"| P["plugins/<br/>可安裝技能"]
    Q -->|"有一個能部署的服務"| B["contrib/<br/>完整範例"]
    C -.->|"模式"| B
    P -.->|"資料與設定"| B
```

| 資料夾 | 代表範例 | 讀者的動作 | 主要使用者 |
|:---|:---|:---|:---|
| `core/` | Horizon 長週期代理 | 用 Agents CLI 建立專案 | 學架構的工程師 |
| `plugins/` | 零售商品搜尋、虛擬試穿 | 一行指令安裝 | 使用 Claude Code、Antigravity、Cursor 的人 |
| `contrib/` | 12 個 Python 代理，以及 Java、Go、TypeScript、Kotlin 範例 | 複製後部署 | 想要成品的團隊 |

原文對三層關係的說法很值得引用在課堂上，大意是：只有參考架構像玩具，只有領域技能像投影片，只有能部署的代理則是沒人能重做的原型。三者放在一起才完整。

### 第一層：Horizon

Horizon 處理的是「跨好幾天還能接著做」的代理。它把五個共通難題放在同一個專案裡：

| 難題 | 為什麼重要 |
|:---|:---|
| 跨會話記憶 | 昨天說過的事，今天還要記得 |
| 每位使用者獨立沙盒 | 工具執行不會互相影響 |
| 機密管理 | 金鑰不會出現在對話或日誌 |
| 失控防護 | 遇到惡意輸入或無限迴圈會停下 |
| 可恢復的多步驟任務 | 中斷後能從原處繼續 |

評測放在 `tests/eval/evalsets/`，共有 18 組行為量表，涵蓋記憶回想、注入式資料外洩、護欄停止、工具選擇等。

在本機啟動（預設用記憶體會話，不需要部署雲端）：

```bash
git clone --depth 1 --filter=blob:none --sparse https://github.com/google/adk-recipes.git
cd adk-recipes
git sparse-checkout set core/python/long-horizon-harness
cd core/python/long-horizon-harness
make dev-local
```

原文的完整流程還包含安裝 Agents CLI、登入 Google Cloud 和啟用 `aiplatform.googleapis.com`。

### 第二層：零售外掛

外掛遵循開放的 Agent Plugins v1.0.0 規格，每個技能的資料夾長這樣：

```text
plugins/retail/
├── plugin.json            # 名稱、版本、授權、維護者
└── skills/
    └── product-search/
        ├── SKILL.md       # 給 AI 看的對話式安裝流程
        ├── README.md      # 給人看的說明
        ├── EVAL.yaml      # 品質閘門
        ├── scripts/
        ├── references/
        └── assets/
```

安裝：

```bash
npx skills add google/adk-recipes --skill retail-product-search --full-depth
```

`--full-depth` 讓工具往下找到巢狀的技能資料夾，漏掉就會找不到。

安裝後，編程助理會進入 **Q-MODE** 訪談：

| 模式 | 問題數 | 內容 |
|:---|:---:|:---|
| Quick Start | 2 | GCP 專案 ID、商品資料路徑 |
| Full Setup | 4 | 再加上商品欄位層級、GCP 區域 |

訪談結果寫進 `design-spec.md`，再執行腳本：匯入 BigQuery → 產生向量 → 建立 Vector Search → 跑 `EVAL.yaml`。

**為什麼只用一個代理？** 商品搜尋的難處在檢索品質和評估標準，不在代理之間的溝通。多加一層協調，只會讓重點變模糊。

### 第三層：可部署的代理

`contrib/python/retail-product-search` 是外掛的「服務版」：外掛負責一次性的資料建置，`contrib` 負責長期運作的服務。它可以用 `.env` 的開關切換五種部署型態。

### 檔案各給誰看

| 檔案 | 主要讀者 | 內容 |
|:---|:---|:---|
| `README.md` | 人 | 用途和操作 |
| `AGENTS.md` | AI 編程助理 | 這是什麼、怎麼使用 |
| `manifest.yaml` | 工具和 CI | 可驗證的中繼資料 |
| `SKILL.md` | AI 編程助理 | 一步步怎麼做 |
| `EVAL.yaml` | 評測程式 | 怎樣才算做好 |

## 動手做

### 練習：把團隊知識包成一個可安裝的技能（90 分鐘）

1. 選一項有固定步驟的工作，例如「建立新的客戶專案資料夾」。
2. 照上面的結構建立 `SKILL.md`、`README.md` 和 `EVAL.yaml`。
3. 在 `SKILL.md` 只問兩個必要問題，其他都給預設值。
4. 寫 5 條檢查：至少 3 條可以用程式判斷，最多 2 條用 LLM 評分。
5. 請另一位同事用自己的編程助理執行，不給口頭說明。
6. 通過不到 4 條就修改技能，而不是幫同事補做。

**完成標準**：沒參與撰寫的人能獨立完成，且檢查通過率至少 80%。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 找不到技能 | 少了 `--full-depth` | 補上參數再安裝 |
| 安裝後助理沒有反應 | 舊會話沒有重新載入技能 | 開新會話 |
| 建置中途停止 | `EVAL.yaml` 通過率低於 80% | 先看失敗項目，不要直接調低門檻 |
| 搜尋回傳不相關商品 | 示範目錄只有 5 筆 | 換成真實目錄再評估品質 |

## 限制與注意事項

- 官方註明這**不是 Google 正式支援的產品**，範例用於示範和起步，不能直接當正式環境。
- 安裝畫面也提醒：技能會以代理的完整權限執行，使用前要先讀過內容。
- 原文示範搜尋「200 元以下的無線耳機」時，五筆商品全部回傳，只有第一筆相關。那是因為示範目錄只有五筆，不能用來判斷檢索品質。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：極具顧問方法論價值——示範如何把領域知識打包成可安裝、附帶品質評估閘門（`EVAL.yaml`，低於 80% 通過率即中止）的 Plugin Recipe，讓任何 AI Coding Agent 都能透過問答式訪談（Q-MODE）自動完成建置。

## 和其他教材的關係

**去重評估**：保留（互補）。補齊 ADK 專案組織、長週期 Harness 與跨平台 Skill 安裝標準，與 #03 的 Graph API 教學互補。

## 討論題

**Podcast / 影片討論題**：
1. 當倉庫裡的 `AGENTS.md`、`manifest.yaml` 與 `EVAL.yaml` 主要寫給 AI 讀、而不是寫給人讀時，軟體工程團隊的開發與 PR 審查流程會怎麼改變？
2. 為什麼零售商品搜尋範例「刻意維持單一 Agent + 單一檢索工具」，而不是做成炫技的多代理協作？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 想學跨會話記憶和沙盒設計，該看哪一層？</summary>

`core/` 的 Horizon。

</details>

<details>
<summary>2. AGENTS.md 和 README.md 的讀者有什麼不同？</summary>

`AGENTS.md` 寫給 AI 編程助理，`README.md` 寫給人。

</details>

<details>
<summary>3. 商品搜尋為什麼不做成多代理？</summary>

複雜度在檢索和評估，多一層協調只會增加成本和模糊重點。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #07 n8n Agents 搭配免費 Gemini API 避坑](./07_M2_2026-12-01_n8n-agents-free-gemini-api.md) ｜ [#09 MCP + ADK + BigQuery 自動化接案 →](./09_M4_2026-06-02_mcp-adk-bigquery-project-intake.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
