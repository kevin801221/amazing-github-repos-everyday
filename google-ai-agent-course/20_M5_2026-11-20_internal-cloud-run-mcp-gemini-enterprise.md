---
id: "20"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-11-20"
title: "內部 Cloud Run MCP 安全連線至 Gemini Enterprise"
original_title: "How to securely connect internal Cloud Run MCP servers to Gemini Enterprise"
source_url: "https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#20] 內部 Cloud Run MCP 安全連線至 Gemini Enterprise

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-11-20）

- **完整標題**：`How to securely connect internal Cloud Run MCP servers to Gemini Enterprise`
- **來源類型與日期**：Google Developers Blog（Neeraj Agrawal，Forward Deployed Engineer Google Cloud，2026-11-20）
- **原始連結**：[https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/)

## 先講結論

- Cloud Run 設成只收內部流量後，Gemini Enterprise 從公開網路呼叫會得到 **404**。這是正常的阻擋，不是網址打錯。
- 需要兩座橋：第一座把流量送進你的 VPC，第二座從 VPC 私下連到 Cloud Run。
- DNS 只覆寫**這一個服務的完整網域**，不要覆寫整個 `*.run.app`。
- 每次呼叫檢查兩個身分：哪個**服務**在呼叫，以及哪個**人**在使用。

## 背景與定位

**核心痛點與定位**：企業把自訂 StreamableHTTP MCP Server 部署到 Cloud Run 後，一旦切到正式環境的 **internal-only ingress**（禁止公開連網），Gemini Enterprise 預設的公開呼叫會直接被擋成 HTTP 404；若共用 Shared VPC 又覆寫整組 `*.run.app` DNS，還會癱瘓其他服務。本文提供 5 步驟私網架構與雙重驗證設計，一次解決三大企業資安難題。

## 重點整理

**三大核心機制與實戰重點**：

- **雙橋私網路由（Two-Bridge Private VPC Routing）**：Bridge 1 由 Google 受管的區域 **Egress Agent Gateway**（Agent-to-Anywhere 模式）透過 **PSC Network Attachment** 連進企業 VPC；Bridge 2 再連往無伺服器的 Cloud Run 前端，可選 **Option A：Subnet Private Google Access（`199.36.153.8/30`）**（標準保留預設路由 VPC）或 **Option B：Global PSC Endpoint for Google APIs（`240.0.0.10`）**（連 `0.0.0.0/0` 都被刪除的隔離 VPC 也能通）。
- **FQDN 單域名 Private Cloud DNS（Shared VPC 不撞名）**：只針對該 MCP 服務的**完整單一網域名稱（FQDN）**建立 Private Cloud DNS Zone 並與 Agent Gateway 做 DNS Peering，靠最長後綴匹配確保其他數百個 Cloud Run 服務完全不受影響；TLS SNI 與 HTTP `Host` header 仍保留原始服務域名以利精準導流。
- **雙標頭身分驗證（Dual-Header Auth）**：每次工具呼叫同時攜帶兩個標頭——基礎設施層 `X-Serverless-Authorization`（Gemini Enterprise 服務代理的 OIDC ID Token，由 Cloud Run IAM 驗簽後剝離）與應用層 `Authorization: Bearer`（終端使用者的 OAuth 2.0 Access Token，原封不動交給 MCP 內的 `OAuth2ValidationMiddleware` 驗證個人權限）。
- **5 步驟落地流程**：鎖定 Cloud Run `internal-only` + IAM → 建立 VPC / PSC Network Attachment / Egress Agent Gateway → 設定單一 FQDN Private Cloud DNS 與 Peering → 在 Gemini Enterprise 綁定 Gateway 並註冊 OAuth 2.0 與 Actions 模式 → 透過 Cloud Logging 驗證私網工具呼叫與雙重驗證皆通過。

## 深入解析

### 流量怎麼走

```mermaid
flowchart LR
    U["使用者"] --> GE["Gemini Enterprise"]
    GE --> GW["Egress Agent Gateway"]
    GW -->|"橋 1<br/>PSC Network Attachment"| VPC["企業 VPC"]
    DNS["私有 DNS<br/>單一 FQDN"] -.-> GW
    VPC -->|"橋 2<br/>PGA 或 PSC Endpoint"| CR["Cloud Run<br/>internal-only"]
    CR --> IAM{"Cloud Run IAM<br/>服務身分"}
    IAM --> MW{"MCP 中介層<br/>使用者身分"}
    MW --> TOOL["執行工具"]
```

### 第二座橋怎麼選

| 比較 | A：Private Google Access | B：全域 PSC Endpoint |
|:---|:---|:---|
| 位址 | `199.36.153.8/30` | 例如 `240.0.0.10` |
| 額外端點 | 不用 | 要建立一個 |
| 需要預設網際網路路由 | 需要保留 `0.0.0.0/0` | 不需要 |
| 適合 | 一般 VPC | 完全隔離的 VPC |

不確定時，先問網路團隊：「這個 VPC 的 `0.0.0.0/0` 路由還在嗎？」還在就選 A。

### 為什麼只能覆寫單一網域

| 做法 | 對其他服務的影響 |
|:---|:---|
| 私有區域設成 `*.run.app` | 整個 Shared VPC 的 Cloud Run 都可能連不到 |
| 私有區域只設 `my-mcp-xxx.run.app` | 其他服務照常解析 |

Cloud DNS 使用最長後綴匹配，所以只有完全符合的網域會走私有位址。連線時仍保留原本的 TLS SNI 和 `Host`，Cloud Run 才知道要送給哪個服務。

