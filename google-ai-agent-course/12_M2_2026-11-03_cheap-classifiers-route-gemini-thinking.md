---
id: "12"
module: "M2"
module_name: "應用層與快速原型"
cycle: "第 3 輪"
source_type: "Blog"
published_date: "2026-11-03"
title: "用輕量分類器路由 Gemini 與思考層級"
original_title: "Cost per task: Using cheap classifiers to route across Gemini models and thinking levels"
source_url: "https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#12] 用輕量分類器路由 Gemini 與思考層級

> **模組**：M2 應用層與快速原型 ｜ **輪次**：第 3 輪 ｜ **來源**：Blog（2026-11-03）

- **完整標題**：`Cost per task: Using cheap classifiers to route across Gemini models and thinking levels`
- **來源類型與日期**：Google Developers Blog（Sergio Villani，Technical Solutions Google Cloud AI，2026-11-03）
- **原始連結**：[https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/](https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/)

## 先講結論

- 看「每完成一件任務花多少錢」，不要只看 Token 單價。
- 先把 **Flash 設成 `LOW` 思考**。原文 50 題全對，很多團隊到這一步就夠了。
- `maxOutputTokens` 是天花板，不是思考量旋鈕。調低它省不到錢，還會把難題截斷。
- 關鍵字規則在自己寫的題目上很準，換成沒看過的題目就從 93.8% 掉到 70.6%。

## 背景與定位

**核心痛點與定位**：雖然每百萬 Token 價格持續下降，但自主代理的總帳單卻不斷攀升。真正決定生產經濟效益的指標不再是 Token 單價，而是 **「每成功完成一項任務的成本（Cost per successful task）」**（包含重試、工具呼叫與內部 Thinking Token）。

## 重點整理

**50 題 Coding-Agent 基準測試關鍵發現**：

- **Regex／長度啟發式路由會在新任務崩盤**：在 16 題開發集上，寫死的關鍵字與超過 35 字規則達 93.8% 一致率；但在 34 題未見過的新任務上 **暴跌 23.2 個百分點至 70.6%**（例如從 YAML 抓 port 因超過 35 字被誤判複雜，而精簡的 Python 可變預設參數陷阱卻被誤判簡單）。改用 **單一原子的是非題（Noul）** 詢問 TypeSafe Jev 分類器（「是否需要多步驟計算、模擬或邏輯推演？」），在未見測試集達成 **34/34（100%）**，整體達 **48/50（96.0%）**。
- **`maxOutputTokens` 不是思考預算旋鈕**：將 `gemini-3.8-flash` 的 `maxOutputTokens` 壓低到 300 並不能減少簡單任務的 Thinking Token 消耗，反而截斷了 7 題困難任務（6 題無答案、1 題錯誤）。正確做法是直接調整 **`thinkingLevel: "LOW"`**。
- **最佳路由組合**：測試中最強的單一無路由基準是 **Gemini 3.8 Flash（`LOW` 思考）**，答對全部 50 題。加上 Jev 路由後（簡單題先送 **Flash-Lite**，複雜題升級至 **Flash `LOW`**），同樣維持 **50/50（100%）正確率**，同時降低延遲與成本。
- **Routing 與 Context Caching 的拉鋸**：Context Caching 可省下 75%–90% 重送大型脈絡的費用，但快取綁定單一模型；若每輪都在 Flash-Lite 與 Flash 間切換會損失快取優勢。實務解法：**短小獨立任務（如 Log 解析、Schema 檢查）做路由；長脈絡對話維持單一模型**。此外也可考慮將開源權重模型 DiffusionGemma 透過 Cloud Run／GPU 自行部署為分類路由器。

## 深入解析

### 每成功任務成本怎麼算

```text
每成功任務成本 =（所有呼叫＋重試＋工具＋思考 Token 的花費）÷ 通過驗證的任務數
```

分母是**通過驗證**的任務，不是送出的任務。答錯的便宜模型，分母會變小，單位成本反而上升。

### 實驗怎麼設計

