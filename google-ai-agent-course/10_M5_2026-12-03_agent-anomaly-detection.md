---
id: "10"
module: "M5"
module_name: "雲端正式部署與治理"
cycle: "第 2 輪"
source_type: "Blog"
published_date: "2026-12-03"
title: "Agent Anomaly Detection 異常偵測"
original_title: "Catch token misuse with Agent Anomaly Detection"
source_url: "https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#10] Agent Anomaly Detection 異常偵測

> **模組**：M5 雲端正式部署與治理 ｜ **輪次**：第 2 輪 ｜ **來源**：Blog（2026-12-03）

- **完整標題**：`Catch token misuse with Agent Anomaly Detection`
- **來源類型與日期**：Google Developers Blog（Kevin Islas，Senior Software Engineer，2026-12-03）
- **原始連結**：[https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)

**核心痛點與定位**：Agent 對外部開放後，惡意或低效的使用行為不會觸發系統錯誤，卻會讓帳單無聲暴增。多數團隊的第一反應是設定「單一會話 Token 上限」，但這會 **誤傷最重度的正當付費用戶**（例如起草合夥人備忘錄的律師，或做大型盡職調查的顧問團隊）。

**兩階段異常偵測架構（Private Preview，ADK 2.1.0+）**：

- **三大常見濫用模式**：(1) **Token spike**（要求遠超人類可讀份量，例如「不得摘要，輸出超過 30,000 字」）；(2) **Recursive meta-summary**（反覆改寫上一輪自己的答案而不回查原始文件，縮短、擴寫再縮短）；(3) **Infinite loop**（不斷要求「再給一個版本」，永遠沒有明確交付終點）。
- **低成本兩階段非同步管線**：第一階段以 **便宜的統計規則** 篩檢所有流量（監控 Token 使用量跨呼叫攀升趨勢）；僅針對可疑會話進入第二階段，由 **Gemini 深度閱讀完整會話脈絡** 判斷是否為真正濫用。全程在背景非同步執行（落後約 **2 分鐘**），不增加即時回應延遲。
- **模擬 A/B 測試成效**：在包含 106 筆失控濫用會話的模擬法律文件審查測試中（同時納入日常、重度正當與濫用三組），加入 Token Misuse 偵測器後，**召回率（Recall）從 29% 躍升至 76%，精確率（Precision）從 94% 提升至 98%**，且對 **重度正當用戶零誤報（Zero False Positives）**。若遇到超長迴圈會話，也可搭配 ADK Callback 透過 API 讀取警示並在下一輪前及時煞車。

**教學／企業 Demo 切角**：極佳的「高階營運治理」案例，用法律盡職調查 vs. 濫用灌水對比，一眼說明為何「行為分析」完勝「死板上限」。

**去重評估**：保留（互補）。補上 M5 在成本失控與異常行為監控方面的空白，與 #12（預防性路由降本）組成完整的雙重成本防線。

**Podcast / 影片討論題**：
1. 為什麼「單日／單次 Token 硬上限」對專業服務或高單價 B2B 產品反而可能是致命傷害？
2. 面對「落後 2 分鐘的非同步偵測」，哪些場景必須靠即時護欄攔截、哪些適合交給背景偵測再發告警？

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
