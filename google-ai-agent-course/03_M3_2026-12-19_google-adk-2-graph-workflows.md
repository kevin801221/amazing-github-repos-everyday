---
id: "03"
module: "M3"
module_name: "代理開發框架"
cycle: "第 1 輪"
source_type: "YouTube"
published_date: "2026-12-19"
title: "Google ADK 2.0 Graph Workflows 實戰"
original_title: "Google ADK 2.0 Graph Workflows: Sequential, Parallel, Conditional & Loop Patterns"
source_url: "https://www.youtube.com/watch?v=mo-BeSnVZX4"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#03] Google ADK 2.0 Graph Workflows 實戰

> **模組**：M3 代理開發框架 ｜ **輪次**：第 1 輪 ｜ **來源**：YouTube（2026-12-19）

- **完整標題**：`Google ADK 2.0 Graph Workflows: Sequential, Parallel, Conditional & Loop Patterns`
- **來源類型與日期**：YouTube（CampusX，`@campusx-official`，2026-12-19，完整長課約 1 小時 20 分）
- **原始連結**：[https://www.youtube.com/watch?v=mo-BeSnVZX4](https://www.youtube.com/watch?v=mo-BeSnVZX4)

## 先講結論

- 商業流程是確定的，就不要讓機率模型決定下一步。讓模型處理語言，讓程式決定流程。
- Graph Workflows 用**節點**表示工作、用**邊**表示順序。順序寫在程式裡，不是寫在提示詞裡。
- 節點可以是 Python 函式、LLM 代理、工具，或另一個工作流程。
- 四種基本形狀：循序、條件、並行、迴圈。實務流程多半是混合使用。

## 背景與定位

**核心痛點與定位**：純粹依靠 LLM 自主決定商業邏輯流程時，常面臨三大問題：**執行不可靠、極難除錯、產生額外成本**。Google ADK 2.0 導入全新 **Graph Workflows（圖形工作流）引擎**，取代 ADK 1.0 的基礎流程類別，讓「語言任務」交給 LLM、「確定性商業邏輯」交給 Python 函式與明確邊界。

## 重點整理

**核心元件與 5 大實作模式**：

- **六大核心元件**：`Workflow`、`Node`、`Edge`、`START`、`Router` 與 `Join Node`；並深入解析節點間資料傳遞（`node_input`）、狀態更新自動注入（State Updates）以及隱式／顯式事件回傳（`output`、`message`、`state`、`route`）。
- **5 個循序漸進實作練習**：
  1. 基礎循序管線（Sequential Math Pipeline）。
  2. 混合式循序工作流（Python 確定性函式 + LLM Agent 協作）。
  3. 條件分支路由（客服工單分類與分派 Router）。
  4. 並行工作流（Fan-Out 與 `JoinNode` Fan-In 彙整）。
  5. 迭代迴圈自我修正（Writer-Reviewer 迴圈）。

## 深入解析

### 影片章節

| 時間 | 內容 |
|:---|:---|
| 0:00 | ADK 2.0 的三種新工作流程：圖形、動態、協作 |
| 3:00 | 用退款代理說明「全靠提示詞」的問題 |
| 26:00 | 圖形工作流的定義，節點和邊 |
| 30:00 | 六個核心元件 |
| 35:00 | 節點之間怎麼傳資料 |
| 38:00 | 循序流程：數學管線 |
| 44:00 | 事件物件的四種欄位，混合 LLM 與函式 |
| 55:00 | 使用 state 保存中間結果 |
| 60:00 | 條件分支：客服工單分類 |
| 66:00 | 並行與合流：課程回饋分析 |
| 72:00 | 迴圈：寫手與審稿人 |

### 為什麼不能只靠一段很長的提示詞

講者的退款代理原本是「一大段指令＋六個工具」，也確實能動。問題出現在第二版要加入新規則時：高金額要主管核准、7 到 10 天人工判斷、不同課程不同政策、偵測濫用、付款失敗重試三次……

| 問題 | 具體表現 | 圖形工作流怎麼解決 |
|:---|:---|:---|
| 執行不可靠 | 某次漏掉資格檢查就直接退款 | 資格檢查是必經節點，跳不過去 |
| 難以除錯 | 要人工讀完整段追蹤紀錄，才知道漏叫哪個工具 | 看走到哪個節點就知道 |
| 多花錢又變慢 | 每一步都要再問模型「接下來呢？」 | 固定順序不必呼叫模型 |

講者也說明了例外：像學習顧問這種**無法事先畫出流程**的任務，讓模型決定步驟是合理的。

### 六個核心元件

| 元件 | 作用 | 類比 |
|:---|:---|:---|
| `Workflow` | 裝載整張圖，負責排程和傳資料 | 工廠 |
| Node | 一個工作步驟 | 工作站 |
| Edge | 步驟之間的順序 | 輸送帶 |
| `START` | 執行起點 | 入口 |
| Router | 依條件選路 | 分岔口 |
| `JoinNode` | 等所有分支完成，再合併結果 | 集合點 |

### 節點之間怎麼傳資料

函式節點用 `node_input` 接收上一步的結果，再用 `Event` 決定要送出什麼：

| 欄位 | 用途 | 誰看得到 |
|:---|:---|:---|
| `output` | 傳給下一個節點 | 下一個節點 |
| `message` | 顯示給使用者 | 使用者 |
| `state` | 存進會話，之後任何節點都能用 | 整個流程 |
| `route` | 選擇要走哪條分支 | 圖的路由 |

- 直接 `return` 一般值，ADK 會自動包成 `Event(output=…)`。
- 四個欄位可以同時使用。
- 函式參數名稱和 state 的鍵相同時，ADK 會自動帶入，講者稱為**參數注入**。
- ADK 官方文件提醒：Python 版的每個節點一次執行**只能送出一個** `output`，送兩個會出錯。

### 可執行範例：退款審核

這是講者留的作業方向，以下是本課程寫的參考解。規則全部寫在圖裡，不呼叫模型，**不需要 API key**。

```mermaid
flowchart LR
    S(["START"]) --> F["find_order"]
    F -->|"unknown"| R["reject"]
    F -->|"found"| O["fan_out"]
    O --> W["check_window"] --> J{{"JoinNode"}}
    O --> H["check_history"] --> J
    J --> D["decide"]
    D -->|"reject"| R
    D -->|"review"| V["review"]
    D -->|"approve"| A["approve"]
```

存成 `refund.py`：

```python
import asyncio

from google.adk import Event, Workflow
from google.adk.runners import InMemoryRunner
from google.adk.workflow import JoinNode
from google.genai import types

ORDERS = {
    "rahul@example.com": {"days": 12, "amount": 3000, "refunds": 0},
    "amy@example.com": {"days": 3, "amount": 3000, "refunds": 0},
    "ben@example.com": {"days": 2, "amount": 15000, "refunds": 0},
    "eve@example.com": {"days": 1, "amount": 2000, "refunds": 5},
}


def find_order(node_input: str):
    email = str(node_input).strip().lower()
    order = ORDERS.get(email)
    if order is None:
        return Event(output=f"查無訂單：{email}", route="unknown")
    return Event(output=order, route="found")


def fan_out(node_input: dict):
    return node_input


def check_window(node_input: dict):
    return {"in_window": node_input["days"] <= 7, "amount": node_input["amount"]}


def check_history(node_input: dict):
    return {"suspicious": node_input["refunds"] >= 3}


join = JoinNode(name="join_checks")


def decide(node_input: dict):
    # JoinNode 會用節點名稱當鍵，合併各分支的結果
    window, history = node_input["check_window"], node_input["check_history"]
    if not window["in_window"]:
        return Event(output="超過 7 天，不可退款", route="reject")
    if history["suspicious"] or window["amount"] > 10000:
        return Event(output="需要主管核准", route="review")
    return Event(output="符合規則，自動退款", route="approve")


def reject(node_input: str):
    return Event(message=f"[拒絕] {node_input}")


def review(node_input: str):
    return Event(message=f"[送審] {node_input}")


def approve(node_input: str):
    return Event(message=f"[核准] {node_input}")


root_agent = Workflow(
    name="refund_workflow",
    edges=[
        ("START", find_order),
        (find_order, {"found": fan_out, "unknown": reject}),
        (fan_out, check_window, join),
        (fan_out, check_history, join),
        (join, decide),
        (decide, {"reject": reject, "review": review, "approve": approve}),
    ],
)


async def ask(email: str) -> str:
    runner = InMemoryRunner(agent=root_agent, app_name="refund")
    session = await runner.session_service.create_session(app_name="refund", user_id="u")
    texts = []
    async for event in runner.run_async(
        user_id="u",
        session_id=session.id,
        new_message=types.Content(role="user", parts=[types.Part(text=email)]),
    ):
        if event.content and event.content.parts:
            texts += [p.text for p in event.content.parts if p.text]
    return texts[-1]


if __name__ == "__main__":
    for email in [*ORDERS, "nobody@example.com"]:
        print(email, "→", asyncio.run(ask(email)))
```

用 `uv` 執行：

```bash
uv run --no-project --python 3.12 --with 'google-adk>=2.0' python refund.py
```

預期輸出：

```text
rahul@example.com → [拒絕] 超過 7 天，不可退款
amy@example.com → [核准] 符合規則，自動退款
ben@example.com → [送審] 需要主管核准
eve@example.com → [送審] 需要主管核准
nobody@example.com → [拒絕] 查無訂單：nobody@example.com
```

> 已於 2026-12-26 以 `google-adk` 2.17.1、Python 3.12 執行，結果如上。

### 其他常用寫法

**加入 LLM 節點**，只負責理解語言，並用 schema 限制輸出：

```python
from typing import Literal

from google.adk import Agent
from pydantic import BaseModel


class Ticket(BaseModel):
    category: Literal["technical", "billing", "general"]
    query: str


classifier = Agent(
    name="ticket_classifier",
    model="gemini-flash-latest",
    instruction="把學生的問題分成 technical、billing 或 general，並原樣保留問題內容。",
    output_schema=Ticket,
)
```

**加入人工核准**，流程會停下來等回覆，而且不需要模型：

```python
from google.adk.events import RequestInput


def manager_approval(node_input: str):
    yield RequestInput(message=f"{node_input}，是否核准？")
```

**迴圈**就是把某條分支接回前面的節點，同時設定次數上限：

```python
edges = [
    ("START", writer, reviewer, route_review),
    (route_review, {"revise": writer, "finish": display_article}),
]
```

講者的例子用兩個條件結束迴圈：審稿達到 8 分，或已經改了 3 次。**一定要有次數上限**，否則可能停不下來。

## 動手做

### 練習：把退款流程升級成第二版（90 分鐘）

1. 先執行上面的範例，確認五筆結果相同。
2. 加入新規則：購買 7 到 10 天之間改走人工核准，超過 10 天才自動拒絕。
3. 在最前面加一個 LLM 節點，從「我是 Amy，信箱是 amy@example.com，想退課」這種句子抽出 Email。
4. 把 `review` 節點換成 `RequestInput`，讓主管回覆「核准」或「拒絕」。
5. 為每條規則各寫一筆測試資料，包含第 7、8、10、11 天的邊界。

**完成標準**：不看提示詞，只看 `edges` 就能說明所有可能路徑；改退款規則時不需要改任何提示詞。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 路由之後流程就停了 | `route` 的值和 `edges` 字典的鍵不一致 | 檢查拼字，或加上預設路由 |
| `JoinNode` 後讀不到資料 | 用錯鍵名 | 鍵是**節點名稱**，不是變數內容 |
| 節點執行時報 `output` 錯誤 | 同一個節點送出兩次 `output` | 進度訊息改用 `message` |
| 後面的節點拿不到城市名稱 | 中間節點只傳了部分資料 | 需要跨節點共用的值放進 `state` |
| 迴圈停不下來 | 沒有次數上限，或審稿標準太嚴 | 在 `state` 記錄次數 |
| 偶發的 API 失敗讓整個流程中斷 | 節點沒有重試設定 | 用 `RetryConfig` 和 `timeout`，只重試暫時性錯誤 |

## 限制與注意事項

- ADK 1.x 的 `SequentialAgent`、`ParallelAgent`、`LoopAgent`：講者說已棄用、未來會移除；但官方文件目前仍把它們列為「預建工作流程」，並說明可以繼續使用。新專案建議直接用 `Workflow`，舊專案不必急著改。
- 官方文件註明，當作圖節點的代理預設是 `single_turn` 模式，`chat` 模式只能接在 `START` 後面。
- 影片實測時，審稿分數第一次就過關，所以**沒有實際示範到迴圈重跑**。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合當作 ADK 工程課的核心主幹，直接搭配退款審核或客服分派案例，示範「何時該用 Graph 控制流，而非把所有判斷丟進 System Prompt」。

## 和其他教材的關係

**去重評估**：M3 核心程式碼架構來源，與 #08（官方 Repo 範本與外掛架構）及 #13（CLI 操作）分屬不同層次。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼 ADK 2.0 要改採圖形工作流（Graph Workflows），而不是繼續堆疊越來越長的 Prompt 來控管多步驟任務？
2. 在實際專案中，應該怎麼畫分哪些節點用純 Python 函式寫死、哪些節點才交給 LLM？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 資格檢查該交給 LLM 還是 Python 函式？</summary>

Python 函式。規則是確定的，不需要語言理解，用程式更可靠也更便宜。

</details>

<details>
<summary>2. output 和 message 差在哪裡？</summary>

`output` 傳給下一個節點，`message` 顯示給使用者。

</details>

<details>
<summary>3. 三個並行分支分別花 2、4、3 秒，JoinNode 等多久？</summary>

4 秒，要等最慢的分支完成。

</details>

<details>
<summary>4. 什麼情況下可以讓模型決定流程？</summary>

事先無法畫出固定步驟時，例如依每個學生狀況給建議的學習顧問。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=mo-BeSnVZX4)；另參考 ADK 官方文件的[圖形工作流](https://adk.dev/graphs/)、[路由](https://adk.dev/graphs/routes/)、[資料處理](https://adk.dev/graphs/data-handling/)、[人工輸入](https://adk.dev/graphs/human-input/)與[重試](https://adk.dev/graphs/retry/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #02 Google AI Studio 免費發布與資料分析](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) ｜ [#04 以 A2A 呼叫 Gemini Enterprise 代理 →](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