| 項目 | 內容 |
|:---|:---|
| 題目 | 50 題：16 題開發用，34 題事先沒看過 |
| 類型 | 7 類：事實擷取、schema 驗證、短分類、單步程式檢查、狀態模擬、數學邏輯、語言陷阱 |
| 難易標記 | 人工標記 |
| 分類器 | TypeSafe Jev，一次前向計算，回傳 0 到 1 的機率 |

原文聲明 Google 和 TypeSafe **沒有合作關係，也不是背書**。同樣的做法可以換成其他分類器，例如自架的 DiffusionGemma。

### 路由規則比較

| 規則 | 開發題（16） | 沒看過的題目（34） | 全部（50） |
|:---|---:|---:|---:|
| 關鍵字＋超過 35 字 | 93.8% | 70.6% | 78% |
| 單一是非題＋分類器 | 14／16 | 34／34 | 96% |

（關鍵字規則的 78% 由 15＋24 題換算得出。）

關鍵字規則為什麼會失敗：

| 題目 | 規則的判斷 | 實際上 |
|:---|:---|:---|
| 從很長的 Kubernetes YAML 找 port | 太長，判為困難 | 簡單，看到就能答 |
| 從 traceback 找行號 | 太長，判為困難 | 簡單 |
| Python 可變預設參數連續呼叫 | 很短，判為簡單 | 困難，要逐步模擬 |
| `{1: "a", True: "b", 1.0: "c"}` 有幾個鍵 | 很短，判為簡單 | 困難，要懂雜湊規則 |

**長度不等於難度。** 真正有用的是一次只問一件事：「回答這題，是否需要一次以上的連續計算、模擬或推論？」

### 不同設定的結果

| 設定 | 答對 | 重點 |
|:---|:---:|:---|
| Flash，輸出上限 300 | 43／50 | 25 題難題壞了 7 題：6 題沒答案，1 題答錯 |
| Flash，`LOW` 思考 | **50／50** | 最強的無路由基準 |
| Flash-Lite 單獨使用 | 44／50 | 簡單題約半秒，但漏了 6 題難題 |
| 關鍵字路由 | 48／50 | 比較便宜，但那是因為有題目答錯 |
| 分類器路由：Flash-Lite → Flash `LOW` | **50／50** | 還能同時降低成本和等待時間 |

（前三列中，43 與 44 由原文的答錯題數換算。）

兩個延伸結論：

- **便宜選項沒有真的省，路由就沒有意義。** 把簡單題送到「輸出上限 300」的 Flash，花費沒有下降。
- **升級目標太強也不划算。** 難題送到預設思考的 Flash，比全部都用 `LOW` 還貴。

### 路由和快取會互相抵消

快取能讓重複的長脈絡便宜 75% 到 90%，但快取**只屬於一個模型**。每一輪都換模型，折扣就沒了。

```mermaid
flowchart TD
    A["新任務"] --> B{"有很長的共用脈絡？<br/>例如整個程式庫"}
    B -->|"有"| C["固定同一個模型<br/>保住快取折扣"]
    B -->|"沒有"| D{"需要多步驟推論？"}
    D -->|"不需要"| E["Flash-Lite"]
    D -->|"需要"| F["Flash，LOW 思考"]
```

## 動手做

### 練習：用自己的題目比較三種策略（60 分鐘）

下面的程式只用標準函式庫，成本是**教學用假設**，不是實際價格：

