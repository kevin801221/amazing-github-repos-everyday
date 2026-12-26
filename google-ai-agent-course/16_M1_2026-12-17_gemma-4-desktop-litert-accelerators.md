---
id: "16"
module: "M1"
module_name: "個人終端與遠端操作"
cycle: "第 4 輪"
source_type: "Blog"
published_date: "2026-12-17"
title: "LiteRT 桌面端三大硬體加速器實測"
original_title: "Run Gemma 4 faster on desktop with new LiteRT accelerators"
source_url: "https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#16] LiteRT 桌面端三大硬體加速器實測

> **模組**：M1 個人終端與遠端操作 ｜ **輪次**：第 4 輪 ｜ **來源**：Blog（2026-12-17）

- **完整標題**：`Run Gemma 4 faster on desktop with new LiteRT accelerators`
- **來源類型與日期**：Google Developers Blog（Marissa Ikonomidis、Jingjiang Li、Matt Kreileder，2026-12-17；LinkedIn 公開搜尋無結果遞補）
- **原始連結**：[https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)

## 先講結論

- LiteRT 用同一套 API 支援三種桌面加速：NVIDIA GPU、Apple Neural Engine、Intel NPU。
- GPU 版追求**速度**，NPU 版追求**省電和不搶 GPU**，兩者用途不同。
- 159.8 tokens/s 是 **RTX 5080 桌上型顯示卡**的成績，不是筆電。
- 所有數字都是 Google 內部測試，換機器、模型或長度就會改變。

## 背景與定位

**核心痛點與定位**：筆電與桌機跑本機 LLM／AI Agent 雖可省雲端費用並保護敏感程式碼，但長脈絡推論常面臨首字延遲高、耗電快與搶佔 GPU 資源。LiteRT 新增三大硬體後端，透過同一套 API 免改碼即可啟用加速。

## 重點整理

**三大桌面加速器與實測基準**：

- **NVIDIA TensorRT RTX（Windows／Linux，Gemma 4 26B-A4B）**：RTX 5080（16 GB VRAM）64k context 測試下，prefill 達 **7,157 tokens/s（較 `llama.cpp v1.1.1` 快 1.6 倍，TTFT 15.1s → 9.0s）**，decode 達 **159.8 tokens/s（快 1.4 倍，+48%）**；最高支援 **256k context**（128k 與 256k 需 >= 20 GiB 可用主機記憶體），並可在 **Antigravity SDK** 選用為離線後端。
- **Apple Core AI（Neural Engine，MacBook Pro M4 Pro 48GB，Gemma 4 E2B）**：16k-token（約 24 頁）摘要比 Metal GPU **快 1.5 倍** 且 **SoC 能耗減少 13.2 倍**；搭配離線會議助理 **Foresight** 展示。
- **Intel OpenVINO™ toolkit（Core Ultra 9 386H Series 3 NPU，Gemma 4 12B）**：32,640-token 測試達 332.5 tokens/s prefill、11.8 tokens/s decode，**decode 較 iGPU 快約 1.30 倍、每 token 能耗約減半**；搭配 Windows 版離線語音改寫應用 **Eloquent**。

## 深入解析

### 三種加速器比較

| 項目 | NVIDIA TensorRT RTX | Apple Core AI | Intel OpenVINO |
|:---|:---|:---|:---|
| 硬體 | RTX GPU | Neural Engine | Core Ultra Series 3 NPU |
| 系統 | Windows、Linux | macOS、iOS | 測試環境為 Windows 11 |
| 測試模型 | Gemma 4 26B-A4B | Gemma 4 E2B | Gemma 4 12B |
| 比較對象 | llama.cpp v1.1.1 | LiteRT 的 Metal GPU | LiteRT 的內建 GPU |
| 主要優勢 | 長脈絡速度 | 能耗 | 能耗，並空出 GPU |
| 適合 | 離線寫程式 | 背景摘要 | 離線聽寫和改寫 |

### NVIDIA 測試數據

| 裝置 | 脈絡 | Prefill（tokens/s） | 首字時間 | Decode（tokens/s） |
|:---|---:|---:|:---|:---|
| GeForce RTX 5080（16 GB） | 64k | 7,157 | 15.1 → 9.0 秒 | 108.2 → 159.8 |
| Surface Laptop Ultra（RTX Spark） | 32k | 3,687 | 14.8 → 8.6 秒 | 72.7 |

箭頭左邊是 llama.cpp，右邊是 LiteRT。兩列的脈絡長度不同，不能直接互比。

**16 GB 顯示記憶體怎麼跑 256k？** 專家權重約 11.6 GB，LiteRT 把 KV cache 留在顯示記憶體，放不下的權重從主機記憶體串流。所以 128k 和 256k 都需要**至少 20 GiB 的可用主機記憶體**。

