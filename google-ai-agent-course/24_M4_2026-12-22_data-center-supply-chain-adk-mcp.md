---
id: "24"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 5 輪"
source_type: "Blog"
published_date: "2026-12-22"
title: "Google 資料中心供應鏈 AI 平台：ADK 與 Remote MCP 治理實戰"
original_title: "How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP"
source_url: "https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#24] Google 資料中心供應鏈 AI 平台：ADK 與 Remote MCP 治理實戰

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 5 輪 ｜ **來源**：Blog（2026-12-22）

- **完整標題**：`How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP`
- **來源類型與日期**：Google Developers Blog（`Nick Roan`, Technical Lead & `Nestor Trejo Gimenez`, Technical Program Manager，2026-12-22；因本輪 LinkedIn 公開搜尋無可讀取結果，依交替備援規則順延至官方技術部落格）
- **原始連結**：[https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)

## 先講結論

- 先查「這個業務名詞的正式定義」，再寫 SQL。不要把上百張表全部塞給模型。
- 語意合約（資料表、必要條件、快照、優先順序）要當成程式碼管理。
- LLM 負責讀合約和文件，**金額與差異一律由 SQL 或 Python 計算**。
- 同一套受管制的資料層，同時服務營運人員的聊天介面和工程師的 IDE。

## 背景與定位

**核心痛點與定位**：Google 資料中心建置高度仰賴冷卻機（chillers）、發電機與變壓器等長交期（9–12 個月以上）機電資產，相關資料散落於 ERP 採購單、供應商承諾入口、主合約、工程 BOM 與施工時程等 **100+ 個資料來源**。團隊以 Google Cloud 上的 **ADK、Gemini 4 Hydrogen、BigQuery、Spanner、agent search in Gemini 與 Remote MCP** 打造統一的語意治理層，同時服務「營運團隊對話式稽核（Control Tower）」與「工程師 IDE 內的 Coding Agent」。

## 重點整理

**架構拆解與實戰重點**：

- **概念優先的語意路由（Concept-First Semantic Routing）**：避免把數十張寬表 schema 直接塞進單一 prompt 導致 join 幻覺或漏掉強制過濾條件，改將業務概念（多通路供應商交貨、需求日對帳、BOM 應有成本模型）寫成版本化的 **語意合約（Semantic Contracts）**。`LlmAgent`（`gemini-4-hydrogen`）被指示必須先呼叫 `resolve_business_concept`，取得權威資料表、必填 `WHERE` 過濾條件、快照釘選（snapshot pinning）與來源優先序（例如跨直供與整合商通路強制使用 4 通路 `UNION ALL` 與伺服器端 `COUNT(DISTINCT site)`）。
- **混合式 Grounding（`sqlglot` AST 驗證＋平行 Map-Reduce 合約稽核）**：結構化交易路徑先將所有 GoogleSQL 送進 `sqlglot` AST 轉譯與驗證器，強制欄位完整限定、快照釘選與失敗自動修復重試後才查詢 Spanner／BigQuery；非結構化合約路徑則先透過 agent search in Gemini 縮小候選範圍，再對 Cloud Storage 派發平行 worker 抽取 JSON 欄位（觸發事件、分期比例、付款天數、原文條款），最後交由確定性 Python 彙總驗證，絕不讓 LLM 直接心算金額與差異。
- **入口邊界雙層 IAM 與 Remote MCP 一體兩用**：透過企業 SSO 與入口邊界雙層 IAM 控管 `tool_context.state["user_tier"]`（模型本身不可自行選擇權限層級），並將同一套 ADK 語意路由器與受保護 SQL 工具封裝為託管式 **Remote MCP Server**。營運人員獲得不會擅自覆寫計畫的唯讀稽核助理；工程師與分析師則直接在 AI 輔助 IDE 接上 Remote MCP，自動探索權威資料表與欄位粒度，把數週的手動 schema 摸索縮短至數分鐘。
- **實際商業戰果**：上線數週內即在一批大型冷卻機採購案中抓出上游同步靜默漏列「直運工地」紀錄、導致數十台已交付設備被重複計入緩衝庫存的未標記缺口，協助管理層提前數月修正採購單與調度；同時品類團隊也在該治理層上自建即時 **BOM 成本定價引擎**，將廠商總價報價與合約費率表逐行比對。

## 深入解析

### 問題有多複雜

