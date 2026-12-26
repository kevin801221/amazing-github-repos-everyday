---
id: "13"
module: "M3"
module_name: "代理開發框架"
cycle: "第 3 輪"
source_type: "YT Shorts"
published_date: "2026-12-01"
title: "Antigravity CLI（agy）入門教學"
original_title: "Antigravity CLI 教學：Google 免費AI 幫你操作電腦、裝軟體 #Shorts"
source_url: "https://www.youtube.com/shorts/11SWMWMczwI"
---

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)

# [#13] Antigravity CLI（agy）入門教學

> **模組**：M3 代理開發框架 ｜ **輪次**：第 3 輪 ｜ **來源**：YT Shorts（2026-12-01）

- **完整標題**：`Antigravity CLI 教學：Google 免費AI 幫你操作電腦、裝軟體 #Shorts`
- **來源類型與日期**：YouTube Shorts（阿正老師／軟體玩家，`@軟體玩家-software_player`，2026-12-01）
- **原始連結**：[https://www.youtube.com/shorts/11SWMWMczwI](https://www.youtube.com/shorts/11SWMWMczwI)（圖文教學：[pcrookie.com](https://pcrookie.com/antigravity-cli-windows-tutorial/)）

## 先講結論

- `agy` 是 Antigravity 的終端機版本，一行指令就能安裝，不需要 Node.js。
- 可以直接用中文請它查系統資訊、裝軟體、改檔案，動手前會先問你。
- 額度說明已經變了：影片說「每日免費額度、Gemini 3 Pro」，官方方案頁現在是**每週額度，模型為 Gemini Helium 和 Gemini Hydrogen**。
- 舊的 Gemini CLI 停用只影響個人用戶，企業授權仍可使用。

## 背景與定位

**核心痛點與定位**：許多使用者想體驗終端機 AI 代理，但被 Node.js 環境安裝與指令門檻勸退。**Antigravity CLI（指令 `agy`）** 是 Google 在 2026 I/O 推出的 Gemini CLI 升級版（舊版個人免費 Gemini CLI 已於 2026 年 6 月 18 日停用），免裝 Node.js、一行官方指令即可安裝。

## 重點整理

**關鍵特色與實務提醒**：

- **跨平台與免費額度**：支援 Windows、macOS 與 Linux；以個人 Google 帳號登入即可免費使用（官方目前為每週額度，模型為 Gemini Helium 與 Gemini Hydrogen；影片錄製時的說法是每日額度與 Gemini 3 Pro），並可無縫接回 Antigravity 桌面版接續工作。
- **中文自然語言系統操作**：可直接請它查詢 CPU、記憶體、系統版本或透過 `winget` 安裝軟體；也能同時派出多個 AI 代理在背景作業。
- **人工確認安全閥**：每次修改檔案或執行指令前都會先停下來詢問，使用者按下 `Y` 確認後才會真正動手執行。

## 深入解析

### 安裝

安裝指令會從網路下載並直接執行腳本，請確認網址是 `antigravity.google` 再貼上。

**Windows（PowerShell）**

```powershell
irm https://antigravity.google/cli/install.ps1 | iex
```

**macOS、Linux**

```bash
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

確認並啟動：

```bash
agy --version
agy
```

第一次啟動會開瀏覽器請你登入 Google 帳號。找不到指令時，先關掉終端機再重開。

### 常用指令

| 指令 | 用途 |
|:---|:---|
| `/help` | 查看所有指令 |
| `/usage` | 查看剩餘額度 |
| `/agents` | 查看背景代理 |
| `/clear` | 清除目前對話 |
| `/logout` | 登出帳號 |

### 第一次可以試的四句話

依風險由低到高排列：

| 等級 | 指令範例 | 會改變電腦嗎 |
|:---|:---|:---:|
| 只看 | 「告訴我這台電腦的 CPU、記憶體和系統版本」 | 不會 |
| 整理 | 「列出下載資料夾裡最大的 10 個檔案，先不要刪除」 | 不會 |
| 新增 | 「在這個資料夾建立 notes.md，整理剛才的結果」 | 會 |
| 安裝 | 「用 winget 安裝 7-Zip，先告訴我套件來源」 | 會 |

### 核准前看三個地方

看到確認畫面時，不要只按 Y：

1. **動作**：是讀取，還是刪除、安裝、上傳？
2. **範圍**：路徑是不是只有目前的資料夾？
3. **來源**：下載網址或套件名稱是不是你認得的？

```mermaid
flowchart LR
    A["agy 提出指令"] --> B{"看得懂它要做什麼？"}
    B -->|"看不懂"| C["請它先解釋"]
    B -->|"看得懂"| D{"會刪除、外傳<br/>或要求管理員權限？"}
    D -->|"會"| E["先備份或拒絕"]
    D -->|"不會"| F["核准"]
```

### Gemini CLI 停用影響誰

| 使用者 | 2026-06-18 之後 |
|:---|:---|
| 免費、Google AI Pro、Ultra 個人用戶 | 停用，改用 `agy` |
| Gemini Code Assist Standard、Enterprise | 不受影響 |
| 透過 Google Cloud 使用的企業用戶 | 不受影響 |

## 動手做

### 練習：安全地完成第一個終端機任務（25 分鐘）

1. 建立空資料夾 `agy-lab`，在裡面啟動 `agy`。
2. 請它查詢系統資訊，並存成 `system.md`。
3. 請它產生 10 個測試用文字檔，檔名故意不一致。
4. 要求它**先列出改名計畫**，你確認後才執行。
5. 請它說明剛才改了哪些檔案，再自己用 `ls` 或 `dir` 核對。
6. 用 `/usage` 看這次用了多少額度。

**完成標準**：能指出一次你拒絕或要求修改的操作，並說明原因。

## 常見問題與排查

| 狀況 | 可能原因 | 處理方式 |
|:---|:---|:---|
| 找不到 `agy` 指令 | PATH 還沒更新 | 重開終端機 |
| PowerShell 說無法辨識 `irm` | 在命令提示字元（cmd）執行 | 改開 PowerShell |
| 登入後不能使用 | 用了公司或學校帳號 | 改用個人帳號，或請管理員確認企業方案 |
| 額度很快用完 | 複雜任務消耗較多 | 拆小任務，先用 `/usage` 觀察 |

## 限制與注意事項

- 額度與模型以 [官方方案頁](https://antigravity.google/docs/plans/) 為準，本篇查證日為 2026-12-26。
- 按 Y 是最後一道提醒，不是安全隔離。處理重要資料前仍要備份。
- 本課程沒有在 Windows 上實測安裝流程。

## 教學與企業 Demo 切角

**教學／企業 Demo 切角**：適合用來替非資訊背景學員降低 CLI 恐懼，用 60 秒示範「免裝環境、一行指令啟動、先確認再改檔」的友善體驗。

## 和其他教材的關係

**去重評估**：保留（互補）。補足舊版 Gemini CLI 退場至 `agy` 的關鍵轉移資訊與繁體中文入門教學。

## 討論題

**Podcast / 影片討論題**：
1. AI 代理直接走進終端機幫忙裝軟體、改設定時，「按 Y 確認才執行」夠安全嗎？企業 IT 還需要加上哪些層級的限制？
2. 舊版工具快速退場並整併進 `agy` 生態系，對個人開發者的工作流整理有什麼啟示？

## 自我檢核

先自己回答，再展開答案。

<details>
<summary>1. 公司使用 Gemini Code Assist Enterprise，需要因為 Gemini CLI 停用而搬家嗎？</summary>

不需要，停用只影響個人用戶。

</details>

<details>
<summary>2. 核准前要看哪三件事？</summary>

動作、影響範圍和來源。

</details>

<details>
<summary>3. 影片說每日額度，官方頁說每週額度，該相信哪一個？</summary>

以官方現行頁面為準，影片反映的是錄製當時的狀況。

</details>

## 來源與查證

- **依據**：[影片逐字稿與說明欄](https://www.youtube.com/shorts/11SWMWMczwI)；另參考 [圖文教學](https://pcrookie.com/antigravity-cli-windows-tutorial/)與 Antigravity 官方[方案說明](https://antigravity.google/docs/plans/)。
- **查證日期**：2026-12-26。產品名稱、額度、價格與預覽狀態可能改變。
- **編者補充**：練習、排查表與檢核題由本課程整理，不是原作者的內容。

---

[← #12 用輕量分類器路由 Gemini 與思考層級](./12_M2_2026-11-03_cheap-classifiers-route-gemini-thinking.md) ｜ [#14 ARD 與 AI Catalog 信任探索標準 →](./14_M4_2026-12-14_ard-and-ai-catalog-discovery.md)

[⬅ 返回 repo 首頁](../README.md) · [📚 返回課程總索引](./README.md)
