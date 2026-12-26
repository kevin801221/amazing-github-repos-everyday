---
id: "18"
module: "M3"
module_name: "代理開發框架"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-10-19"
title: "ADK 串流工具與非阻塞語音代理"
original_title: "Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK"
source_url: "https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#18] ADK 串流工具與非阻塞語音代理

> **模組**：M3 代理開發框架 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-10-19）

- **完整標題**：`Step by Step guide: Build a Voice Agent That Never Goes Silent using ADK`
- **來源類型與日期**：Google Developers Blog（Stephen Allen & Kaz Sato，2026-10-19）
- **原始連結**：[https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/](https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/)

## 先講結論

- 查詢還是 13 秒，但代理的**第一句話**可以從 14.4 秒提前到 1.2 秒。
- 工具的 `return` 改成 `yield`，ADK 就會自動當成非阻塞工具。
- 口訣：**等待有故事就串流，只是等待就放背景**。
- 使用者插話只會停止語音播放，**不會取消正在執行的工具**。

## 背景與定位

**核心痛點與定位**：文字聊天遇到 13 秒資料庫查詢或 RAG 管線可以顯示轉圈圖示，但在即時語音對話（Gemini Live API 雙向串流 `run_live`）中，傳統阻塞式（blocking）Tool 會造成 13 秒完全死寂（dead air），使用者容易誤以為斷線而掛斷。本文示範如何在 `google-adk >= 2.10.0` 搭配 `gemini-3.8-live` 下，以原生 Python 實作非阻塞語音工具，實測將代理「第一句話」的延遲從 **14.4 秒降至 1.2 秒**。

## 重點整理

**兩種非阻塞工具模式與關鍵機制**：

- **Pattern 1：Streaming Tools（`AsyncGenerator` + `yield`）**：適合「等待本身有進度故事」的情境（如連線資料倉儲、掃描訂單、彙總報表）。只要把工具的 `return` 改成 `yield`，ADK 會自動將宣告標記為 `NON_BLOCKING` 並立即回傳確認狀態，讓代理先回應「正在幫你查...」再逐段播報進度。
- **Pattern 2：Background Execution（背景執行）**：適合無需逐段回報的情境。做法 A 為「單次 `yield` 的 AsyncGenerator」，開頭立刻確認收到後安靜等待結果；做法 B 為將一般 coroutine 包進 `FunctionTool` 並設定 `response_scheduling`（ADK 2.10+ 也可設 `behavior = types.Behavior.NON_BLOCKING`）。
- **三種 `response_scheduling` 送達時機**：`WHEN_IDLE`（等當前說話回合結束再自然接話）、`INTERRUPT`（立即插話通報關鍵警示）、`SILENT`（靜默寫入對話紀錄供後續回合參考）。ADK 2.8+ 更支援每次 `yield types.FunctionResponse` 動態指定不同排程。
- **正式上線防呆提醒**：docstring 應明確要求「Call this ONCE」並搭配冪等鎖（single-flight）；使用者打斷說話（barge-in）只會中斷音訊播放（`interrupted=True`），**不會**取消背景執行中的工具，若要中止須在工具清單提供 `stop_streaming(function_name: str)` 觸發 `asyncio.CancelledError`。

## 深入解析

### 為什麼提示詞解決不了沉默

常見做法是在指令寫「查詢時請告訴使用者你正在處理」，但這沒有用。一般工具執行時，模型的回合卡在等待結果，根本沒有機會說話。這是執行方式的問題，不是提示詞的問題。

```mermaid
sequenceDiagram
    participant U as 使用者
    participant A as 語音代理
    participant T as 查詢工具（13 秒）
    U->>A: EMEA 上季營收多少？
    A->>T: 呼叫（非阻塞）
    T-->>A: 立即回傳：處理中
    A->>U: 正在幫你查
    U->>A: 順便問，明天開會幾點？
    A->>U: 上午 10 點
    T-->>A: 查詢完成
    A->>U: EMEA 營收是……
```

### 三種寫法怎麼選

| 情境 | 寫法 | 會先口頭確認嗎 | 會報進度嗎 |
|:---|:---|:---:|:---:|
| 有明確階段，使用者想聽進度 | 多次 `yield` | ✅ | ✅ |
| 需要先回應，之後安靜等 | 只在最後 `yield` 一次 | ✅ | ❌ |
| 使用者會接著聊別的 | `FunctionTool` 加 `response_scheduling` | 通常不會 | ❌ |

第三種容易誤會：工具完成前，模型收不到任何內容，所以通常不會主動說「正在查詢」。需要口頭確認時，請用前兩種。

**寫法一：串流進度**（依原文範例精簡）

```python
from typing import AsyncGenerator


async def query_sales(region: str) -> AsyncGenerator[str, None]:
    """查詢季度銷售報表。只呼叫一次，結果會自動送回。"""
    yield "PROGRESS: 正在連線資料倉儲"
    rows = await fetch_orders(region)      # 自行實作
    yield "PROGRESS: 正在彙總營收"
    yield f"DONE: {summarize(rows)}"       # 自行實作
```