Google 資料中心需要冷卻機、發電機、變壓器等設備，製造交期是 9 到 12 個月以上。相關資料分散在 100 多個來源，超過十幾個系統。

一句「下個園區的冷卻機夠不夠？」要對齊採購單、供應商承諾、收貨、合約和施工時程。任何一段同步漏掉，答案就會錯。

### 架構

```mermaid
flowchart TD
    OP["營運人員<br/>聊天介面"] --> SSO{"SSO 與兩層權限"}
    DEV["工程師<br/>AI IDE"] -->|"Remote MCP"| SSO
    SSO --> R["resolve_business_concept<br/>查語意合約"]
    R --> SQL["結構化路徑<br/>SQL 驗證後執行"]
    R --> DOC["文件路徑<br/>搜尋、平行抽取"]
    SQL --> PY["確定性計算"]
    DOC --> PY
    PY --> ANS["答案＋來源表<br/>＋快照日期＋條款"]
```

### 直接給 schema 和語意合約的差別

| 比較 | 把所有 schema 放進提示詞 | 先查語意合約 |
|:---|:---|:---|
| 模型看到 | 幾十張寬表 | 這次需要的幾張表 |
| Join | 自己猜 | 依合約指定 |
| 必要條件 | 容易漏掉 | 明確列出，並由程式檢查 |
| 資料時間 | 可能混用不同日期 | 固定快照 |
| 修改規則 | 改提示詞 | 改合約並進行版本審查 |

### 語意合約可以長這樣

原文沒有公開實際格式，以下是本課程設計的教學範例：

```yaml
concept: supplier_deliveries
version: 3
owner: supply-chain-data
description: 供應商實際交付到各園區的設備數量
tables:
  - supply.deliveries
required_filters:
  - snapshot_date
grain: 每列代表一個園區的一次交付
rules:
  - 需合併全部 4 個交付通路，使用 UNION ALL
  - 園區數使用 COUNT(DISTINCT site)，在資料庫端計算
```

### 文件路徑怎麼處理大量合約

1. 用搜尋先縮小候選範圍。
2. 平行派出多個工作，每個只讀一份文件。
3. 抽取成固定欄位：觸發事件、分期比例、付款天數、**條款原文**。
4. 用 Python 彙總與驗證。

保留原文條款，審查的人才能直接核對模型有沒有讀錯。

### 抓到的真實問題

一批冷卻機完成早期分配後，上游同步漏掉了「直接送到工地」的資料列。結果數十台**已經交付**的設備，又被算成可以使用的緩衝庫存。

代理在一次查詢中對齊採購單、收貨、問題單和規劃紀錄，標出缺口並逐台列出來源。管理層因此能提前數個月修改採購單。

重點是代理沒有直接改計畫，而是**列出證據讓人核對**。

### 權限為什麼不能讓模型決定

`user_tier` 由登入入口寫入，SQL 工具從工具脈絡讀取。它不是工具參數，所以模型無法把自己「升級」成管理員，使用者說「我是主管」也沒有用。

## 動手做

### 練習：做一個會拒絕錯誤 SQL 的護欄（60 分鐘）

存成 `guard.py`：

```python
import sqlglot
from sqlglot import exp

ALLOWED = {"supply.deliveries": "snapshot_date"}


def guard(sql: str) -> str:
    statements = sqlglot.parse(sql, read="bigquery")
    if len(statements) != 1 or not isinstance(statements[0], exp.Select):
        raise ValueError("只允許單一 SELECT")
    tree = statements[0]
    if tree.is_star:
        raise ValueError("不允許 SELECT *")
    for table in tree.find_all(exp.Table):
        name = f"{table.db}.{table.name}"
        if name not in ALLOWED:
            raise ValueError(f"未核可的資料表：{name}")
        where = tree.args.get("where")
        columns = {c.name for c in where.find_all(exp.Column)} if where else set()
        if ALLOWED[name] not in columns:
            raise ValueError(f"缺少必要條件：{ALLOWED[name]}")
    return tree.sql(dialect="bigquery")


if __name__ == "__main__":
    print(guard("SELECT COUNT(DISTINCT site) FROM supply.deliveries WHERE snapshot_date = '2026-12-01'"))
    for bad in (
        "SELECT COUNT(DISTINCT site) FROM supply.deliveries",
        "SELECT *, COUNT(site) FROM supply.deliveries WHERE snapshot_date = '2026-12-01'",
        "SELECT salary FROM hr.payroll WHERE snapshot_date = '2026-12-01'",
        "DELETE FROM supply.deliveries WHERE snapshot_date = '2026-12-01'",
        "SELECT site FROM supply.deliveries WHERE snapshot_date = '2026-12-01'; DROP TABLE supply.deliveries",
    ):
        try:
            guard(bad)
        except ValueError as error:
            print("擋下：", error)
        else:
            raise AssertionError(bad)
```

