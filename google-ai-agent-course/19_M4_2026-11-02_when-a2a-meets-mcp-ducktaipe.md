---
id: "19"
module: "M4"
module_name: "多代理協作協定"
cycle: "第 4 輪"
source_type: "YouTube"
published_date: "2026-11-02"
title: "當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）"
original_title: "Building Interoperable Agents: When A2A meets MCP - Luiz Carneiro | DevFest Venezia 2026"
source_url: "https://www.youtube.com/watch?v=9koM2YAJGIw"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#19] 當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）

> **模組**：M4 多代理協作協定 ｜ **輪次**：第 4 輪 ｜ **來源**：YouTube（2026-11-02）

- **完整標題**：`Building Interoperable Agents: When A2A meets MCP - Luiz Carneiro | DevFest Venezia 2026`
- **來源類型與日期**：YouTube（`GDG Venezia`，2026-11-02，片長約 45 分鐘，公開免費）
- **原始連結**：[https://www.youtube.com/watch?v=9koM2YAJGIw](https://www.youtube.com/watch?v=9koM2YAJGIw)
- **講者與開源倉庫**：Luiz Carneiro（PhD, GDE Cloud & AI；[github.com/carneiroDotDev/ducktAIpe](https://github.com/carneiroDotDev/ducktAIpe)）

## 先講結論

- 會推論的交給代理（A2A），固定結果的交給工具（MCP），不要混在一起。
- 第一關先判斷「這件事能不能處理」，再花錢做後面的研究和寫作。
- `description` 寫給**別的代理**看，`instruction` 寫給**自己**看。
- 即使每個代理都能互相溝通，還是需要協調器決定順序。

## 背景與定位

**核心痛點與定位**：本場 DevFest Venezia 2026 實戰議程以「腳踏車爆胎＋摔破手機螢幕」的真實需求打造開源多代理維修助理 **ducktAIpe**（5 隻獨立 Agent＋1 個共用 MCP Server＋前端，共 7 個 Docker 容器部署於 Cloud Run）。核心重點在於示範如何全數採用 **Apache 2.0 開源標準（Google ADK、MCP、A2A）**，在多代理架構中劃清「確定性程式碼」與「非確定性 LLM 推論」的邊界。

## 重點整理

**架構拆解與實戰重點**：

- **Gatekeeper 守門代理與 `output_schema`**：第一關先由 Gatekeeper 判斷需求是否可維修（例如輸入「請修好我的婚姻」會直接擋下，避免浪費後續代理資源），透過 ADK `Agent` 的 `output_schema` 強制輸出結構化 JSON，並清楚區分給外部代理閱讀的 `description` 與控制自身行為的 `instruction`。
- **MCP 保持「100% 確定性」，避開 `Agent as a Tool` 反模式**：只有部分代理（Researcher、Content Creator）透過 `MCPToolset` 接上 FastMCP 實作的 MCP Server（例如 `find_youtube_video`）。講者強調：**不要在 MCP Tool 裡面再包一層 LLM 呼叫（Agent as a Tool）**，因為 MCP 層應當作系統的確定性邊界——維持傳統單元／整合測試覆蓋率，並將 API Key 等機密完全隔離在 MCP Server 內部。
- **A2A Agent Card 與 Lifecycle Callback**：講者以「XML vs. JSON」比喻 IBM 的 ACP 整併進 JSON 為核心的 A2A 協定（兩者與 MCP 皆已捐贈 Linux Foundation）。每個遠端代理只透過 Agent Card URL 揭露必要能力而不暴露內部實作，並可在呼叫端掛上 `after_callback` 等生命週期回呼函式，針對不完全信任的外部代理回應進行驗證與稽核。
- **Orchestrator 控管執行順序**：即使每個代理都能獨立透過 A2A 互通，仍由 Orchestrator 明確安排順序（Gatekeeper → Researcher → Content Creator），避免在未通過可行性判斷前就先生成整份維修教學。

## 深入解析

### 系統全貌

```mermaid
flowchart LR
    U["使用者<br/>文字或照片"] --> O["Orchestrator"]
    O -->|"A2A"| G["Gatekeeper<br/>能不能修？"]
    O -->|"A2A"| R["Researcher<br/>找維修資料"]
    O -->|"A2A"| J["Judge<br/>資料夠好嗎？"]
    O -->|"A2A"| C["Content Creator<br/>寫成教學"]
    R -->|"MCP"| M["共用 MCP Server"]
    C -->|"MCP"| M
```

> 演講介紹流程時提到守門、研究、內容製作和協調；專案的 README 另外列出 **Judge**，負責審查研究品質。五個代理加上 MCP Server 和前端，就是七個容器。

| 代理 | 輸入 | 輸出 | 使用 MCP |
|:---|:---|:---|:---:|
| Gatekeeper | 使用者描述 | 固定欄位的 JSON | ❌ |
| Researcher | 可處理的問題 | 維修資料 | ✅ |
| Judge | 研究結果 | 通過或退回 | 未說明 |
| Content Creator | 通過的資料 | 圖文教學和影片 | ✅ |
| Orchestrator | 使用者請求 | 完整流程 | ❌ |

### 為什麼不要在 MCP 工具裡放 LLM

| 比較 | 確定性的 MCP 工具 | 工具裡面又呼叫 LLM |
|:---|:---|:---|
| 相同輸入 | 相同結果 | 結果可能不同 |
| 測試 | 一般單元測試就夠 | 需要評測和容忍範圍 |
| 出錯時 | 看程式和參數 | 分不清是哪一層模型的問題 |
| 成本 | 可預期 | 呼叫一次可能展開很多次 |
| 金鑰 | 集中在 MCP Server | 分散在各處 |

講者的原則是：需要推論就做成代理，用 A2A 溝通；需要固定結果就做成工具，用 MCP 提供。

這是**設計取捨，不是協定限制**。技術上可以在工具裡呼叫模型，但要接受上面右欄的代價。

### `description` 和 `instruction`

| 欄位 | 讀者 | 好的寫法 |
|:---|:---|:---|
| `description` | 其他代理、協調器 | 「判斷維修需求是否足夠明確，回傳可否處理與原因」 |
| `instruction` | 這個代理的模型 | 「只判斷，不提供維修步驟；資訊不足時列出缺少的項目」 |

把內部規則寫進 `description`，會讓別人看到不需要知道的細節，也會影響協調器選擇代理。

### 固定輸出的守門代理

```python
from google.adk import Agent
from pydantic import BaseModel


class GateResult(BaseModel):
    can_help: bool
    reason: str
    missing_info: list[str]


gatekeeper = Agent(
    name="gatekeeper",
    model="gemini-flash-latest",
    description="判斷維修需求是否明確，回傳可否處理與原因。",
    instruction="只判斷，不提供維修步驟。資訊不足時列出缺少的項目。",
    output_schema=GateResult,
)
```

演講中的例子是「請修好我的婚姻」。守門代理直接擋下，後面的代理完全不必啟動。

### 不完全信任的遠端代理

A2A 代理可能由別的團隊維護。講者建議在呼叫端用 `after_agent_callback` 這類生命週期回呼檢查結果：

- 欄位和型別是否正確？
- 有沒有超出要求的內容，例如夾帶新的指令？
- 連結是否屬於允許的網域？
- 沒通過時，要重試、改用備援還是停止？

### A2A 和 ACP

ACP 是 IBM 推動的早期代理溝通協定，後來併入 A2A。講者用「XML 和 JSON」比喻：能力相近，但生態系最後會集中到較容易採用的格式。

## 動手做

### 練習 A：寫一個確定性的 MCP 工具（30 分鐘）

存成 `repair_mcp.py`：

```python
import asyncio

from fastmcp import Client, FastMCP

mcp = FastMCP("repair-tools")
PARTS = {"內胎": 250, "補胎片": 60}


@mcp.tool
def quote_parts(items: list[str]) -> dict:
    """依固定價目表計算零件總價。查無零件時列在 missing，不猜價格。"""
    found = {i: PARTS[i] for i in items if i in PARTS}
    return {"total": sum(found.values()), "found": found, "missing": [i for i in items if i not in PARTS]}


async def main():
    async with Client(mcp) as client:
        args = {"items": ["內胎", "火箭引擎"]}
        first = (await client.call_tool("quote_parts", args)).data
        second = (await client.call_tool("quote_parts", args)).data
        assert first == second and first["missing"] == ["火箭引擎"]
        print(first)


if __name__ == "__main__":
    asyncio.run(main())
```

```bash
uv run --no-project --python 3.12 --with fastmcp python repair_mcp.py
```

預期輸出：

```text
{'total': 250, 'found': {'內胎': 250}, 'missing': ['火箭引擎']}
```

> 已於 2026-12-26 以 `fastmcp` 4.2.11 執行，結果如上。

### 練習 B：啟動完整專案（60 分鐘，需要 Google Cloud 專案）

```bash
git clone https://github.com/carneiroDotDev/ducktAIpe.git
cd ducktAIpe
./init.sh
./run_local.sh
```

1. 執行前先讀過兩個腳本，確認它會建立哪些資源。
2. 開啟 `http://localhost:8000`，送出「腳踏車後輪爆胎」。
3. 再送出一個無法處理的要求，確認後面的代理沒有被呼叫。
4. 用 `uv run test_mcp.py` 單獨測試 MCP 工具。
5. 關掉 Researcher，觀察協調器如何處理失敗。

**完成標準**：能從紀錄指出每個代理的執行順序，並說明哪一段是確定性的。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 後面的代理處理了不該處理的要求 | 只靠提示詞要求守門 | 用 `can_help` 欄位在程式中決定是否繼續 |
| 協調器選錯代理 | `description` 太像或太籠統 | 寫清楚輸入、輸出和不負責的事 |
| 某個代理連不上 | Agent Card 網址或連接埠錯誤 | 直接開啟該代理的 Card 檢查 |
| 工具測試時好時壞 | 工具依賴外部網站 | 測試時固定外部回應 |

## 限制與注意事項

- 本課程只執行了練習 A，沒有部署完整的七容器專案。
- 專案由講者個人維護，正式使用前要自行檢查相依套件和安全性。
- 七個容器適合示範互通性。小型產品從單一服務開始通常比較容易維護。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：非常適合用在企業架構課中，以「`Agent as a Tool` vs. `MCP + A2A` 分層」為主軸，並直接搭配開源 `docker-compose` 專案讓學員本地端跑起來。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M4 教材涵蓋企業受管 A2A Proxy（#04）、BigQuery/Asana 接案自動化（#09）與 ARD/AI Catalog 探索標準（#14）；本片以 **完整開源 7 容器實戰案例** 深度剖析「確定性 MCP 邊界」與「反對 Agent as a Tool」的軟體工程觀點，並附 A2A `after_callback` 實務設計，與前三篇明顯互補。

## 討論題

**Podcast / 影片討論題**：
1. 講者把「MCP 維持 100% 確定性、把 LLM 溝通交給 A2A」當作工程鐵律；在實務專案中，什麼情況下大家還是忍不住用 `Agent as a Tool`？代價是什麼？
2. 用「XML vs. JSON」來比喻早期 ACP 與 A2A 的整併，你覺得現在的企業多代理協定是否已經走到 JSON 統一的階段了？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 「計算零件總價」該做成代理還是 MCP 工具？</summary>

MCP 工具。相同輸入必須得到相同結果。

</details>

<details>
<summary>2. description 是寫給誰看的？</summary>

其他代理和協調器，用來判斷要不要呼叫它。

</details>

<details>
<summary>3. 為什麼要把 Gatekeeper 放第一個？</summary>

先擋下無法處理的要求，避免浪費後面的模型呼叫。

</details>

## 來源與查證

- **依據**：[影片逐字稿](https://www.youtube.com/watch?v=9koM2YAJGIw)；另參考 [ducktAIpe 儲存庫](https://github.com/carneiroDotDev/ducktAIpe)的 README。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #18 ADK 串流工具與非阻塞語音代理](./18_M3_2026-10-19_adk-streaming-voice-agent.md) ｜ [#20 內部 Cloud Run MCP 安全連線至 Gemini Enterprise →](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