### Apple 與 Intel 測試數據

| 平台 | 任務 | 結果 |
|:---|:---|:---|
| MacBook Pro（M4 Pro，48 GB） | 16,000 tokens 濃縮成 128 tokens | 快 1.5 倍，**能耗**少 13.2 倍 |
| Intel Core Ultra 9 386H | 32,640 tokens 輸入、128 tokens 輸出 | Prefill 332.5、Decode 11.8 tokens/s；Decode 快約 1.3 倍，每 token 能耗約一半 |

### 三個指標要分開看

- **Prefill**：讀完輸入的速度。文件越長越重要。
- **首字時間**：按下送出到看見第一個字，最影響體感。
- **Decode**：吐字速度。長篇輸出和寫程式時重要。

**能耗不是功耗。** 能耗是完成整件工作用掉的電，功耗是每一刻的用電速度。原文的 13.2 倍是能耗，影響的是電池能撐多久。

### 怎麼分配工作

```mermaid
flowchart TD
    A["新工作"] --> B{"背景常駐<br/>或使用電池？"}
    B -->|"是"| C["NPU 小模型<br/>聽寫、會議摘要"]
    B -->|"否"| D{"資料不能外傳，<br/>或需要大量重複執行？"}
    D -->|"是"| E["RTX GPU<br/>離線寫程式"]
    D -->|"否"| F["雲端模型<br/>最困難的推理"]
```

## 動手做

### 練習：量測自己的電腦（60 分鐘）

1. 安裝 LiteRT-LM，依硬體選擇官方快速入門。
2. 準備三種輸入：約 500、4,000、16,000 tokens，內容使用公開文件。
3. 每種輸入先跑一次暖機，再跑三次取平均。
4. 記錄首字時間、Decode 速度，以及執行時能不能順暢開視訊會議。
5. 接電源和用電池各測一次。

| 輸入長度 | 首字時間 | Decode | 視訊是否順暢 | 電源 |
|---:|:---|:---|:---|:---|
| 500 | | | | |
| 4,000 | | | | |
| 16,000 | | | | |

**完成標準**：能說出哪一種工作適合留在本機，並附上自己的數字。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 第一次載入特別久 | 正在為硬體編譯並快取 | 第二次再計時 |
| 長脈絡執行失敗 | 主機記憶體不足 | 確認有 20 GiB 可用，或縮短脈絡 |
| 速度比官方慢很多 | 省電模式、量化版本或 MTP 設定不同 | 對齊測試條件再比較 |
| NPU 沒有運作 | 部分運算退回 CPU | 檢查支援的模型和驅動版本 |

## 限制與注意事項

- 數據皆為 Google 內部基準，且**沒有啟用 MTP**。Intel 測試在 2026 年 11 月初進行，其餘為 12 月。
- Intel 圖表是相對基準的約略值，原文提醒速度和能耗是兩個獨立指標。
- 離線執行能避免內容送到雲端，但不等於整體安全。磁碟加密、更新和權限仍要處理。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：用來說明「把常駐摘要／聽寫卸載至 NPU、大型寫碼迴圈交給 RTX GPU、最重度推理才送雲端」的終端混合架構。

## 和其他教材的關係

**去重評估**：保留（互補）。與 #06（手機／跨平台單次決策 API）互補，補足桌面端完整模型硬體加速數據。

## 討論題

**Podcast / 影片討論題**：
1. 當 26B 模型能在 RTX 5080 桌機顯示卡以 64k context 跑到約 160 tokens/s 時，機密程式碼全離線開發是否已過臨界點？
2. 為什麼在筆電日常情境中，「能耗少 13.2 倍」與「騰出 GPU 開視訊會議」比單純最高吞吐量更有感？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 159.8 tokens/s 是哪一種硬體？</summary>

GeForce RTX 5080，64k 脈絡。筆電 RTX Spark 在 32k 下是 72.7 tokens/s。

</details>

<details>
<summary>2. 「能耗少 13.2 倍」對使用者代表什麼？</summary>

完成同一份摘要用掉的電少很多，電池撐得更久。

</details>

<details>
<summary>3. 會議摘要為什麼適合放在 NPU？</summary>

它是長時間背景工作，NPU 省電，也能把 GPU 留給視訊。

</details>

## 來源與查證

- **依據**：[官方部落格原文](https://developers.googleblog.com/run-gemma-4-faster-on-desktop-with-new-litert-accelerators/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #15 Gemini Enterprise Agent Platform 全景](./15_M5_2026-11-29_gemini-enterprise-agent-platform-tour.md) ｜ [#17 Google AI Studio 端到端實作（含 Firebase） →](./17_M2_2026-09-29_google-ai-studio-beginner-tutorial-firebase.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
