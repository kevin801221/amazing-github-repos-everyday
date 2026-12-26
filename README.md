<div align="center">

# 🚀 Awesome AI Agent Engineering

### 從「收藏熱門 Repo」到「打造能正式交付的 AI Agent 系統」

**A curated, ranked, Traditional Chinese guide to the AI Agent repos most worth learning from.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Language](https://img.shields.io/badge/Language-繁體中文-0f766e)](#)
[![Focus](https://img.shields.io/badge/Focus-Engineering%20%26%20Production-2563eb)](#)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-f59e0b)](./AWESOME_AI_AGENT_ENGINEERING.md#-貢獻指南)

[🏆 Top 20 排名](#-最值得學習的-top-20) · [🧭 選型指南](#-30-秒選型指南) · [📚 Repo 全索引](#-repo-全索引) · [🎓 實戰指南](./AWESOME_AI_AGENT_ENGINEERING.md) · [📘 Google AI Agent 課程](#-google-ai-agent-生態系課程教材庫24-篇) · [🆕 2026-12 精選特輯](./ai-repos-2026-12-25.md) · [📜 歷史索引](./README_ARCHIVE_2026-07-26.md)

</div>

> [!IMPORTANT]
> **資料整理日：2026-12-25。** 排名是編輯判斷，不是 GitHub 官方排行，也不是 Star 排名。前 20 名都瀏覽過 README 與原始碼目錄，但**尚未逐一安裝實測**。開源專案變動很快，採用前請再確認官方文件、授權與安全公告。

---

## 🏆 最值得學習的 Top 20

從本站歷次收錄的 158 個 repo 中選出。**「值得學」和「好用」是兩回事**，這裡依序看三件事：

1. **觀念帶得走**：換了模型或框架，學到的東西還用得上。
2. **讀得懂**：有清楚的原始碼入口或文件，不必讀完整個專案。
3. **驗得出來**：能用一個小實驗證明自己真的學會了。

### 第一梯隊：先學這 6 個

| 名次 | Repo | 學到什麼 | 從哪裡開始讀 | 學會的證明 |
|:---:|---|---|---|---|
| **1** | [LangGraph](https://github.com/langchain-ai/langgraph) | 把 Agent 當成有狀態的系統：存檔點、中斷恢復、人工核准 | [官方 Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart) → `libs/checkpoint` → `libs/langgraph/langgraph/pregel/_loop.py` | 執行到一半強制關閉，重啟後從中斷點接續 |
| **2** | [Superpowers](https://github.com/obra/superpowers) | 把「問清楚 → 規格 → 計畫 → TDD → 審查」變成 Agent 會遵守的流程 | `skills/brainstorming` → `skills/test-driven-development` → `skills/writing-skills` | 同一題開啟與關閉各做一次，比較返工次數 |
| **3** | [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) | 先手刻小版本再用框架，出錯時才知道要看哪裡 | `phases/14-agent-engineering/01-the-agent-loop` → `phases/13-tools-and-protocols` | 不用框架寫出會呼叫工具的 Agent loop |
| **4** | [Awesome Agent Evals](https://github.com/benchflow-ai/awesome-evals) | 怎麼證明 Agent 有變好；多數人跳過，卻最能拉開差距 | `PATTERNS.md`（附可執行範例）→ README 的必讀清單 | 為自己的 Agent 建 20 題評估集，重複執行並統計穩定度 |
| **5** | [Pydantic AI](https://github.com/pydantic/pydantic-ai) | 型別化的 Agent 程式寫法；Agent loop、Graph、Evals 放在同一個 repo | `pydantic_ai_slim/pydantic_ai/_agent_graph.py` → `pydantic_evals/` → `THREAT_MODEL.md` | 工具回傳格式錯誤時，能攔下並讓模型重試 |
| **6** | [Anthropic Skills](https://github.com/anthropics/skills) | 把專業流程封裝成 `SKILL.md`，需要時才載入 | [規格](https://agentskills.io/specification) → `skills/skill-creator` → `skills/mcp-builder` | 把一項重複工作寫成 Skill，換個專案也能用 |

### 第二梯隊：補齊工程能力

| 名次 | Repo | 學到什麼 | 從哪裡開始讀 | 學會的證明 |
|:---:|---|---|---|---|
| **7** | [Deep Agents](https://github.com/langchain-ai/deepagents) | 完整 Harness 怎麼拆：子代理、檔案系統、上下文壓縮、權限 | `libs/ARCHITECTURE.md` → `libs/deepagents/deepagents/middleware/` | 自己寫一個 middleware 並接上去 |
| **8** | [FastMCP](https://github.com/PrefectHQ/fastmcp) | 把函式變成 Agent 能用的工具，並且測得到 | `examples/echo.py` → `examples/testing_demo` → `examples/auth` | 做出一個有測試、有權限控管的 MCP Server |
| **9** | [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) | 找問題與驗證問題分開做，降低 AI 誤報 | `skills/security-audit/` 內的 `SKILL.md` → `HUNTING.md` → `VALIDATION-AND-REPORTING.md` | 稽核自己的 repo，並人工確認每項發現的真假 |
| **10** | [agent-browser](https://github.com/vercel-labs/agent-browser) | 用無障礙樹取代截圖，讓網頁操作更穩、更省 Token | README 的 Quick start 與 How it works → `cli/src/` | 完成三個網站任務，並記錄失敗原因 |
| **11** | [OpenCode](https://github.com/anomalyco/opencode) | 一個完整的 Coding Agent 產品如何拆分核心、伺服器與介面 | `packages/core/src` → `packages/server` → `packages/tui` | 畫出一次工具呼叫從輸入到寫檔的路徑 |
| **12** | [GitHub Agentic Workflows](https://github.com/github/gh-aw) | Agent 只能讀，寫入交給另一個受限的 Job 檢查後執行 | `docs/src/content/docs/reference/safe-outputs.md` | 讓 Agent 自動分類 Issue，並確認越權操作會被擋下 |
| **13** | [Matt Pocock Skills](https://github.com/mattpocock/skills) | 小而可組合的 Skill 寫法；和 Superpowers 的整套流程正好對照 | `skills/engineering/` 的 `grill-with-docs`、`tdd`、`diagnosing-bugs` | 改寫其中一個，變成符合自己團隊習慣的版本 |

### 第三梯隊：依需求深入

| 名次 | Repo | 學到什麼 | 從哪裡開始讀 | 適合誰 |
|:---:|---|---|---|---|
| **14** | [Hindsight](https://github.com/hindsightai/hindsight) | 長期記憶的存入、回想與反思，以及它和 RAG 的差別 | `hindsight-docs/docs/developer/` 的 `rag-vs-hindsight.md`、`retain.md` | 要讓 Agent 跨任務累積經驗 |
| **15** | [Agent Lightning](https://github.com/microsoft/agent-lightning) | 用強化學習訓練 Agent；1.0 版重寫後約 3,500 行，適合通讀 | `docs/01-quick-start.md` → `examples/gsm8k` → `agentlightning/` | 有 GPU，想從「用模型」走到「訓練模型」 |
| **16** | [OpenSpec](https://github.com/Fission-AI/OpenSpec) | 在既有專案管理需求變更；它自己就用 OpenSpec 開發 | `docs/concepts.md` → `openspec/specs/` 與 `openspec/changes/` | 維護舊系統、需求常變的團隊 |
| **17** | [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | 把程式碼變成可查詢的知識圖譜 | `docs/EVALUATION_PLAN.md` → `src/pipeline` → `src/mcp` | 大型 codebase、想懂程式碼檢索 |
| **18** | [SkillSpector](https://github.com/NVIDIA/SkillSpector) | Skill 與 MCP 的供應鏈風險，以及如何掃描 | `docs/B.3.2-mcp-tool-poisoning.md` → `docs/DEVELOPMENT.md` | 會安裝第三方 Skill 的人 |
| **19** | [Beads](https://github.com/gastownhall/beads) | 用相依圖管理 Agent 任務，取代散落的 Markdown 計畫 | `docs/core-concepts/` → `docs/multi-agent/coordination.md` | 任務跨多個 Session 或多個 Agent |
| **20** | [Temporal Agent Kit](https://github.com/temporalio-labs/temporal-agent-kit) 🧪 | 耐久執行：程序當掉後恢復、等待人工核准 | `docs/guides/approvals.md` → `python/examples/react_agent` | 長時間任務；API 仍在實驗，請固定版本 |

### 只有一個週末？照這個順序

1. **手刻**：跟著第 3 名寫出一個最小的 Agent loop。
2. **改寫**：用第 1 名重做一次，加上中斷恢復與人工核准。
3. **驗證**：用第 4 名的方法建 20 題評估集，比較兩個版本。

### 很紅，但沒有排進前 20

沒排進來不代表不好，多半是「拿來用」比「拿來學」划算。

| Repo | 原因 |
|---|---|
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) | Plugin 架構值得關注，但仍是開發者預覽版，官方預告會有不相容變更，等穩定再深讀 |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 這個 repo 現在的重心是管理多種 Agent 的控制台，適合架來用 |
| [Dify](https://github.com/langgenius/dify)、[n8n](https://github.com/n8n-io/n8n)、[Firecrawl](https://github.com/firecrawl/firecrawl) | 成熟的大型產品，直接使用的收穫大於讀原始碼 |
| [T3 Code](https://github.com/pingdotgg/t3code)、[Orca](https://github.com/stablyai/orca)、[Worktrunk](https://github.com/max-sixty/worktrunk) | 日常開發的好工具，裝起來用就好 |
| [ECC](https://github.com/affaan-m/ECC)、[claude-skills](https://github.com/alirezarezvani/claude-skills) | 內容量很大，先學會自己寫一個 Skill，再回來挑 |

---

## 🧭 30 秒選型指南

| 你的真實需求 | 第一個要查的專案 | 也值得比較 | 避免的誤區 |
|---|---|---|---|
| 用 Python 建立可以呼叫工具的 Agent | [Deep Agents](https://github.com/langchain-ai/deepagents) | [LangGraph](https://github.com/langchain-ai/langgraph) | 不要把所有流程都包成自由循環的 Agent |
| 任務流程有固定分支、人工核准與狀態恢復 | [LangGraph](https://github.com/langchain-ai/langgraph) | [Deep Agents](https://github.com/langchain-ai/deepagents) | 不要只靠 Prompt 保證狀態一致 |
| 多個 Coding Agents 平行開發 | [Worktrunk](https://github.com/max-sixty/worktrunk) | [Orca](https://github.com/stablyai/orca) | Worktree 不會隔離資料庫、Port 與外部服務 |
| 跨多個 Session 持續開發 | [Beads](https://github.com/gastownhall/beads) | [Claude-Mem](https://github.com/thedotmack/claude-mem) | Memory ≠ Task Tracking |
| Agent 研究網站並取得資料 | [Scrapling](https://github.com/D4Vinci/Scrapling) | [agent-browser](https://github.com/vercel-labs/agent-browser) | 不代表能合法或穩定取得所有網站 |
| 在沒有 API 的桌面系統完成操作 | [Agent Desktop](https://github.com/vercel-labs/agent-desktop) | [Mika](https://github.com/wangzan101/Mika)（Android） | 不要在正式帳號直接測試高權限操作 |
| 企業知識庫問答 | [WeKnora](https://github.com/Tencent/WeKnora) | [Hindsight](https://github.com/hindsightai/hindsight) | 檢索到文件不等於答案必然正確 |
| 企業 SQL 問答 | [Auto-Ontology](https://github.com/NVIDIA/auto-ontology) | [WeKnora](https://github.com/Tencent/WeKnora) | Schema 不是商業指標定義 |
| Agent 上線前評估 | [iFixAi](https://github.com/ifixai-ai/iFixAi) | [Awesome Agent Evals](https://github.com/benchflow-ai/awesome-evals) | 不要把模型當裁判的評分視為最終事實 |
| 私有模型與推論最佳化 | [FreeToken](https://github.com/FlashML-org/FreeToken) | [colibri](https://github.com/JustVugg/colibri) | 能載入模型 ≠ 可接受的推論速度 |
| AI 影片與產品動畫 | [HyperFrames](https://github.com/heygen-com/hyperframes) | [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | 自動製作仍需素材授權及 QA |
| 社群內容生產與排程 | [Postiz](https://github.com/gitroomhq/postiz-app) | [last30days-skill](https://github.com/mvanhorn/last30days-skill) | Trending 不等於經過時序驗證的爆文 |

---

## 🧩 先分清楚六個常被混用的概念

| 名詞 | 白話定義 | 典型關注點 |
|---|---|---|
| **Framework** | 建立 Agent 互動、狀態與流程的函式庫 | Graph、State、Tool Calls |
| **Harness / Runtime** | 讓 Agent 真正工作的一整套執行環境 | Tool Loop、Filesystem、Context、Sandbox |
| **Orchestrator** | 協調不同 Agent、任務與依賴 | Dispatch、Retry、Queue、Approval |
| **Skill** | 可重複使用的工作指引與資源 | `SKILL.md`、Scripts、References |
| **MCP / Tool** | 提供 Agent 可呼叫的外部能力 | API、Browser、Desktop、Permissions |
| **Evaluation / Governance** | 驗證成果並控制風險 | Accuracy、Policy、Audit、Cost |

> [!TIP]
> **不要預設 Multi-Agent 一定更好。** 如果任務能清楚拆成固定步驟，先考慮 Deterministic Workflow；只有需要多個獨立專業判斷、平行探索或分工審查時，再考慮 Subagents / Agent Teams。

---

## 📚 Repo 全索引

**閱讀方式：** `🏆 #n` 是上方 Top 20 的名次；`🧪` 表示仍屬實驗性質，建議先在隔離環境試用。所有專案都需自行確認授權、相容性與維護狀態。

### 01. Agent Frameworks 與 Orchestration

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) 🏆 #1 | 有狀態的 Graph、分支、循環與持續工作流程 | 企業工作流程、人工核准、復原 |
| [Deep Agents](https://github.com/langchain-ai/deepagents) 🏆 #7 | 具有規劃、工具、Subagents 的 Agent Harness | 想快速建立完整 Agent |
| [AgentScope Java 2.0](https://github.com/agentscope-ai/agentscope-java) | 分散式 Agent、工具核准、Sandbox、Session 恢復 | Java 企業 Agent 與長時間任務；需自行驗證正式部署 |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 自架的多 Agent 控制台，可接 Claude Code、Codex 等 | 集中管理本機、遠端與雲端的 Agent |
| [Paperclip](https://github.com/paperclipai/paperclip) | AI Agent 的組織、任務、預算與批准 | 多 Agent 持續運作管理 |
| [Orkas](https://github.com/Orkas-AI/Orkas) | 桌面型專業 Agent 分工與交付 | 多角色桌面工作台 |
| [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 🧪 | Plugin-first Agent Runtime 設計 | 研究 Harness 可擴充架構 |
| [dsh-superagent Prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) 🧪 | GitHub 事件觸發、任務授權與長時間執行 | Proactive / Event-driven Agents |
| [Claude Code Game Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | 多角色 Agent 階層與工作規則 | 學習 Agent Team 組織設計 |
| [RocketRide](https://github.com/rocketride-org/rocketride-server) | 視覺化 AI Pipeline 與可攜式工作流程 | Pipeline 設計、非工程師共同審查 |
| [Parlant](https://github.com/emcie-co/parlant) | 對話式 Agent 的業務規則與客戶互動 | 客服、對話合規、規則化回應 |
| [Temporal Agent Kit](https://github.com/temporalio-labs/temporal-agent-kit) 🏆 #20 🧪 | Durable workflow、跨重啟恢復、Human Approval、Code Mode | Python/TS 長時間任務；API 實驗中，固定版本 |
| [Raven](https://github.com/EverMind-AI/Raven) 🧪 | 異質 Agent DAG、動態重新規劃、Evolver、執行軌跡 | Meta-harness、研究與跨 Agent 分工；不等於耐久分散式佇列 |
| [LoopX](https://github.com/loopx-project/loopx) 🧪 | 持久 Goal、Todo、Claim/Lease、Heartbeat、證據及人工決策 | 24/7 目標導向 Agent；部分整合仍實驗中 |
| [SoduWork](https://github.com/mdiri-ai/SoduWork) 🧪 | 多 Harness、獨立驗收審查、人工簽核與 Plugin 治理 | 企業跨角色交付；Public Beta；自訂授權 MITNC-1.0，並非標準 MIT，採用前先讀條款 |
| [Cloudflare Agents](https://github.com/cloudflare/agents) | Durable Objects、子 Agent、排程、Code Mode、耐久 Workflows | TypeScript 事件驅動 Agent；評估 Cloudflare 平台依賴 |
| [GitHub Agentic Workflows](https://github.com/github/gh-aw) 🏆 #12 | Markdown 工作流、事件觸發、Sandbox、受限 Safe Outputs | Agentic CI / 受控寫入；使用 0.85.4 以上版本（0.83.3 至 0.85.3 有已公告漏洞），並保留傳統 CI 測試 |
| [Agent Autoloop](https://github.com/KKKKhazix/agent-autoloop) | 事件喚醒、CLI Agent 派工、人工決策、使用量追蹤 | Ambient Agent、背景任務；MIT，外部操作仍須獨立授權 |
| [Pydantic AI / Harness](https://github.com/pydantic/pydantic-ai) 🏆 #5 | 型別化 Agent、可組合 Capabilities、耐久子代理人、Code Mode、Eval | Python 自建 Harness；MIT，固定 SDK / Harness 版本並驗證安全修補 |

### 02. Coding Agents 與開發工作台

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [T3 Code](https://github.com/pingdotgg/t3code) | 遠端管理多種 Coding Agent 工作階段 | 手機、桌面及遠端開發 |
| [Worktrunk](https://github.com/max-sixty/worktrunk) | Git Worktree 建立、切換、整合 | 多個 Agent 平行改程式 |
| [Orca](https://github.com/stablyai/orca) | 平行 Coding Agents、結果比較與審查 | 同題多模型、多種實作比較 |
| [Beads](https://github.com/gastownhall/beads) 🏆 #19 | 持續任務、相依關係及工作狀態 | 跨 Session、長期工程任務 |
| [ThinkRail](https://github.com/JetBrains/thinkrail) | Agentic IDE 與 Living Specifications | 規格驅動、IDE 整合 |
| [Codync](https://github.com/leepokai/Codync) | 行動裝置遠端操作及協作 Coding Agents | Chat-based Agent Teams |
| [OpenMausBot](https://github.com/milind-soni/OpenMausBot) | 聊天式本機 Agent 工作台 | 個人助理、Computer Use |
| [OpenIDEA](https://github.com/l0ng-ai/openidea) | Rust 原生 IDE 與開發工具架構 | 研究 Native Tooling 與 IDE |
| [Craft Anything](https://github.com/storytold/craft-anything) 🧪 | 研究既有軟體的可觀察行為並比較重建成果 | 具合法授權的舊系統翻新 |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | Team 工作流、規劃、執行、驗證及修復 | Claude Code 協作流程；外掛非官方原生功能 |
| [oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex) | Codex Hooks、Agent Teams、HUD 與工作流程擴充 | Codex 多 Agent CLI 教學；依版本檢查實際功能 |
| [OpenCode](https://github.com/anomalyco/opencode) 🏆 #11 | 完整的開源 Coding Agent，核心、伺服器與介面分離 | 不想綁定單一模型供應商 |
| [Cline](https://github.com/cline/cline) | 同時提供 IDE 擴充、CLI 與 SDK 的 Coding Agent | 想在 IDE 內使用或嵌入自家產品 |
| [goose](https://github.com/aaif-goose/goose) | 可擴充的本機 Agent，支援多種模型 | 本機自動化，不限於寫程式 |


### 03. Skills、Prompt Workflow 與規格驅動開發

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [Anthropic Skills](https://github.com/anthropics/skills) 🏆 #6 | Agent Skills 範例、`SKILL.md` 與資源封裝 | 學習建立可重用 Skill |
| [Superpowers](https://github.com/obra/superpowers) 🏆 #2 | 需求探索、TDD、計畫、審查流程 | 提升 Coding Agent 交付品質 |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) 🏆 #16 | 需求變更的提案、規格、設計、任務與歸檔 | 既有專案需求治理、跨 Session 交付 |
| [gstack](https://github.com/garrytan/gstack) | 產品探索、架構、Code Review、QA、Release 的 Skills | Coding Agent 端到端交付；Codex 支援仍標示實驗性 |
| [GitHub Spec Kit](https://github.com/github/spec-kit) | 可組合的規格驅動開發、Bug Fix 與評估流程 | 團隊標準化開發流程及品質關卡 |
| [Everything Claude Code / ECC](https://github.com/affaan-m/ECC) | Agents、Skills、Hooks、Rules 組合 | 研究 Harness Configuration |
| [Matt Pocock Skills](https://github.com/mattpocock/skills) 🏆 #13 | 需求訪談、規格、Ticket、實作與 Review | 工程化 Skill Workflow |
| [Google Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model) | 完整上下文設計、獨立上下文審查 | 規格品質與交叉驗證 |
| [Vercel Skills CLI](https://github.com/vercel-labs/skills) | Skills 搜尋、安裝、更新與管理 | 統一 Skills 管理流程 |
| [jakubkrehel/skills](https://github.com/jakubkrehel/skills) | UI Accessibility、Layout、State Testing | 前端品質與邊界測試 |
| [Unslop](https://github.com/heydamir/unslop) | 既有 UI 的設計檢查與改善 | AI 產生介面的視覺精修 |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | Art Direction 與前端視覺品質流程 | 介面設計方向與 Browser QA |
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | SEO/GEO 與內容檢查 Skills | 搜尋行銷內容工作流 |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | 用 YAGNI 原則約束 Agent 少寫程式碼 | Agent 常過度設計時 |
| [DESIGN.md](https://github.com/google-labs-code/design.md) | 向 Agent 描述視覺識別的格式規範 | 讓 Agent 產出的介面風格一致 |

### 04. Browser Automation 與 Computer Use

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [agent-browser](https://github.com/vercel-labs/agent-browser) 🏆 #10 | 結構化頁面 Snapshot 與操作 CLI | Browser Agent 開發 |
| [Lightpanda](https://github.com/lightpanda-io/browser) | 輕量化 Browser Engine 與自動化 | 瀏覽器執行效能研究 |
| [Agent Desktop](https://github.com/vercel-labs/agent-desktop) | Accessibility API 與桌面操作 | 無 API 的桌面工作流 |
| [Scrapling](https://github.com/D4Vinci/Scrapling) | Python 爬取、解析、資料取得 | 公開網頁資料蒐集 |
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | 跨平台內容讀取工具 | Research Agent 的資料來源層 |
| [Mika](https://github.com/wangzan101/Mika) 🧪 | Android App 控制與行動 Agent | 行動裝置工作自動化 |
| [AI Goofish Monitor](https://github.com/Usagi-org/ai-goofish-monitor) | 定期蒐集、AI 分析與通知系統 | 研究監控產品架構 |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | 以無障礙樹操作網頁的 MCP Server | 需要持續保留瀏覽器狀態的流程 |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | 網頁搜尋、擷取與轉換服務 | 需要大量乾淨網頁內容的 Agent |

> [!CAUTION]
> 網頁讀取與自動化工具**不代表**可以任意存取受保護內容。請遵守目標服務的使用條款、授權、隱私規定與合理速率限制，並避免繞過存取控制。

### 05. Memory、Context Engineering 與 RAG

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Session 工作紀錄、持續記憶與檢索 | Coding Agent 重複工作太多 |
| [Hindsight](https://github.com/hindsightai/hindsight) 🏆 #14 | 長期記憶、回想與反思 | 跨任務經驗累積 |
| [Context Mode](https://github.com/mksglu/context-mode) | 工具輸出裁切、索引與 Context 控制 | 大量工具輸出消耗 Tokens；採 Elastic License 2.0，非 OSI 開源授權 |
| [XERJ](https://github.com/xerj-org/xerj) | 本機搜尋、程式碼/文件索引、MCP | Repo 與文件檢索 |
| [WeKnora](https://github.com/Tencent/WeKnora) | 知識庫問答與 RAG 應用 | 企業文件知識服務 |
| [OpenViking](https://github.com/volcengine/OpenViking) | Agent Context / Memory 組織 | 分層上下文管理研究 |
| [Code-Graph-RAG](https://github.com/vitali87/code-graph-rag) | 程式碼知識圖譜與 RAG | 跨檔案程式結構理解 |
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) 🏆 #17 | 本機程式碼知識圖譜與 MCP 查詢 | 大型 codebase 的結構理解 |
| [Context7](https://github.com/upstash/context7) | 提供 Agent 最新的函式庫文件 | 避免 Agent 使用過時 API |

### 06. Evaluation、Security 與 Governance

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [Cloudflare Security Audit Skill](https://github.com/cloudflare/security-audit-skill) 🏆 #9 | 安全審查、候選漏洞驗證、證據整理 | Coding Agent Code Security |
| [iFixAi](https://github.com/ifixai-ai/iFixAi) | Agent 行為、越權、政策及對抗測試 | Agent 上線前驗收 |
| [Agent Lightning](https://github.com/microsoft/agent-lightning) 🏆 #15 | 輕量的 Agent 強化學習訓練框架 | 進階 Agent Training |
| [Microsoft TokenEconomizer](https://github.com/microsoft/TokenEconomizer) | Micro-skills、Tool Pruning、Failure-loop Intervention | Coding Agent 成本 A/B Test；作者成效須自行重現 |
| [NVIDIA Auto-Ontology](https://github.com/NVIDIA/auto-ontology) | 商業語意層與 Text-to-SQL 評估 | 企業資料問答可信度 |
| [Nasiko](https://github.com/Nasiko-Labs/nasiko) 🧪 | Agent 身分、模型路由、成本與工具管控 | Agent Control Plane |
| [AiSOC](https://github.com/beenuar/AiSOC) 🧪 | AI 輔助安全事件調查與審查 | Security Operations |
| [Awesome Agent Evals](https://github.com/benchflow-ai/awesome-evals) 🏆 #4 | 評估方法、論文、工具與可執行範例 | 建立自己的評估集之前 |
| [SkillSpector](https://github.com/NVIDIA/SkillSpector) 🏆 #18 | Skill 與 MCP 的安全掃描 | 安裝第三方 Skill 之前 |

### 07. Enterprise Integration、Data 與 Infrastructure

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [Spotify Portal AI Plugins](https://github.com/spotify/portal-ai-plugins) | 內部服務目錄、受控操作、開發者平台整合 | Enterprise Tool Gateway |
| [NetBird](https://github.com/netbirdio/netbird) | Zero Trust 網路與安全存取 | Agent 連接內部服務 |
| [Floci](https://github.com/floci-io/floci) | 本機 AWS 服務模擬 | Cloud Agent PoC 整合測試 |
| [FreeToken](https://github.com/FlashML-org/FreeToken) | MoE 模型推論、CPU/GPU 協同執行 | 私有 LLM 推論研究 |
| [colibri](https://github.com/JustVugg/colibri) | 大型 MoE 模型的分層記憶體推論 | 受限硬體的模型服務 |
| [World Monitor](https://github.com/koala73/worldmonitor) | 多來源情報儀表板與 AI 分析 | Enterprise Intelligence |
| [FastMCP](https://github.com/PrefectHQ/fastmcp) 🏆 #8 | 建立 MCP Server、Client 與互動介面 | 把內部系統開放給 Agent 使用 |
| [Dify](https://github.com/langgenius/dify) | 視覺化 Agent 工作流程與 RAG 平台 | 需要快速自架、讓非工程師參與 |
| [n8n](https://github.com/n8n-io/n8n) | 具備 AI 節點的工作流程自動化平台 | 串接大量既有服務 |
| [Composio](https://github.com/ComposioHQ/composio) | 預先整合的工具與託管認證 | Agent 需要連接多種 SaaS |

### 08. AI 商業應用與多模態產品

| Repo | 適合研究什麼 | 何時優先考慮 |
|---|---|---|
| [Postiz](https://github.com/gitroomhq/postiz-app) | 社群內容排程、管理與分析 | Content Operations |
| [last30days-skill](https://github.com/mvanhorn/last30days-skill) | 近期話題研究與跨來源觀察 | Trend Discovery |
| [Horizon](https://github.com/Thysrael/Horizon) | 多來源情報蒐集、評分、去重、雙語摘要及定期發布 | 技術情報雷達與研究自動化；注意資料時效 |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | HTML/CSS 程式化影片生成 | 教學、品牌與資料動畫 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | AI 影片製作 Pipeline | 多階段影片產製 |
| [Lemo-Opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 可重用影片風格與 Creative Skills | Agentic Filmmaking |
| [SolidCraft](https://github.com/tangency-labs/solidcraft) | 參數化 CAD 與 MCP | 製造業工程軟體 Agent |
| [Archify](https://github.com/tt-a1i/archify) | 系統架構圖、規格與程式碼證據 | 架構提案與審查 |
| [Doop](https://github.com/doop-design/doop) | 人類與 Agent 共用設計 Canvas | UI 設計交付與核准 |
| [Hex](https://github.com/anomalyco/hex) | 本機優先語音輸入與轉錄 | Voice-first Agent 介面 |

### 09. 學習資源與研究

| Repo / 資源 | 核心內容 | 推薦對象 |
|---|---|---|
| [AI Engineering from Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) 🏆 #3 | AI / RAG / Agent / Security / Evaluation 分階段學習 | 系統化補強基礎 |
| [AI Engineering Hub](https://github.com/patchy631/ai-engineering-hub) | Agentic RAG、MCP、多模態範例專案 | 喜歡從程式學習的人 |
| [Agent Skills 規格](https://agentskills.io/) | Skills 格式與可攜性 | Skill 作者 |
| [MCP 官方文件](https://modelcontextprotocol.io/) | Tool / Context 協定與架構 | MCP Tool 開發者 |
| [SWE-bench](https://www.swebench.com/) | 真實程式修復任務的評估方向 | Coding Agent 評估者 |
| [LangGraph 官方文件](https://docs.langchain.com/oss/python/langgraph/overview) | Graph、Persistence、Human-in-the-loop | Python Agent 工程師 |

> 12 月新收錄的其他專案見 [2026-12 精選特輯](./ai-repos-2026-12-25.md)，更早的每日紀錄見[歷史索引](./README_ARCHIVE_2026-07-26.md)。

---

## 🎓 Google AI Agent 生態系課程教材庫（24 篇）

> **最後更新：2026-12-26。** 依 **M1–M5 五大模組**交替收錄 **YouTube 實作教學** 與 **Google Developers Blog / LinkedIn 技術長文**，每篇為獨立 Markdown 教材筆記（含原始連結、核心痛點、技術重點、企業 Demo 切角與討論題）。完整模組總覽、2026 更名對照與候補清單請見 [google-ai-agent-course/README.md](./google-ai-agent-course/README.md)（含 [最新完整版 Word 彙整檔](./google-ai-agent-course/Google_AI_Agent_生態系教材彙整_最新完整版.docx)）。

| # | 輪次 / 模組 | 來源 / 日期 | 教材筆記 |
| :--- | :--- | :--- | :--- |
| 01 | 第 1 輪 · M1 | YouTube · 2026-10-10 | [Inside the Gemini Agent：跨終端雲端代理](./google-ai-agent-course/01_M1_2026-10-10_inside-the-gemini-agent.md) |
| 02 | 第 1 輪 · M2 | Blog · 2026-12-15 | [Google AI Studio 免費發布與資料分析](./google-ai-agent-course/02_M2_2026-12-15_google-ai-studio-publish-and-analytics.md) |
| 03 | 第 1 輪 · M3 | YouTube · 2026-12-19 | [Google ADK 2.0 Graph Workflows 實戰](./google-ai-agent-course/03_M3_2026-12-19_google-adk-2-graph-workflows.md) |
| 04 | 第 1 輪 · M4 | Blog · 2026-12-17 | [以 A2A 呼叫 Gemini Enterprise 代理](./google-ai-agent-course/04_M4_2026-12-17_gemini-enterprise-a2a-proxy.md) |
| 05 | 第 1 輪 · M5 | YouTube · 2026-11-30 | [Deploy ADK to Cloud Run 避坑](./google-ai-agent-course/05_M5_2026-11-30_deploy-adk-to-cloud-run.md) |
| 06 | 第 2 輪 · M1 | Blog · 2026-12-08 | [Google AI Edge Gallery 地端結構化決策](./google-ai-agent-course/06_M1_2026-12-08_google-ai-edge-gallery-decisions-api.md) |
| 07 | 第 2 輪 · M2 | YouTube · 2026-12-01 | [n8n Agents 搭配免費 Gemini API 避坑](./google-ai-agent-course/07_M2_2026-12-01_n8n-agents-free-gemini-api.md) |
| 08 | 第 2 輪 · M3 | Blog · 2026-10-15 | [google/adk-recipes 三層式 Repo 導覽](./google-ai-agent-course/08_M3_2026-10-15_google-adk-recipes-tour.md) |
| 09 | 第 2 輪 · M4 | YouTube · 2026-06-02 | [MCP + ADK + BigQuery 自動化接案](./google-ai-agent-course/09_M4_2026-06-02_mcp-adk-bigquery-project-intake.md) |
| 10 | 第 2 輪 · M5 | Blog · 2026-12-03 | [Agent Anomaly Detection 異常偵測](./google-ai-agent-course/10_M5_2026-12-03_agent-anomaly-detection.md) |
| 11 | 第 3 輪 · M1 | YT Shorts · 2026-12-23 | [Google Antigravity 手機 App 派工實作](./google-ai-agent-course/11_M1_2026-12-23_google-antigravity-mobile-app.md) |
| 12 | 第 3 輪 · M2 | Blog · 2026-11-03 | [用輕量分類器路由 Gemini 與思考層級](./google-ai-agent-course/12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) |
| 13 | 第 3 輪 · M3 | YT Shorts · 2026-12-01 | [Antigravity CLI（agy）入門教學](./google-ai-agent-course/13_M3_2026-12-01_antigravity-cli-agy-tutorial.md) |
| 14 | 第 3 輪 · M4 | Blog · 2026-12-14 | [ARD 與 AI Catalog 信任探索標準](./google-ai-agent-course/14_M4_2026-12-14_ard-and-ai-catalog-discovery.md) |
| 15 | 第 3 輪 · M5 | YouTube · 2026-11-29 | [Gemini Enterprise Agent Platform 全景](./google-ai-agent-course/15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) |
| 16 | 第 4 輪 · M1 | Blog · 2026-12-17 | [LiteRT 桌面端三大硬體加速器實測](./google-ai-agent-course/16_M1_2026-12-17_gemma-4-desktop-litert-accelerators.md) |
| 17 | 第 4 輪 · M2 | YouTube · 2026-09-29 | [Google AI Studio 端到端實作（含 Firebase）](./google-ai-agent-course/17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md) |
| 18 | 第 4 輪 · M3 | Blog · 2026-10-19 | [ADK 串流工具與非阻塞語音代理](./google-ai-agent-course/18_M3_2026-10-19_adk-streaming-voice-agent.md) |
| 19 | 第 4 輪 · M4 | YouTube · 2026-11-02 | [當 A2A 遇上 MCP：開源多代理互通實戰（ducktAIpe）](./google-ai-agent-course/19_M4_2026-11-02_when-a2a-meets-mcp-ducktaipe.md) |
| 20 | 第 4 輪 · M5 | Blog · 2026-11-20 | [內部 Cloud Run MCP 安全連線至 Gemini Enterprise](./google-ai-agent-course/20_M5_2026-11-20_internal-cloud-run-mcp-gemini-enterprise.md) |
| 21 | 第 5 輪 · M1 | YouTube · 2026-12-18 | [Gemini Computer Use on Mac 免費實測](./google-ai-agent-course/21_M1_2026-12-18_gemini-computer-use-mac-free.md) |
| 22 | 第 5 輪 · M2 | Blog · 2026-11-17 | [Google AI Studio 建置全端原生 Android App](./google-ai-agent-course/22_M2_2026-11-17_google-ai-studio-android-fullstack.md) |
| 23 | 第 5 輪 · M3 | YouTube · 2026-06-05 | [用 Antigravity 2.0 與 Agents CLI 自動化完整 ADLC](./google-ai-agent-course/23_M3_2026-06-05_antigravity-2-adlc-automation.md) |
| 24 | 第 5 輪 · M4 | Blog · 2026-12-22 | [Google 資料中心供應鏈 AI 平台：ADK 與 Remote MCP](./google-ai-agent-course/24_M4_2026-12-22_data-center-supply-chain-adk-mcp.md) |

---

## 🎓 接著往下走

讀完想動手，看 [AI Agent 工程實戰指南](./AWESOME_AI_AGENT_ENGINEERING.md)：

- [進階編排與六小時 Workshop](./AWESOME_AI_AGENT_ENGINEERING.md#-advanced-agent-orchestration--harness-engineering)
- [常見選型對決](./AWESOME_AI_AGENT_ENGINEERING.md#️-常見選型對決)
- [五個可驗收的專案藍圖](./AWESOME_AI_AGENT_ENGINEERING.md#️-從收藏到實作五個-project-blueprints)
- [30 天學習路線](./AWESOME_AI_AGENT_ENGINEERING.md#️-30-天學習路線)
- [企業級驗收框架](./AWESOME_AI_AGENT_ENGINEERING.md#-企業級-agent-驗收框架)
- [收錄標準](./AWESOME_AI_AGENT_ENGINEERING.md#-收錄標準與資料可信度)與[貢獻指南](./AWESOME_AI_AGENT_ENGINEERING.md#-貢獻指南)

<div align="center">

### ⭐ Stop collecting Agents. Start engineering outcomes.

</div>