**寫法二：保留一般函式，指定送達時機**

```python
from google.adk.tools import FunctionTool
from google.genai import types

sales_tool = FunctionTool(query_sales_once)
sales_tool.response_scheduling = types.FunctionResponseScheduling.WHEN_IDLE
```

ADK 2.10 以上也可以設定 `sales_tool.behavior = types.Behavior.NON_BLOCKING`，只改成背景執行，不改送達時機。

> 已於 2026-12-26 以 `google-adk` 2.17.1 確認上述屬性和列舉值存在。語音對話本身沒有實測。

### 結果什麼時候說出來

| 排程 | 行為 | 適合 | 不適合 |
|:---|:---|:---|:---|
| `WHEN_IDLE` | 等目前的人講完再說 | 報表、查詢結果 | 緊急警示 |
| `INTERRUPT` | 立刻插話 | 付款異常、安全警示 | 一般進度 |
| `SILENT` | 只寫進對話紀錄 | 中間資料、之後可能用到的內容 | 使用者正在等的答案 |

ADK 2.8 以上可以讓同一個工具逐次指定：進度用 `SILENT`，最後結果用 `WHEN_IDLE`。

```python
yield types.FunctionResponse(
    response={"stage": "aggregating"},
    scheduling=types.FunctionResponseScheduling.SILENT,
)
```

### 正式環境的三道保護

1. **防止重複呼叫**：docstring 寫明只呼叫一次，程式另外用冪等鍵或鎖擋下重複執行。
2. **提供取消方法**：工具清單加入 `stop_streaming(function_name: str)`，ADK 會取消對應工作並丟出 `asyncio.CancelledError`，讓你關閉連線。
3. **有副作用的工具另外處理**：付款、寄信不能只靠取消，執行前要先確認。

## 動手做

### 練習：先用計時器體驗差別（45 分鐘）

1. 兩人一組，一人扮演代理，一人扮演客戶。
2. 第一輪：代理收到問題後沉默 13 秒才回答。
3. 第二輪：1 秒內回應「正在查」，中間報一次進度，13 秒時回答。
4. 第三輪：等待途中，客戶改問另一個問題。
5. 替自己產品的五個工具填表：

| 工具 | 平均秒數 | 有階段嗎 | 寫法 | 排程 | 可以取消嗎 |
|:---|---:|:---:|:---|:---|:---:|
| 查訂單 | | | | | |

6. 有 Gemini Enterprise 環境的人，再用官方互動範例聽實際效果。

**完成標準**：每個工具都說得出選擇原因，而且有副作用的工具都有確認步驟。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 仍然整段沉默 | 工具使用 `return` | 改成非同步產生器，或設定非阻塞 |
| 同一筆查詢跑了好幾次 | 模型重複呼叫 | docstring 加提醒，程式加冪等保護 |
| 進度播報比實際慢 | 語音本身要時間播放 | 減少進度次數，內容保持簡短 |
| 使用者說「不用了」，查詢還在跑 | 插話不會取消工具 | 提供 `stop_streaming` |
| 工具在文字聊天沒有這些效果 | 只支援即時雙向會話 | 確認使用 `run_live` |

## 限制與注意事項

- 需要 `google-adk` 2.10.0 以上、`gemini-3.8-live`，以及 `run_live` 即時會話。
- 14.4 秒和 1.2 秒來自原文的示範流程，不是所有工具都會有相同差距。
- 這些做法沒有讓後端變快。查詢太慢時，仍要處理索引、快取或查詢範圍。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：非常適合拿來比較「文字 Agent vs. 語音 Agent」的架構差異，並現場播放 13 秒查詢在 blocking、`WHEN_IDLE`、`INTERRUPT` 與 streaming 下的體感落差。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M3 教材聚焦於 Graph Workflows（#03）、`google/adk-recipes`（#08）與 Antigravity CLI（#13），本篇首度切入 **即時語音雙向串流（`run_live`）與非阻塞工具排程**，無語意重疊。

## 討論題

**Podcast / 影片討論題**：
1. 「查詢時間依然是 13 秒，只是第一句話從 14.4 秒降到 1.2 秒」——在 AI 產品設計中，為什麼「感知延遲」有時比後端真實加速更決定使用者留存？
2. 當使用者插話打斷 AI 時，背景工具預設「繼續跑完」而不是跟著取消，在企業客服或查帳場景裡是優點還是風險？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 13 秒的查詢改用串流後要多久？</summary>

仍然是 13 秒，改變的是代理多快開口。

</details>

<details>
<summary>2. 使用者聊到一半，報表剛好完成，該用哪種排程？</summary>

`WHEN_IDLE`，等這一段說完再報告。

</details>

<details>
<summary>3. 插話之後工具會停止嗎？</summary>

不會。要提供 `stop_streaming` 才能取消。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #17 Google AI Studio 端到端實作（含 Firebase）](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) ｜ [#19 當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe） →](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