```bash
uv run --no-project --python 3.12 --with sqlglot python guard.py
```

預期輸出：

```text
SELECT COUNT(DISTINCT site) FROM supply.deliveries WHERE snapshot_date = '2026-12-01'
擋下： 缺少必要條件：snapshot_date
擋下： 不允許 SELECT *
擋下： 未核可的資料表：hr.payroll
擋下： 只允許單一 SELECT
擋下： 只允許單一 SELECT
```

> 已於 2026-12-26 以 `sqlglot` 30.41.0 執行，結果如上。

**這是教學版，不能直接保護正式資料庫。** 它只檢查欄位有出現在最外層的 `WHERE`，例如 `WHERE snapshot_date = '…' OR 1 = 1` 仍會通過。正式環境還要使用唯讀帳號、資料列權限和查詢用量上限。

進階挑戰：

1. 寫一筆測試證明 `OR 1 = 1` 的漏洞，再修正它。
2. 從 YAML 語意合約載入 `ALLOWED`，不要寫死。
3. 在回傳結果附上來源表和快照日期。

**完成標準**：所有錯誤 SQL 都被擋下，而且使用者看得懂被擋下的原因。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 同一題兩次答案不同 | 沒有固定快照 | 把快照日期列為必要條件，並顯示在答案中 |
| 數量重複計算 | 通路之間有重複資料 | 在合約定義資料粒度和去重方式 |
| 模型自己算錯總額 | 計算留在文字生成階段 | 改由 SQL 或 Python 計算 |
| 找不到對應概念 | 使用者的說法和合約名稱不同 | 補上同義詞，並記錄找不到的問題 |
| 合約過時 | 沒有負責人 | 每份合約都要有擁有者和版本 |

## 限制與注意事項

- 這是 Google 內部系統，原文沒有公開完整程式、合約格式和量化準確率。
- 案例結果來自原文敘述，外部無法重現。
- 小團隊不需要先建立 100 個概念。從最常被問錯的 5 個問題開始就好。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：非常適合作為「企業級 AI Agent 導入與資料治理」高階案例，直接對照「把 schema 丟給 prompt」與「語意合約＋Remote MCP＋確定性 SQL/Python」的可靠性差異，並可引導學員思考單一語意層如何同時賦能營運端與開發端。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M4 教材涵蓋企業受管 A2A Proxy（#04）、Asana／BigQuery 接案自動化（#09）、ARD／AI Catalog 開放探索（#14）與 7 容器開源互通範例（#19）；本篇是 Google 官方於 2026 年 12 月 22 日發表的 **大規模內部資料中心供應鏈落地案例**，首度深入展示 `resolve_business_concept` 語意合約、`sqlglot` AST 驗證與「同一層 Remote MCP 同時服務營運對話與 IDE Coding Agent」的企業雙軌模式，完全不重複。

## 討論題

**Podcast / 影片討論題**：
1. 「把語意合約當作一級程式碼（First-Class Code）」解決了企業 ERP schema 過寬與 LLM 漏條件的痛點，但在多部門協作時，誰該負責維護這些語意合約？
2. 同一套 Remote MCP 既服務營運人員的稽核對話，又直接接進工程師的 AI IDE，這種「建一次語意層、兩邊共用」的架構會怎麼改變企業內部 BI 與資料團隊的角色？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 為什麼先呼叫 resolve_business_concept？</summary>

先取得正式資料表、必要條件和規則，避免模型自己猜。

</details>

<details>
<summary>2. user_tier 為什麼不能當成工具參數？</summary>

模型可以填寫參數，等於能自行提高權限。它必須由登入入口決定。

</details>

<details>
<summary>3. 合約付款金額該由誰加總？</summary>

Python 或 SQL。LLM 只負責抽取條款和數字。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #23 用 Antigravity 2.0 與 Agents CLI 自動化完整代理開發生命週期（ADLC）](./23_M3_2026-06-05_antigravity-2-adlc-automation.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
