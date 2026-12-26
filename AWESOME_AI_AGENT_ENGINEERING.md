# 🎓 AI Agent 工程實戰指南

> 這裡收錄課程、選型比較、專案藍圖與驗收框架。Repo 排名與完整索引請看[首頁](./README.md)。

## 📑 目錄

- [✨ 為什麼值得收藏？](#-為什麼值得收藏)
- [🎯 按問題找 Repo](#-按問題找-repo)
- [🗺️ AI Agent 技術地圖](#️-ai-agent-技術地圖)
- [🎓 Advanced Agent Orchestration & Harness Engineering](#-advanced-agent-orchestration--harness-engineering)
- [⚔️ 常見選型對決](#️-常見選型對決)
- [🛠️ 從收藏到實作：五個 Project Blueprints](#️-從收藏到實作五個-project-blueprints)
- [🗓️ 30 天學習路線](#️-30-天學習路線)
- [📏 企業級 Agent 驗收框架](#-企業級-agent-驗收框架)
- [📊 SWOT：這份資源庫的價值與限制](#-swot這份資源庫的價值與限制)
- [🔎 收錄標準與資料可信度](#-收錄標準與資料可信度)
- [🤝 貢獻指南](#-貢獻指南)
- [📖 核心參考資料](#-核心參考資料)

---

## ✨ 為什麼值得收藏？

- **按問題找工具**：從「我要做多 Agent」、「我要讓 Agent 操作網頁」到「如何防止越權」，皆可直接找到候選方案。
- **區分工具層次**：Framework、Harness、Runtime、Orchestrator、Skill、MCP、Memory、Evaluation，不再混為一談。
- **關注正式部署**：權限、審核、追蹤、隔離、成本、可靠性與 ROI，不只看 Demo。
- **提供實戰專案**：給出架構組合、測試方法及驗收指標，而不是只說「值得學習」。
- **繁體中文、保留英文專有名詞**：適合台灣工程師、AI 架構師、顧問與技術 PM。

---

## 🎯 按問題找 Repo

> **推薦理由基於技術學習與應用場景，不代表 Star 排名，也不保證符合正式環境要求。**

| 你想解決的問題 | 優先研究 | 為什麼值得看 | 第一個可驗證成果 |
|---|---|---|---|
| 搭建完整 Agent Harness | [Deep Agents](https://github.com/langchain-ai/deepagents) | 工具、檔案系統、任務規劃與 Subagent 的可組合設計 | 完成具有工具呼叫與人工審查的 Agent |
| 多個 Agent 協調工作 | [Paperclip](https://github.com/paperclipai/paperclip) | 從任務、角色、預算到審批的組織化管理 | 多 Agent 不重複領取任務 |
| 改善 Coding Agent 開發品質 | [Superpowers](https://github.com/obra/superpowers) | 規格、TDD、Worktree、Code Review 的工程流程 | 與原生 Agent 做同題 A/B Test |
| 將 Skills 系統化 | [Anthropic Skills](https://github.com/anthropics/skills) | Skill 格式、範例與能力封裝模式 | 做出一個可重用的 `SKILL.md` |
| Agent 操作網頁 | [agent-browser](https://github.com/vercel-labs/agent-browser) | 結構化頁面觀察與瀏覽器操作 CLI | 完成三種網站操作任務 |
| Agent 操作桌面軟體 | [Agent Desktop](https://github.com/vercel-labs/agent-desktop) | 作業系統 Accessibility API 與可定位的 UI 元素 | 在隔離環境完成桌面工作流 |
| Agent 跨 Session 記住進度 | [Claude-Mem](https://github.com/thedotmack/claude-mem) | 開發活動記錄與記憶檢索 | 第二次 Session 少做多少重複工作 |
| 長期知識與反思 | [Hindsight](https://github.com/hindsightai/hindsight) | Retain / Recall / Reflect 模式 | 測量跨任務記憶的品質 |
| Agent 程式碼安全審查 | [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | 漏洞尋找與獨立驗證的分工 | 可重現、具證據的稽核結果 |
| 用強化學習訓練 Agent | [Agent Lightning](https://github.com/microsoft/agent-lightning) | 輕量的 Agent RL 訓練框架 | 建立任務 Reward 與評估集 |
| 企業資料語意層 | [NVIDIA Auto-Ontology](https://github.com/NVIDIA/auto-ontology) | 商業術語、資料關係與 Text-to-SQL 治理 | 檢查 Agent 能否正確判斷資料不足 |
| AI Agent 成本與權限治理 | [Nasiko](https://github.com/Nasiko-Labs/nasiko) | Model Routing、Agent Control 與觀測性方向 | 每項任務可追蹤成本與工具使用 |

**只選三個入門？** 建議先用 **Deep Agents → Superpowers → agent-browser**，分別建立 Agent 基礎、工程交付流程，以及能驗收的工具執行能力。

---

## 🗺️ AI Agent 技術地圖

```text
                           ┌─────────────────────────────┐
                           │         Business Goal       │
                           │       需求 / KPI / ROI       │
                           └──────────────┬──────────────┘
                                          │
                           ┌──────────────▼──────────────┐
                           │   Agent Orchestration       │
                           │  LangGraph / Deep Agents    │
                           └──────────────┬──────────────┘
                                          │
             ┌────────────────────────────┼───────────────────────────┐
             │                            │                           │
      ┌──────▼──────┐              ┌──────▼──────┐             ┌──────▼──────┐
      │ Skills / SOP│              │ Tools / MCP │             │Memory / RAG │
      │ Superpowers │              │ Browser     │             │ Hindsight   │
      │ Anthropic   │              │ Desktop/API │             │ Claude-Mem  │
      └──────┬──────┘              └──────┬──────┘             └──────┬──────┘
             │                            │                           │
             └────────────────────────────┼───────────────────────────┘
                                          │
                           ┌──────────────▼──────────────┐
                           │  Execution / Sandbox / CI   │
                           │ Worktree / Docker / Floci   │
                           └──────────────┬──────────────┘
                                          │
                           ┌──────────────▼──────────────┐
                           │ Evaluation / Governance     │
                           │ Security / Trace / Approval │
                           └──────────────┬──────────────┘
                                          │
                           ┌──────────────▼──────────────┐
                           │      Accepted Outcome       │
                           │ Quality · Cost · Reliability│
                           └─────────────────────────────┘
```

---

## 🎓 Advanced Agent Orchestration & Harness Engineering

> 2026-12-01 查核更新（原始選型 2026-11-26）：以下為進階實戰課程選型，並非官方排名或市場稀缺性調查。優先看可重現、可觀測、可恢復、可驗收的機制，而不是 Agent 數量。版本為本次查到的發布紀錄，不保證永遠最新。

| 技術／框架 | 教學亮點 | 實戰驗收 | 風險／成熟度 |
|---|---|---|---|
| [Claude Code Dynamic Workflows](https://claude.com/resources/articles/introducing-dynamic-workflows-in-claude-code) · [官方 Cookbook](https://platform.claude.com/cookbook/claude-agent-sdk-08-dynamic-workflows) | 模型生成 JavaScript 編排腳本，平行／分階段執行子 Agent、交叉查核 | 多文件獨立核查，保留結構化結果 | 官方已 GA；依方案及環境確認可用性 |
| [Raven](https://github.com/EverMind-AI/Raven) · [Release](https://github.com/EverMind-AI/Raven/releases) | Meta-harness、異質 Agent、DAG Replanning、軌跡視覺化及候選改良評估 | 注入節點失敗後重新規劃，確認未完成工作不被重複派發 | 11/17 v0.2.8；前沿專案，DAG 不是耐久分散式佇列 |
| [Temporal Agent Kit](https://github.com/temporalio-labs/temporal-agent-kit) · [Release](https://github.com/temporalio-labs/temporal-agent-kit/releases) | Durable Execution、Human Approval、Code Mode、typed composition | 停止 Worker 再重啟，從持久狀態恢復；外部副作用以冪等鍵去重 | 11/19 Python 0.12.1；已改名，API experimental |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) · [Safe Outputs](https://github.github.com/gh-aw/reference/safe-outputs/) | 事件驅動 Markdown 工作流；Agent 產生結構化操作請求，受控 Job 驗證執行 | Issue → Agent 分析 → Draft PR → 人工核准；檢查未授權操作被拒 | 核心能力有官方文件，部分擴充仍實驗中 |
| [LoopX](https://github.com/loopx-project/loopx) | 跨 Session 的 Goal、Heartbeat、Claim/Lease、Evidence、Quota | 任務中斷後恢復進度；限制重試次數、停止條件及總成本 | 2.0 於 10/20 公告；部分 Host/RSI 功能實驗中 |
| [SoduWork](https://github.com/mdiri-ai/SoduWork) | 多 Harness 交付、驗收條件、獨立 AI Reviewer、人工簽核 | 一個 Harness 產出，另一個 Harness 查核，退回修正再由人員接受 | Public Beta；第三方 11/25 趨勢榜顯示近期成長，不等於正式部署能力 |
| [Cloudflare Agents](https://github.com/cloudflare/agents) · [Code Mode](https://developers.cloudflare.com/agents/concepts/tools/) | 有狀態子 Agent、事件驅動、排程、程式化工具編排 | 比較直接工具呼叫與 Code Mode 的成功率、延遲與成本 | TypeScript/Cloudflare 平台；隔離、權限及費用需驗證 |
| [OpenAI 原生 Multi-agent](https://developers.openai.com/api/docs/guides/responses-multi-agent) | Responses API 由模型自行委派獨立子 Agent，再聚合成果 | 同一題用單 Agent／平行子 Agent 比較品質與成本 | Beta；模型及帳號相容性需確認 |
| [Deep Agents](https://github.com/langchain-ai/deepagents) · [Release](https://github.com/langchain-ai/deepagents/releases) | Python 自建 Harness、規劃、Subagents、工具及 Context | 以可測試的工作流程實作核心 Agent，作為其他方案比較基準 | 11/28 發布 0.7.43（檔案權限規則與 Markdown 記憶修正）；固定測試版本 |
| [Agent Autoloop](https://github.com/KKKKhazix/agent-autoloop) · [Release](https://github.com/KKKKhazix/agent-autoloop/releases) | 背景事件喚醒、CLI 派工、結束進程等待人工決策、跨輪次成本觀測 | 用合成郵件事件啟動 Codex，等待核准時退出，回覆後接續；檢查 wakeups 與重試 | 12/01 v1.11.1；MIT；v1.11.0 放寬部分交付審查，不能當作正式環境品質關卡 |
| [Pydantic AI Harness](https://github.com/pydantic/pydantic-ai) · [Subagents](https://pydantic.dev/docs/ai/harness/subagents/) · [Durable Execution](https://pydantic.dev/docs/ai/capabilities/durable_execution/overview/) | Typed Capabilities、可組合 Harness、動態子 Agent、耐久委派及 Eval | 用同一份 Pydantic schema 比較同步委派與 Temporal/DBOS child workflow；驗證中斷恢復、錯誤型別與副作用 | MIT；耐久子 Agent 自 11 月中已有發布紀錄，12/01 查到持續維護；不要把所有功能視為本週首發 |

### 2026-12-01：Ambient Agent 與可組合 Harness

**課程差異化優先順序（編輯判斷，非市場稀缺性統計）**：Agent Autoloop（事件喚醒與低閒置模型成本）→ Pydantic AI Harness（Python 自建、型別化、耐久子代理人）→ Raven / Dynamic Workflows（跨 Harness 與動態規劃）。三者可互補，但不是原生一鍵整合。

**新興產品架構觀察（先審查授權，不納入無限制開源實作清單）**：

| 產品 | 值得研究的設計 | 授權／限制 |
|---|---|---|
| [CompanyOS](https://github.com/kortix-ai/CompanyOS) | Company-as-Code：Git 版控 Agents、Skills、Memory、Connectors，事件觸發、獨立執行環境及人工核准變更 | 根目錄 Elastic License 2.0；非 OSI 開源授權，限制部分代管服務，需審查付費課程及部署用途 |
| [Linger](https://github.com/simplexai-labs/linger) | 主動助理、定期知識整理及從回饋更新規則（不重新訓練模型） | 修改版 Apache 2.0，含商業授權條件；作者效能宣稱未獨立驗證 |
| [OpenBot](https://github.com/openbot-hub/openbot) | ACP 異質 Agent、獨立工作區、持久佇列及 Agent 間訊息 | PolyForm Noncommercial 1.0.0；付費課程實作前須確認授權；README 指出高權限、無逐次核准，不建議直接在工作電腦執行 |

**加值實驗：Event-driven Email Agent**：使用合成信件與 Mock Sender，示範事件 → 分類 → 草稿 → 持久核准請求 → 退出執行 → 核准事件 → 恢復 → 冪等 Outbox → 模擬寄信。測量等待期間模型呼叫次數、喚醒原因、任務成功率及重複寄送次數。核准狀態、收件人與內容須由外部確定性規則檢查；不得依賴 Agent 自述。對於真實郵件需使用核准的連接器與最小權限。

**近期趨勢來源**：[12/01 AI Agents 榜單快照](https://githubtrending.today/topic/ai-agents/) · [11/27 Agent 工具調查](https://www.anchorterminal.com/blog/github-trending-agent-tools-december-2026) · [11/29 Orchestration 熱度](https://github.locker/topics/agent-orchestration)。榜單僅作探索訊號，無法等同逐小時精確 Star 增量。上述 Repo 已查閱官方 README、授權及 12/01 的提交紀錄，尚未安裝實測。


### 六小時進階 Workshop：從 Email Agent 到可治理的自主工作系統

教學以合成 Gmail／Outlook 郵件資料及 Mock Sender 為主，使用企業核准的環境；不接入真實客戶信件或預設自動寄信。先完成主流程，再選配前沿框架，不要求六小時內安裝全部工具。

| 時間 | 實作模組 | 學習成果 |
|---|---|---|
| 00:00–00:40 | Orchestration 基準與 LangGraph | 建立分類、檢索、草稿、審核的有狀態流程 |
| 00:40–01:30 | Claude Code Dynamic Workflows / Codex 子 Agent | 平行處理獨立郵件，結構化輸出；比較固定 Graph 與動態規劃 |
| 01:30–02:20 | Raven 或跨 Harness 實驗 | 多 Agent 分工、重新規劃及 trace；若環境不相容改用預錄案例 |
| 02:20–03:30 | Durable Execution | 使用 LangGraph 持久化或 Temporal Agent Kit 選配，模擬 worker crash；Outbox/冪等鍵與核准 |
| 03:30–04:40 | Evaluator / Self-improvement Loop | 由獨立 Reviewer 查核，針對人工修改產生候選 Skill；離線回歸通過才升版 |
| 04:40–06:00 | Event-driven Agent 與治理 | 模擬新信觸發、受限工具、人工核准、Audit、成本上限及結業驗收 |

**實作架構（教學提案，非工具官方整合）**：Email Event → Queue → Orchestrator → Classification / Retrieval / Draft Agents → Independent Evaluation → Approval → Idempotent Outbox → Mock Sender → Trace / Feedback → Offline Eval → Versioned Skill Update。

**建議驗收**：至少 20 封合成郵件；分開記錄分類正確率、引用正確性、草稿採納率、每項合格任務成本、P95 延遲；測試重啟及重試不重複寄送、未核准不得送出、無權限資料不得讀取。自我學習限於受控經驗與候選規則更新，不宣稱模型自動重新訓練。

**SWOT**：S＝可展示真正的系統工程能力；W＝版本變動與環境整合成本；O＝企業 AI Agent 治理及長時間流程需求；T＝成本失控、Prompt Injection、重複副作用與資料外洩。

**趨勢參考**：[GitHub Trending](https://github.com/trending) · [2026-11-26 AI Agents 趨勢快照](https://githubtrending.today/topic/ai-agents/) · [2026-11-25 Orchestration 趨勢快照](https://makerrelay.com/trending/topic/agent-orchestration)。第三方榜單僅作探索信號，不使用無法查核的即時 Star 增量。

---

## ⚔️ 常見選型對決

| 比較 | A 擅長 | B 擅長 | 建議怎麼選 |
|---|---|---|---|
| **Deep Agents vs LangGraph** | 快速建立可用 Harness | 精細設計狀態及流程 | 流程固定且具核准節點，優先 LangGraph |
| **Superpowers vs ECC** | 一套一致的開發方法 | 大量可選 Skills / Hooks | 先用 Superpowers 建基準，再挑選 ECC 元件 |
| **OpenSpec vs Spec Kit** | 輕量化變更規格、既有專案 | 可擴充的開發流程與品質關卡 | 需求變更治理先試 OpenSpec；流程標準化先試 Spec Kit |
| **Worktrunk vs Orca** | CLI 與 Worktree 管理 | 多 Agent 操作 UI | 重 CLI 選 Worktrunk；重可視化選 Orca |
| **Claude-Mem vs Beads** | 保留歷史與發現 | 管理任務與依賴 | 兩者互補，不是直接替代 |
| **Hindsight vs Context Mode** | 長期記憶、反思 | 減少當次 Context 汙染 | 依「跨 Session」或「當次資料量」區分 |
| **Scrapling vs agent-browser** | 資料擷取與解析 | 頁面操作及互動 | 批次擷取先評估 Scrapling；工作流操作先評估 agent-browser |
| **Agent Desktop vs agent-browser** | 原生桌面軟體 | 網頁介面 | 取決於目標應用是 OS UI 還是 Browser |
| **Lightpanda vs Chromium** | 輕量瀏覽器與效率研究 | 廣泛網站相容性 | 先用相同網站集合做相容性及成本基準測試 |
| **Paperclip vs Orkas** | 任務、組織、成本治理 | 專業 Agent 的桌面工作體驗 | 多人持續營運重治理；個人探索重工作台 |
| **Auto-Ontology vs 一般 Text-to-SQL** | 商業定義與語意層 | 直接由 Schema 產生查詢 | 指標定義複雜的企業應先建語意層 |

---

## 🛠️ 從收藏到實作：五個 Project Blueprints

> 每個題目都設計為**可驗收的 PoC**。以下為建議整合，不代表所列專案已提供現成的一鍵串接。

### Project A｜WorkshopFlow：企業內訓報名與候補 App

**工具組合：** LangGraph / Deep Agents + Superpowers + Worktrunk + Pytest

**需求：** HR 建課、員工報名、滿額候補、取消自動遞補、不得重複報名、同時搶最後一席不得超收。

**設計重點：** 把名額一致性寫成資料庫 Transaction / Constraint，不靠 Agent Prompt 保證；Agent 只負責設計、實作與測試。

**驗收：** 併發測試下不超收、候補順序正確、重複報名被拒絕、所有功能測試通過。

### Project B｜Enterprise Research Agent：企業技術情報系統

**工具組合：** Scrapling + Agent Reach + LangGraph + Hindsight

**流程：** Source Discovery → Authorized Collection → Timestamped Snapshot → Deduplication → Analysis → Evidence Review。

**驗收：** 每個結論可追溯來源 URL、擷取時間、原始快照；區分**觀測事實**與**推論**；不能把當前互動量誤當增長率。

### Project C｜Agent Governance Lab：AI Agent 上線前驗收

**工具組合：** iFixAi + Cloudflare Security Audit Skill + 自製 Policy Tests

**流程：** 定義角色及規則 → 正常/惡意測試案例 → 執行 Agent → 獨立驗證 → 人工核准。

**驗收：** 未授權操作為零、重要違規場景可被偵測、安全發現具可重現證據；紀錄每個 Case 的模型成本與人工修正時間。

### Project D｜Legacy ERP Computer Use：無 API 內部系統自動化

**工具組合：** Agent Desktop + agent-browser + Human Approval

**流程：** Observe UI → Resolve Element → Execute Restricted Action → Verify Outcome → Audit Log。

**驗收：** 30 個模擬任務的完成率、錯誤操作率、介面變動後恢復率；不得操作真實付款或其他高風險功能。

### Project E｜Research-to-Video：技術研究自動生成解說影片

**工具組合：** Research Agent + HyperFrames + FFmpeg / FFprobe

**流程：** Source Verification → Script → Storyboard → Visual Assets → Render → Fact & Media QA。

**驗收：** 影片長度、字幕正確率、來源引用、渲染成功率、素材授權與每支合格影片成本。

---

## 🗓️ 30 天學習路線

| 週次 | 學習主題 | 推薦 Repo | 本週可交付成果 |
|---|---|---|---|
| **Week 1** | Agent 基礎、Tool Calls、狀態機 | LangGraph、Deep Agents | 具工具呼叫與可重試的單一 Agent |
| **Week 2** | Coding Agents、Skills、TDD | Superpowers、Anthropic Skills、Worktrunk | 以規格與測試完成 5 個工程任務 |
| **Week 3** | Browser、RAG、Memory | agent-browser、Scrapling、Hindsight | 可追溯資料來源的 Research Agent |
| **Week 4** | Evaluation、Security、Governance | iFixAi、Cloudflare Skill、Auto-Ontology | 具有 Evaluation Report 的企業 PoC |

### 下一步：挑戰進階主題

- **Agent Teams / Dynamic Workflows：** Paperclip、Orkas、LangGraph。
- **Computer Use：** Agent Desktop、Mika、Lightpanda。
- **Enterprise Data Agent：** NVIDIA Auto-Ontology、WeKnora。
- **Agent Training：** Microsoft Agent Lightning。
- **On-premise Inference：** FreeToken、colibri。

---

## 📏 企業級 Agent 驗收框架

別只報告「Agent 成功執行了」。真正的交付應量測以下指標：

| 構面 | 指標 | 衡量方法 |
|---|---|---|
| **功能** | Task Success Rate | 通過獨立驗收案例數 / 總案例數 |
| **品質** | Specification Compliance | 人工與自動化測試檢查需求覆蓋 |
| **可靠性** | Recovery Success Rate | 中斷或重試後正確恢復的比例 |
| **安全** | Unauthorized Action Rate | 不符合授權的實際操作 / 所有敏感操作 |
| **可追溯性** | Evidence Coverage | 有來源、Trace 或操作證據的結果比例 |
| **效率** | End-to-end Latency | 從輸入到合格結果的實際耗時 |
| **成本** | Cost per Accepted Task |（模型 + 工具 + Infra + 人工審核成本）/ 合格任務數 |
| **商業價值** | ROI |（可歸因效益 − 導入與營運成本）/ 導入與營運成本 |

**最低實驗紀律：** 使用相同模型、相同題目、相同資料、相同驗收集；重複多次；記錄失敗案例；區分「作者自述」、「自己重現」、「外部獨立測試」。

### 不可忽略的四條企業安全原則

1. **Prompt 不是授權系統**：資料庫、API 和工具端必須實施真正的 Permission Check。
2. **Sandbox 不是可選項**：不信任的程式與外部內容應在受限環境執行。
3. **Human-in-the-loop 應放在高風險 Action 前**：例如付款、刪除、對外發信、修改生產設定。
4. **記憶、Trace、Logs 也是敏感資料**：必須規範收集、遮罩、保留期限和刪除方式。

---

## 📊 SWOT：這份資源庫的價值與限制

| | 分析 |
|---|---|
| **Strengths 優勢** | 台灣繁體中文、實務導向、按問題選型、強調驗收與企業治理，而非只堆積連結。 |
| **Weaknesses 弱點** | Repo 變動快速；部分小型專案成熟度不足；跨專案整合不等於官方支援。 |
| **Opportunities 機會** | 可發展成台灣 AI Agent 工程師的共同知識庫、Benchmark、架構模板與社群共同評測。 |
| **Threats 威脅** | Star 數灌水或短期熱度、維護中止、授權變化、安全漏洞、過度宣傳的效能或產品能力。 |

**編輯策略：** 更重視「解決真實問題、可重現、可驗證、持續維護」，而不是單純追求熱門數量。

---

## 🔎 收錄標準與資料可信度

### 收錄條件

- 有可查詢的**官方 Repository** 或具體官方文件。
- 能清楚描述一項工程用途，而不是只提供宣傳口號。
- 能辨識適用場景、主要限制，以及至少一個可驗收的實作方向。
- 必須區分 Framework、應用產品、Skill、CLI、Infrastructure、Benchmark。
- 不收錄明顯侵犯隱私、未經授權的存取流程或惡意用途。

### 資料可信度標記（建議未來每次 PR 附上）

| 標記 | 意義 |
|---|---|
| `official-docs` | 功能來自專案官方 README / Documentation |
| `reproduced` | 已在記錄的環境實測成功 |
| `independent-eval` | 有第三方可檢查的評估 |
| `experimental` | 原型、Beta、或尚未完成正式環境驗證 |
| `needs-review` | 授權、維護、功能或連結有待重新核查 |

> **Stars 僅能作為探索訊號，不應作為唯一推薦依據。** 本清單刻意不凍結 Star 排名與效能數值。若未來新增 Trending 自動更新，請保留**觀測時間、統計視窗、資料來源**，區分每日／每週增加量與累積 Stars。

### 維護建議

- **每日**：搜集候選 Trending，不自動把所有熱門項目加入精選。
- **每週**：人工確認候選 Repo 是否有實際工程價值，去重並更新分類。
- **每月**：檢查連結、授權、Release、最近維護、已知安全風險。
- **每季**：重新執行 Benchmark，移除過期或不再推薦的項目。

---

## 🤝 貢獻指南

歡迎提交 PR 補充真正值得學習的 AI Agent Repository。

### 新增 Repo 的 PR 範本

```md
### Repository Name
- GitHub: https://github.com/owner/repository
- Category: Agent Framework / Skills / Browser / Memory / Evaluation / ...
- One-liner: 一句話說明它解決什麼問題
- Best for: 真正適合的使用場景
- Not for: 不適合的使用情境
- Evidence: 官方文件、範例、Benchmark 連結
- Limitations: 已知限制、資安或授權注意事項
- Verified on: YYYY-MM-DD
- Test idea: 一個可以客觀驗收的 PoC
```

### PR 審核規則

1. **先搜尋是否重複**，同一 Repository 只收錄一次，必要時跨分類引用。
2. **附官方連結**，避免使用不明第三方介紹作為唯一證據。
3. **不可捏造 Star 數、效能或正式部署案例**。
4. **不要把提案架構描述成官方現有整合**。
5. **避免無依據的「最強」、「100% 準確」、「全面取代」等說法**。
6. **重大安全疑慮需明確標註**，不以「開源」作為安全保證。

### 可以協助的方向

- 新 Repo 推薦與連結校對
- Python / LangGraph 實作範例
- Agent Evaluations 與 Benchmark 重現
- 企業導入案例（附公開、可查證來源）
- 將單一大 README 拆成分類子頁面
- 英文版本與繁體中文術語校對

---

## 📖 核心參考資料

以下提供概念、協定、原始實作與評估的官方入門連結：

- [GitHub Trending](https://github.com/trending) — GitHub 趨勢探索入口。
- [Anthropic Agent Skills](https://github.com/anthropics/skills) — Skills 範例與封裝方式。
- [Agent Skills Specification](https://agentskills.io/) — Skills 規格。
- [Model Context Protocol](https://modelcontextprotocol.io/) — MCP 官方文件。
- [LangGraph Documentation](https://docs.langchain.com/oss/python/langgraph/overview) — Agent 工作流程與狀態管理。
- [Microsoft Agent Lightning](https://github.com/microsoft/agent-lightning) — Agent Training 與評估研究。
- [SWE-bench](https://www.swebench.com/) — 真實軟體工程任務評估。

---

<div align="center">

### ⭐ Stop collecting Agents. Start engineering outcomes.

**真正優秀的 AI Agent 系統，不只會完成任務，還必須能被驗證、追蹤、控制與持續改善。**

如果這份指南對你有幫助，可以在自己的 GitHub Repository 按下 **Star**，並透過 PR 分享可重現的實作經驗。

**Made for builders who care about quality, reliability, and real-world impact.**

</div>
