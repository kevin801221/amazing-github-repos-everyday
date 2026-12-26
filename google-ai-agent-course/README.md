# 🎓 Google AI Agent 生態系課程教材庫（24 篇）

[⬅ 返回 Awesome AI Agent Engineering 首頁](../README.md)

這是一套繁體中文的 **Google AI Agent 實作課程**，截至 **2026-12-26** 共 **24 篇**，依 **M1–M5 五大模組**輪替收錄。每篇都從一支影片或一篇官方技術文章出發，整理成可以自學、也可以直接拿去上課的教材。

**快速前往**：[怎麼使用](#怎麼使用這套教材) · [學習路線](#學習路線) · [五大模組](#五大模組) · [教材總索引](#教材總索引24-篇) · [可執行範例](#可直接執行的範例) · [整合專題](#整合專題) · [選型對照](#選型對照) · [更名對照](#2026-官方更名對照) · [趨勢](#跨篇觀察五個趨勢) · [名詞速查](#名詞速查) · [討論題庫](#跨模組討論題庫) · [候補清單](#後續候補清單2-筆) · [可信度與更正](#資料可信度與更正紀錄)

## 怎麼使用這套教材

每篇都用相同結構，可以只讀需要的部分：

| 你想要 | 讀這幾段 | 約略時間 |
|:---|:---|---:|
| 快速知道重點 | 先講結論、重點整理 | 3 分鐘 |
| 真正理解原理 | 深入解析、常見問題與排查 | 15–20 分鐘 |
| 會做 | 動手做，並達到「完成標準」 | 20–120 分鐘 |
| 拿去上課 | Demo 切角、討論題、自我檢核 | 依課程安排 |

## 學習路線

### 依角色選擇

| 角色 | 建議順序 | 完成後能做到 |
|:---|:---|:---|
| **完全新手** | [#01](./01_M1_2026-10-10_inside-the-gemini-agent.md) → [#11](./11_M1_2026-12-23_google-antigravity-mobile-app.md) → [#17](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) → [#02](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) | 派工給代理，並做出一個上線的小工具 |
| **產品經理、顧問** | [#01](./01_M1_2026-10-10_inside-the-gemini-agent.md) → [#17](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) → [#22](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md) → [#12](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) → [#15](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) | 做出原型，並說清楚成本和上線條件 |
| **低程式碼使用者** | [#07](./07_M2_2026-12-01_n8n-agents-free-gemini-api.md) → [#21](./21_M1_2026-12-18_gemini-computer-use-mac-free.md) → [#02](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) → [#09](./09_M4_2026-06-02_mcp-adk-bigquery-project-intake.md) | 把日常流程交給代理，但保留人工核准 |
| **後端工程師** | [#13](./13_M3_2026-12-01_antigravity-cli-agy-tutorial.md) → [#03](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) → [#23](./23_M3_2026-06-05_antigravity-2-adlc-automation.md) → [#19](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) → [#05](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) | 寫出、評測並部署一個可靠的代理 |
| **行動與裝置端工程師** | [#06](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) → [#16](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) → [#22](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md) → [#18](./18_M3_2026-10-19_adk-streaming-voice-agent.md) | 決定哪些 AI 工作留在裝置上 |
| **架構師、資安** | [#15](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) → [#04](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) → [#20](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) → [#14](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) → [#10](./10_M5_2026-12-03_agent-anomaly-detection.md) → [#24](./24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) | 設計身分、網路、權限和稽核 |

### 依時間選擇

| 時間 | 安排 |
|:---|:---|
| **半天體驗課** | #01 開場示範 → #11 手機派工 → #17 做小工具 → #15 用四支柱收尾 |
| **兩天工作坊** | 第一天：#17、#02、#03；第二天：#19、#23、#05 |
| **八週課程** | 第 1 週 M1；第 2–3 週 M2；第 4–5 週 M3；第 6 週 M4；第 7 週 M5；第 8 週整合專題 |

## 五大模組

```mermaid
flowchart LR
    M1["M1 會用<br/>個人終端與遠端操作"] --> M2["M2 會做<br/>應用與原型"]
    M2 --> M3["M3 會寫<br/>代理開發框架"]
    M3 --> M4["M4 會接<br/>多代理協作"]
    M4 --> M5["M5 會管<br/>部署與治理"]
```

難度：🟢 不用寫程式 ｜ 🟡 需要基本技術概念 ｜ 🔴 需要開發或雲端經驗

### M1 個人終端與遠端操作（5 篇）

**學完能回答**：工作該交給雲端代理、自己的電腦，還是裝置上的小模型？

| # | 一句話重點 | 難度 | 動手做 |
|:---:|:---|:---:|:---|
| [01](./01_M1_2026-10-10_inside-the-gemini-agent.md) | 同一個代理貫穿桌面、Workspace、手機和 CLI | 🟢 | 畫出團隊的「一個代理、四個介面」 |
| [06](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) | 只要做判斷時，不必讓模型寫字 | 🟡 | 設計先地端、後雲端的收據檢查 |
| [11](./11_M1_2026-12-23_google-antigravity-mobile-app.md) | 手機派工要選 Remote，並改成先審核 | 🟢 | 用手機做出會議議程網頁 |
| [16](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) | GPU 追求速度，NPU 追求省電 | 🔴 | 量測自己電腦的三種輸入長度 |
| [21](./21_M1_2026-12-18_gemini-computer-use-mac-free.md) | 代理在虛擬螢幕填表，人按最後一鍵 | 🟢 | 從 PDF 填表，但不送出 |

### M2 應用層與快速原型（5 篇）

**學完能回答**：怎麼在一天內做出有人用、看得到數據、成本可控的原型？

| # | 一句話重點 | 難度 | 動手做 |
|:---:|:---|:---:|:---|
| [02](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) | 免費上線 10 個 App，還能看資料和流量 | 🟢 | 30 分鐘交付報名表 |
| [07](./07_M2_2026-12-01_n8n-agents-free-gemini-api.md) | 先發布工具，再發布代理 | 🟡 | 不會亂報價的業務助理 |
| [12](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) | 看每成功任務成本，不看 Token 單價 | 🟡 | 比較三種路由策略 |
| [17](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) | 先測「做不到」的情況 | 🟢 | 有互斥規則的抽籤 App |
| [22](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md) | APK 裡的金鑰等於公開 | 🟡 | 能隔離兩個帳號資料的 Android App |

### M3 代理開發框架（5 篇）

**學完能回答**：哪些步驟寫成程式，哪些交給模型，又怎麼證明它可靠？

| # | 一句話重點 | 難度 | 動手做 |
|:---:|:---|:---:|:---|
| [03](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) | 流程寫在圖裡，不寫在提示詞裡 | 🔴 | 可執行的退款審核流程 |
| [08](./08_M3_2026-10-15_google-adk-recipes-tour.md) | 範例庫開始寫給 AI 讀 | 🟡 | 把團隊知識包成技能 |
| [13](./13_M3_2026-12-01_antigravity-cli-agy-tutorial.md) | 核准前看動作、範圍和來源 | 🟢 | 安全完成第一個終端機任務 |
| [18](./18_M3_2026-10-19_adk-streaming-voice-agent.md) | 查詢一樣久，但不再沉默 | 🔴 | 為五個工具選擇執行方式 |
| [23](./23_M3_2026-06-05_antigravity-2-adlc-automation.md) | 部署前先過 20 題評測 | 🔴 | 能通過評測的 SRE 分流代理 |

### M4 多代理協作協定（5 篇）

**學完能回答**：什麼時候用 A2A，什麼時候用 MCP，怎麼信任別人的代理？

| # | 一句話重點 | 難度 | 動手做 |
|:---:|:---|:---:|:---|
| [04](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) | HTTP 200 不代表代理有執行 | 🔴 | 為 ITSM Webhook 選對入口 |
| [09](./09_M4_2026-06-02_mcp-adk-bigquery-project-intake.md) | 先並行收集，再循序評分 | 🔴 | 用假資料做並行彙整 |
| [14](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) | 找得到不等於可以用 | 🟡 | 查公開目錄並寫自己的清單 |
| [19](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) | 會推論的用 A2A，固定結果的用 MCP | 🔴 | 可執行的確定性 MCP 工具 |
| [24](./24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) | 先查業務定義，再寫 SQL | 🔴 | 可執行的 SQL 護欄 |

### M5 雲端正式部署與治理（4 篇）

**學完能回答**：代理上線後，誰能用、花多少、出事時怎麼查？

| # | 一句話重點 | 難度 | 動手做 |
|:---:|:---|:---:|:---|
| [05](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) | 第一個壞掉的通常是記憶 | 🔴 | 重現並修好對話遺失 |
| [10](./10_M5_2026-12-03_agent-anomaly-detection.md) | 看行為，不看總量 | 🟡 | 第一階段統計規則 |
| [15](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) | 用四支柱檢查有沒有漏掉 | 🟡 | 審查一個代理提案 |
| [20](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) | 同時檢查服務身分和使用者身分 | 🔴 | 紙上推演四種請求 |

## 教材總索引（24 篇）

| # | 輪次 / 模組 | 來源 / 日期 | 教材筆記（Markdown） | 原始來源 |
| :--- | :--- | :--- | :--- | :--- |
| 01 | 第 1 輪 · M1 | YouTube · 2026-10-10 | [Inside the Gemini Agent：跨終端雲端代理](./01_M1_2026-10-10_inside-the-gemini-agent.md) | [原始連結](https://www.youtube.com/watch?v=xgYDSQbY9n4) |
| 02 | 第 1 輪 · M2 | Blog · 2026-12-15 | [Google AI Studio 免費發布與資料分析](./02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) | [原始連結](https://developers.googleblog.com/publish-more-apps-google-ai-studio/) |
| 03 | 第 1 輪 · M3 | YouTube · 2026-12-19 | [Google ADK 2.0 Graph Workflows 實戰](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) | [原始連結](https://www.youtube.com/watch?v=mo-BeSnVZX4) |
| 04 | 第 1 輪 · M4 | Blog · 2026-12-17 | [以 A2A 呼叫 Gemini Enterprise 代理](./04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) | [原始連結](https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/) |
| 05 | 第 1 輪 · M5 | YouTube · 2026-11-30 | [Deploy ADK to Cloud Run 避坑](./05_M5_2026-11-30_deploy-adk-to-cloud-run.md) | [原始連結](https://www.youtube.com/watch?v=OOagrOkppgQ) |
| 06 | 第 2 輪 · M1 | Blog · 2026-12-08 | [Google AI Edge Gallery 地端結構化決策](./06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) | [原始連結](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/) |
| 07 | 第 2 輪 · M2 | YouTube · 2026-12-01 | [n8n Agents 搭配免費 Gemini API 避坑](./07_M2_2026-12-01_n8n-agents-free-gemini-api.md) | [原始連結](https://www.youtube.com/watch?v=66L0WM9-hY4) |
| 08 | 第 2 輪 · M3 | Blog · 2026-10-15 | [google/adk-recipes 三層式 Repo 導覽](./08_M3_2026-10-15_google-adk-recipes-tour.md) | [原始連結](https://developers.googleblog.com/three-layers-one-repo-a-tour-of-googleadk-recipes/) |
| 09 | 第 2 輪 · M4 | YouTube · 2026-06-02 | [MCP + ADK + BigQuery 自動化接案](./09_M4_2026-06-02_mcp-adk-bigquery-project-intake.md) | [原始連結](https://www.youtube.com/watch?v=okx6dUzDPRY) |
| 10 | 第 2 輪 · M5 | Blog · 2026-12-03 | [Agent Anomaly Detection 異常偵測](./10_M5_2026-12-03_agent-anomaly-detection.md) | [原始連結](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/) |
| 11 | 第 3 輪 · M1 | YT Shorts · 2026-12-23 | [Google Antigravity 手機 App 派工實作](./11_M1_2026-12-23_google-antigravity-mobile-app.md) | [原始連結](https://www.youtube.com/shorts/hvYW2BOyrbw) |
| 12 | 第 3 輪 · M2 | Blog · 2026-11-03 | [用輕量分類器路由 Gemini 與思考層級](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) | [原始連結](https://developers.googleblog.com/cost-per-task-using-cheap-classifiers-to-route-across-gemini-models-and-thinking-levels/) |
| 13 | 第 3 輪 · M3 | YT Shorts · 2026-12-01 | [Antigravity CLI（agy）入門教學](./13_M3_2026-12-01_antigravity-cli-agy-tutorial.md) | [原始連結](https://www.youtube.com/shorts/11SWMWMczwI) |
| 14 | 第 3 輪 · M4 | Blog · 2026-12-14 | [ARD 與 AI Catalog 信任探索標準](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) | [原始連結](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/) |
| 15 | 第 3 輪 · M5 | YouTube · 2026-11-29 | [Gemini Enterprise Agent Platform 全景](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) | [原始連結](https://www.youtube.com/watch?v=mb3SLPZxRcE) |
| 16 | 第 4 輪 · M1 | Blog · 2026-12-17 | [LiteRT 桌面端三大硬體加速器實測](./16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) | [原始連結](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/) |
| 17 | 第 4 輪 · M2 | YouTube · 2026-09-29 | [Google AI Studio 端到端實作（含 Firebase）](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) | [原始連結](https://www.youtube.com/watch?v=-jU3k4aqswQ) |
| 18 | 第 4 輪 · M3 | Blog · 2026-10-19 | [ADK 串流工具與非阻塞語音代理](./18_M3_2026-10-19_adk-streaming-voice-agent.md) | [原始連結](https://developers.googleblog.com/step-by-step-guide-build-a-voice-agent-that-never-goes-silent-using-adk/) |
| 19 | 第 4 輪 · M4 | YouTube · 2026-11-02 | [當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) | [原始連結](https://www.youtube.com/watch?v=9koM2YAJGIw) |
| 20 | 第 4 輪 · M5 | Blog · 2026-11-20 | [內部 Cloud Run MCP 安全連線至 Gemini Enterprise](./20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) | [原始連結](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/) |
| 21 | 第 5 輪 · M1 | YouTube · 2026-12-18 | [Gemini Computer Use on Mac 免費實測](./21_M1_2026-12-18_gemini-computer-use-mac-free.md) | [原始連結](https://www.youtube.com/watch?v=IweAbtLMtGc) |
| 22 | 第 5 輪 · M2 | Blog · 2026-11-17 | [Google AI Studio 建置全端原生 Android App](./22_M2_2026-11-17_google-ai-studio-android-fullstack.md) | [原始連結](https://developers.googleblog.com/build-full-stack-android-apps-with-gemini-in-google-ai-studio/) |
| 23 | 第 5 輪 · M3 | YouTube · 2026-06-05 | [用 Antigravity 2.0 與 Agents CLI 自動化完整 ADLC](./23_M3_2026-06-05_antigravity-2-adlc-automation.md) | [原始連結](https://www.youtube.com/watch?v=lB96_tdvdow) |
| 24 | 第 5 輪 · M4 | Blog · 2026-12-22 | [Google 資料中心供應鏈 AI 平台：ADK 與 Remote MCP](./24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) | [原始連結](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) |

## 可直接執行的範例

以下四個範例**不需要 API Key，也不會產生雲端費用**。程式碼都在各篇的「動手做」或「深入解析」中，已於 2026-12-26 實際執行：

| 範例 | 學什麼 | 測試版本 |
|:---|:---|:---|
| [#03 退款審核圖](./03_M3_2026-12-19_google-adk-2-graph-workflows.md) | 條件、並行、合流 | `google-adk` 2.17.1 |
| [#12 路由成本比較](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) | 每成功任務成本 | Python 標準函式庫 |
| [#19 零件報價 MCP 工具](./19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) | 確定性工具與測試 | `fastmcp` 4.2.11 |
| [#24 SQL 護欄](./24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) | 白名單與必要條件 | `sqlglot` 30.41.0 |

## 整合專題

**題目：做一個「專案申請審核助理」。** 員工提出申請，系統自動查歷史資料、評估風險、交給主管核准，並留下完整紀錄。

```mermaid
flowchart LR
    F["申請表<br/>#02 #17"] --> G["守門檢查<br/>#19"]
    G --> P["並行查資料<br/>#03 #09"]
    P --> S["SQL 護欄<br/>#24"]
    S --> R["程式計算風險<br/>#03"]
    R --> H{"主管核准<br/>#03"}
    H --> D["部署與權限<br/>#05 #20"]
    D --> O["評測與成本<br/>#10 #12 #23"]
```

| 里程碑 | 交付內容 | 驗收標準 |
|:---|:---|:---|
| 1. 原型 | 申請表和 10 筆假資料 | 送出後看得到正確資料 |
| 2. 流程 | ADK 圖形工作流 | 相同輸入跑 5 次，路徑和分數都相同 |
| 3. 資料 | 唯讀查詢工具和 SQL 護欄 | 未核可的資料表全部被擋下 |
| 4. 人工核准 | 高風險案件暫停等待 | 沒有核准就不能繼續 |
| 5. 評測 | 20 題情境，含惡意輸入 | 高風險案件零漏判 |
| 6. 上線 | 部署、身分、費用上限 | 未授權呼叫被拒絕，重啟後對話仍在 |

只有一天時，做到里程碑 4 就好。

## 選型對照

### 我該用哪個工具做代理

| 情況 | 選擇 | 參考 |
|:---|:---|:---:|
| 只是想把工作交出去 | Gemini 代理、Antigravity App | #01、#11 |
| 想快速做出有畫面的工具 | AI Studio | #02、#17、#22 |
| 要串很多 SaaS，又不想寫程式 | n8n | #07 |
| 流程固定，而且要可靠 | ADK Graph Workflows | #03 |
| 沒有 API，只能操作畫面 | Computer Use | #21 |
| 需要即時語音 | ADK 加 Live API | #18 |

### 我該部署到哪裡

| 需求 | 選擇 | 參考 |
|:---|:---|:---:|
| 小型 Demo | AI Studio 直接發布 | #02 |
| 想要託管會話和記憶 | Agent Runtime | #15、#23 |
| 需要自己控制容器和網路 | Cloud Run Services | #05、#20 |
| 批次，最長 7 天 | Cloud Run Jobs | #05 |
| 持續處理佇列 | Cloud Run Worker Pools | #05 |
| 離線、低延遲、資料不外傳 | LiteRT、ML Kit、MediaPipe | #06、#16 |

### A2A、MCP、ARD 怎麼分

| 標準 | 一句話 | 例子 | 參考 |
|:---|:---|:---|:---:|
| MCP | 代理怎麼**使用工具** | 查 BigQuery | #09、#19、#24 |
| A2A | 代理怎麼**委派給另一個代理** | 請稽核代理審查 | #04、#19 |
| AI Catalog、ARD | 怎麼**找到**它們 | 搜尋可寄信的能力 | #14 |

### 省錢先做哪一步

1. 把思考層級調低，確認品質仍然足夠（#12）。
2. 固定流程改用程式，不要每一步都問模型（#03）。
3. 簡單判斷交給裝置端或輕量模型（#06、#12）。
4. 設定專案上限與單次輸出上限（#01、#10）。
5. 流量變大後，再加上行為偵測（#10）。

## 2026 官方更名對照

名稱已經換過兩次，讀文件時三種都可能看到。依[官方更名頁](https://docs.cloud.google.com/gemini/platform/name-changes)整理：

| Vertex AI 時期 | Gemini Enterprise Agent Platform 時期 | Gemini platform 時期 | 備註 |
|:---|:---|:---|:---|
| Vertex AI Studio | Agent Studio | Studio | |
| Vertex AI Agent Engine | Agent Runtime | Agent runtime | API 資源仍叫 `ReasoningEngine` |
| Vertex AI Search | Agent Search | Agent search | 企業搜尋與問答 |
| Vertex AI Vector Search | Vector Search | Vector search in Gemini | 向量索引服務 |
| Vector Search 2.0 | [Agent Retrieval](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/vector-search-2/overview) | 更名頁未列出 | 和 Agent Search 是**不同產品** |
| Vertex AI Model Garden | Model Garden | Model garden | |

工具和專案的替代關係：

| 舊名稱 | 現在使用 | 要注意 |
|:---|:---|:---|
| Gemini CLI | Antigravity CLI（`agy`） | 2026-06-18 停用只影響免費、AI Pro、Ultra 個人用戶；Code Assist Standard／Enterprise 與 Google Cloud 企業用戶不受影響 |
| `google/adk-samples` | `google/adk-recipes` | 重組成 `core/`、`plugins/`、`contrib/` |
| ADK 1.x 的 Sequential／Parallel／Loop Agent | ADK 2.x `Workflow` | 官方文件仍列為預建工作流程，舊專案不必急著改 |
| ACP（IBM） | A2A | 已整併 |

## 跨篇觀察：五個趨勢

**1. 模型負責語言，程式負責流程。**
退款資格（#03）、報價（#07）、確定性 MCP（#19）和供應鏈金額（#24）都把計算與規則移出模型。代理越重要，確定性的部分反而越多。

**2. 人工核准成為標準設計。**
手機派工的 Request Review（#11）、`agy` 執行前確認（#13）、發布前停下來（#21）、採購單由人確認（#14），共同點是：代理可以準備，但不可逆的動作由人決定。

**3. 身分分成三層。**
要分清楚是哪個**代理**（#01、#15）、哪個**服務**（#20），以及哪個**使用者**（#04、#20、#24）。少一層，就會出現查不到責任或權限過大的問題。

**4. 開放標準開始分工。**
MCP 接工具、A2A 接代理、ARD 負責尋找，技能與外掛負責打包（#08、#14、#19）。教材和範例庫也開始為 AI 編程助理撰寫（#08、#23）。

**5. 成本看「完成一件事」，也看等待感受。**
路由看每成功任務成本（#12），異常偵測看行為而不是總量（#10），語音代理則讓使用者 1.2 秒內就聽到回應（#18）。部分工作乾脆留在裝置上（#06、#16）。

## 名詞速查

| 名詞 | 白話解釋 | 參考 |
|:---|:---|:---:|
| A2A | 代理互相委派工作的協定 | #04、#19 |
| ADK | Google 的代理開發套件 | #03 |
| ADLC | 代理從規劃、評測到上線的完整流程 | #23 |
| Agent Card | 代理的名片，說明能力和網址 | #04、#19 |
| Agent Gateway | 控制代理能連到哪裡的檢查點 | #15、#20 |
| Agent Runtime | Google 託管的代理執行環境 | #15、#23 |
| App Check | 確認請求來自正版 App | #22 |
| ARD | 搜尋代理、技能和工具的標準 | #14 |
| Context Caching | 重複的長內容只付較低費用 | #12 |
| Dream Mode | 代理從互動中整理記憶 | #01 |
| Fan-out／Fan-in | 同時分派，再等全部完成後合併 | #03、#09 |
| FQDN | 一個服務的完整網域名稱 | #20 |
| MCP | 代理使用工具和資料的協定 | #09、#19 |
| Memory Bank | 跨對話的長期記憶 | #15 |
| NPU | 專門執行 AI、比較省電的處理器 | #16 |
| Prefill／Decode | 讀輸入的階段／逐字輸出的階段 | #16 |
| Prompt Injection | 內容中藏有誘導代理的指令 | #21、#23 |
| PSC | 不經公開網路連到 Google 服務的方式 | #20 |
| 召回率／精確率 | 該抓的抓到多少／抓到的有多少是真的 | #10 |
| 語意合約 | 業務名詞的正式定義、資料表與必要條件 | #24 |
| Thinking level | 模型思考的深度 | #12、#17 |

## 跨模組討論題庫

適合課堂討論，也可以匯入 NotebookLM 產生雙人對談：

1. **從手機派工到企業治理**：業務主管用手機做出原型（#11），再用 AI Studio 分享給十個團隊（#02）。IT 和資安應該在哪個時間點介入？要先補 #03、#04、#15 的哪一項？
2. **省錢的三道防線**：裝置端決策（#06）、模型路由（#12）、濫用偵測（#10），哪一道最該先做？用自己的流量回答。
3. **為什麼確定性軟體工程更重要**：比較 #03、#07、#08、#19、#24，哪些部分完全不應該交給模型？
4. **開放標準解決了什麼**：沒有 ARD 與 AI Catalog（#14）時，跨公司使用 A2A 和 MCP 會多出哪些維護與資安工作？
5. **操作畫面還是呼叫 API**：什麼情況值得使用 Computer Use（#21），什麼情況應該投資做 MCP（#19）？
6. **誰擁有語意合約**：財務和採購對「已交付」定義不同時（#24），誰有權決定？怎麼讓代理知道規則改了？
7. **評測由誰出題**：同一個 AI 寫程式、出題又評分（#23），會漏掉什麼？人至少要負責哪一部分？
8. **等待的設計**：文字、語音（#18）和背景任務（#11）對等待的容忍度不同，你的產品該怎麼告知進度？

## 後續候補清單（2 筆）

目前收錄到第 5 輪 M4，**下一篇依輪替順序是第 5 輪 M5**。以下兩筆是已檢索、尚未收錄的素材：

| 建議模組 | 標題與連結 | 收錄前要確認 |
|:---|:---|:---|
| M1 | [Gemini Computer Use: Complete Tutorial for Beginners (2026)](https://www.youtube.com/watch?v=19Si-058PkQ) | 和 #21 重疊多少，是否有新的操作或風險說明 |
| M3 | [Announcing ADK for Kotlin 2.0](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/) | 是否補足 #03 沒有涵蓋的 JVM 做法 |

M5 目前沒有候補，需要另外尋找。

## 資料可信度與更正紀錄

### 這套教材的依據

- **來源原文**：官方部落格文章與影片逐字稿，連結列在每篇末尾。
- **官方文件**：用來補充或更正容易變動的內容，例如額度、逾時和名稱。
- **編者補充**：練習、排查表和檢核題由本課程整理。

### 使用前要知道的限制

- **#05 的原影片限會員觀看**，無法重看，內容以官方文件重新查證。
- 除了[四個可執行範例](#可直接執行的範例)，其他雲端部署、裝置操作和價格**沒有逐一實測**。
- 效能數字多為原廠或作者自行測試，不代表你的環境會得到相同結果。
- Preview 和 Alpha 功能隨時可能改變。

### 2026-12-26 更正

| 位置 | 原本的說法 | 更正後 |
|:---|:---|:---|
| 更名對照 | Vector Search 2.0 改名為 Agent Search／Agent Retrieval | Vertex AI Search → Agent Search；Vector Search 2.0 → Agent Retrieval |
| 更名對照 | Gemini CLI 個人免費版停用 | 補上企業用戶不受影響 |
| 候補清單 | 列出 5 筆 | 其中 3 筆已收錄為 #19、#20、#21，剩 2 筆 |
| #01 | 部署到 Firebase、手機語音操作 | 逐字稿無法支持，已移除 |
| #05 | — | 補上 Worker Pools 的 CPU 自動擴縮預覽 |
| #09 | 數秒內完成 | 影片說明約 20 秒 |
| #13 | 每日免費額度、Gemini 3 Pro | 官方目前為每週額度、Gemini Helium 與 Gemini Hydrogen |
| #16 | RTX 筆電達到 159 tokens/s | 那是 RTX 5080 桌機顯示卡；筆電測試為 72.7 tokens/s |
| #16 | 功耗降低 13.2 倍 | 正確是能耗 |

### Word 彙整檔

[Google_AI_Agent_生態系教材彙整_最新完整版.docx](./Google_AI_Agent_生態系教材彙整_最新完整版.docx) 收錄 24 篇完整內容、架構圖與本頁整理，附目錄，適合列印或離線閱讀。內容同步至 **2026-12-26**；之後若有出入，以各篇 Markdown 為準。

[⬅ 返回 Awesome AI Agent Engineering 首頁](../README.md)