### 兩個標頭各證明什麼

| 標頭 | 內容 | 誰檢查 | 少了會怎樣 |
|:---|:---|:---|:---|
| `X-Serverless-Authorization` | Gemini Enterprise 服務代理的 OIDC 權杖 | Cloud Run IAM，檢查後移除 | 同網路的其他服務也能呼叫 |
| `Authorization: Bearer` | 使用者的 OAuth 權杖 | MCP Server 的中介層 | 所有人都用同一種權限讀資料 |

中介層的核心邏輯（依原文精簡，`verify_google_token` 需自行實作）：

```python
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.responses import JSONResponse


class UserAuthMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request, call_next):
        if request.url.path == "/health":
            return await call_next(request)
        scheme, _, token = request.headers.get("authorization", "").partition(" ")
        user = await verify_google_token(token) if scheme.lower() == "bearer" else None
        if user is None:
            return JSONResponse({"error": "需要有效的使用者權杖"}, status_code=401)
        request.state.user = user
        return await call_next(request)
```

驗證權杖時不能只看「格式正確」，還要檢查簽章或向發行者查證、有效期限、發給哪個用戶端，以及權限範圍。

### 五個設定步驟

| 步驟 | 做什麼 | 完成後怎麼驗證 |
|:---|:---|:---|
| 1. 鎖定服務 | internal-only，並把 Invoker 給 Gemini Enterprise 服務代理 | 從公開網路呼叫會失敗 |
| 2. 建立網路 | 子網路、PSC Network Attachment、Egress Agent Gateway、對外授權政策 | 附件狀態為已接受 |
| 3. 設定 DNS | 單一 FQDN 的私有區域和 Peering | 其他 `run.app` 服務仍正常 |
| 4. 註冊 | 綁定 Gateway，註冊 MCP、OAuth，開啟 Actions | 看得到工具清單 |
| 5. 檢查紀錄 | 在 Gemini Enterprise 執行測試 | Cloud Logging 顯示兩層驗證都通過 |

## 動手做

### 練習：先做紙上演練，再碰雲端（60 分鐘）

1. 不看圖，畫出從使用者到 MCP 工具的完整路徑。
2. 在圖上標出 DNS 解析、服務身分檢查和使用者身分檢查的位置。
3. 為四種請求預測結果：

| 請求 | 預期結果 |
|:---|:---|
| 從公開網路直接呼叫 | 404 |
| 內部流量，但沒有服務權杖 | 由 Cloud Run IAM 拒絕 |
| 有服務權杖，沒有使用者權杖 | 中介層回 401 |
| 兩個權杖都正確 | 成功 |

4. 在本機用測試框架替中介層寫後兩種情況的測試。
5. 有權限的人，再使用官方參考專案的腳本部署到**測試專案**。

**完成標準**：看到 404、502、401 時，能說出分別是哪一層的問題。

## 常見問題與排查

| 狀態 | 代表哪一層 | 處理方式 |
|:---|:---|:---|
| 404 | Cloud Run 邊緣拒絕公開流量 | 確認流量經過 Egress Gateway，沒有走公開網路 |
| 502 或逾時 | DNS 解析到公開位址，PSC 出不去 | 檢查單一 FQDN 的私有區域與 Peering |
| 403 | 服務代理沒有 Invoker 權限 | 檢查 Cloud Run IAM |
| 401 | 使用者權杖缺少或過期 | 檢查 OAuth 設定與中介層 |
| 其他 Cloud Run 服務突然失效 | 覆寫了 `*.run.app` | 立即縮小為單一 FQDN |

## 限制與注意事項

- 原文架構的區域是 `us-central1` 或 `europe-west1`，其他區域請先查官方文件。
- 這項設定會影響共用網路。先在測試專案進行，並請網路管理員審核。
- 本課程沒有部署過這套架構，內容根據原文整理。403 的對應是依 Cloud Run IAM 一般行為補充。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：非常適合作為 M5 企業資安與網路架構壓軸案例，讓架構師與資安長直接看懂「**無公網暴露 + 服務級 IAM + 人員級 OAuth 2.0 + Shared VPC 零衝擊**」如何落地。

## 和其他教材的關係

**去重評估**：保留（互補）。既有 M5 教材涵蓋基礎 Cloud Run 部署避坑（#05）、Token 濫用異常偵測（#10）與企業平台總覽（#15），本篇補齊先前最欠缺的 **VPC 私網路由（PSC / PGA）、DNS 隔離與雙標頭驗證** 實戰細節，與前三篇完全互補。

## 討論題

**Podcast / 影片討論題**：
1. 為什麼企業資安審查常常堅持「服務級 IAM 驗證」和「終端使用者 OAuth 2.0」缺一不可？少了其中一層各自會開出什麼破口？
2. 在 Shared VPC 動輒上百個微服務的環境裡，只針對單一 FQDN 做 Private DNS Peering 的做法，除了 MCP 之外還能套用在哪些 AI 元件？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 看到 404 一定是服務不存在嗎？</summary>

不一定。只收內部流量的 Cloud Run 會對公開呼叫回 404。

</details>

<details>
<summary>2. 為什麼有服務身分還要使用者權杖？</summary>

服務身分只能證明來自 Gemini Enterprise，不能證明是哪個人、可以看哪些資料。

</details>

<details>
<summary>3. VPC 沒有預設網際網路路由時，該選哪座橋？</summary>

全域 PSC Endpoint。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #19 當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) ｜ [#21 Gemini Computer Use on Mac 免費實測 →](./21_M1_2026-12-18_gemini-computer-use-mac-free.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