```python
TASKS = [  # (題目, 是否真的需要多步驟)
    ("從這段很長的 Kubernetes YAML 找出 containerPort " + "設定 " * 40, False),
    ("從 traceback 找出出錯的行號 " + "log " * 40, False),
    ("這個字串是不是合法的 JSON？", False),
    ("def f(x, a=[]): a.append(x); return a 連續呼叫三次的結果？", True),
    ("{1:'a', True:'b', 1.0:'c'} 最後有幾個鍵？", True),
    ("計算這個 sequence 對 7 取 modulo 後的第 10 項", True),
]
COST = {"light": 1.0, "strong": 4.0}


def by_keyword(q):
    return any(w in q for w in ("sequence", "modulo", "race condition")) or len(q.split()) > 35


def by_label(q):  # 代替分類器；實作時換成真正的分類器呼叫
    return dict(TASKS)[q]


def evaluate(route):
    cost = ok = agree = 0
    for q, hard in TASKS:
        strong = route(q)
        cost += COST["strong" if strong else "light"]
        ok += strong or not hard  # 假設輕量模型答不出多步驟題
        agree += strong == hard
    return agree, ok, cost, cost / ok


for name, route in (("關鍵字與長度", by_keyword), ("理想分類器", by_label), ("全部用強模型", lambda q: True)):
    agree, ok, cost, unit = evaluate(route)
    print(f"{name}: 一致 {agree}/6, 成功 {ok}/6, 總成本 {cost:.0f}, 每成功任務 {unit:.2f}")
```

執行結果：

```text
關鍵字與長度: 一致 2/6, 成功 4/6, 總成本 15, 每成功任務 3.75
理想分類器: 一致 6/6, 成功 6/6, 總成本 15, 每成功任務 2.50
全部用強模型: 一致 3/6, 成功 6/6, 總成本 24, 每成功任務 4.00
```

注意前兩列的總成本一樣，但每成功任務成本差了 50%。

接著換成自己的情境：

1. 收集 30 題真實任務，由兩個人各自標記難易，不一致的再討論。
2. 其中 10 題用來調整規則，另外 20 題先收起來。
3. 把 `COST` 換成帳單上的實際平均值。
4. 規則定案後才拿出那 20 題測試，記錄落差。

**完成標準**：能說明路由比「全部用 Flash `LOW`」好多少。沒有比較好，就不要加路由。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 模型回空白或答到一半 | 思考用光了輸出上限 | 提高 `maxOutputTokens`，改用 `thinkingLevel` 控制思考 |
| 加了路由帳單反而上升 | 快取折扣消失 | 長脈絡任務固定用同一個模型 |
| 測試很準，上線很差 | 用同一批題目寫規則又驗證 | 保留沒看過的測試題 |
| 資安審查題被拒答 | 各模型設定的安全行為不同 | 上線前用實際題目測試該模型 |

## 限制與注意事項

- 每種設定只跑一次、共 50 題、由人工標難度。原文自己列出這些限制，不能當成普遍結論。
- 原文提到 Gemini 3.1 Pro 拒答了兩題程式資安審查題，而 Flash 有回答。
- 自架分類器依 GPU 使用時間計費，流量小的時候不一定划算。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：可做成「FinOps × AI 架構」的經典教材，直接打破開發者常見的兩個迷思——「調低 `maxOutputTokens` 能省錢」與「用 Regex 判斷 prompt 難易度」。

## 和其他教材的關係

**去重評估**：保留（互補）。從「成本與模型路由」角度深度強化 M2 應用層設計，與 M5 的 Token 濫用偵測（#10）前後呼應。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼在評估 AI Agent 成本時，「每成功任務成本」比「每百萬 Token 單價」重要得多？
2. 面對「模型路由省運算費」與「Context Caching 省脈絡費」的衝突，實務團隊該怎麼切分任務流？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 調低 maxOutputTokens 為什麼省不到錢？</summary>

簡單題本來就用不到上限；難題則會在思考途中被截斷。

</details>

<details>
<summary>2. 要讓模型少想一點，該調哪個參數？</summary>

`thinkingLevel`，例如設成 `LOW`。

</details>

<details>
<summary>3. 什麼任務不適合每輪換模型？</summary>

帶有很長共用脈絡的對話，因為快取綁定單一模型。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #11 Google Antigravity 手機 App 派工實作](./11_M1_2026-12-23_google-antigravity-mobile-app.md) ｜ [#13 Antigravity CLI（agy）入門教學 →](./13_M3_2026-12-01_antigravity-cli-agy-tutorial.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
