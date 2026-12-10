<div align="center">
  <h1>🎸 OLDMAN'S Player — 老人的樂器練習播放器</h1>
  <p><b>免安裝、純瀏覽器運作｜專為練琴與練唱打造的「影片循環 × PDF 互動樂譜 × 節拍器」神器</b></p>
  <p>
    <a href="https://eledgetw.github.io/OLDMAN_PLAYER/">
      <img src="https://img.shields.io/badge/🚀_立即免費使用-Live_Demo-2563eb?style=for-the-badge" alt="Live Demo" />
    </a>
  </p>
  <img src="playerdemo.gif" alt="OLDMAN'S Player Demo" width="760px"><br><br>
  <img src="02.png" alt="OLDMAN'S Player Interface" width="760px">
</div>

---

<details open>
<summary><h2 style="display: inline-block; cursor: pointer;">🇹🇼 繁體中文 — 3 分鐘快速上手</h2></summary>

### 🧭 4 步開始練琴（流程總覽）

```mermaid
flowchart LR
    A["📂 1. 拖曳檔案<br/>影片 / PDF / JSON"] --> B["✂️ 2. 切段命名<br/>雙擊片段建立區間"]
    B --> C["📄 3. 拖曳上譜<br/>區間按鈕拖到 PDF"]
    C --> D["🔁 4. 點譜開練<br/>變速・循環・存檔"]
```

---

### 🖥️ 介面長這樣（一眼看懂每個區域）

<table>
  <thead>
    <tr>
      <th colspan="2" align="center">🔝 頂部工具列： 📂 匯入 ｜ 💾 存檔 ｜ 🐢 0.5x / 0.8x / 1.0x ｜ 📄 開啟樂譜 ｜ 中 / EN</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td width="50%" valign="top">
        <b>🎬 左側：練習影片區</b><br><br>
        • <b>🔍 框選放大 (<code>Z</code>)</b>：框出左手／指板特寫<br>
        • <b><code>←</code> <code>→</code></b>：切換上一段 / 下一段<br>
        • <b>★ 最愛</b>：標記常練難點段落
      </td>
      <td width="50%" valign="top">
        <b>📄 右側：PDF 樂譜區</b>（中線可左右拖曳調寬度）<br><br>
        • <b>▶ 播放 & 變速</b>：免切回影片直接控制<br>
        • <b>標註工具</b>：<code>T</code> 文字 ｜ <code>□</code> 方框 ｜ <code>―</code> 線條 ｜ <code>⌒</code> 弧線<br>
        • <b>✂ 精簡譜面</b>：自動藏五線譜 / 純六線譜去空白<br>
        • <b>🟣 互動錨點</b>：拖曳區間按鈕上譜，點譜同步跳轉<br>
        • <b>🥁 節拍器</b>：左側可展開（30–244 BPM）
      </td>
    </tr>
    <tr>
      <td colspan="2">
        <b>🎞️ 底部：音訊波形時間軸</b> — <code>A</code> 選取 ｜ <code>B</code> 切割 ｜ <b>雙擊片段</b> 建立練習區間<br>
        <b>🟣 區間按鈕列</b> — <code>[前奏]</code> <code>[主歌A]</code> <code>[副歌]</code> <code>[尾奏]</code>（<code>Shift + 點擊</code> 可多段連播）
      </td>
    </tr>
  </tbody>
</table>

---

### 📖 新手 4 步驟教學

#### 步驟 1️⃣ 載入檔案
- 直接把 **練習影片**、**PDF 樂譜**（或之前的 `.json` 存檔）**一次拖曳進瀏覽器**即可。
- 💡 影片建議：**30 分鐘以內、500MB 以下**（本地解析波形最順暢）。

#### 步驟 2️⃣ 切出想練的段落
- 按 **`B`（分割模式）** 在波形上點擊，把長影片切成一小段一小段。
- 切回 **`A`（選取模式）** 後，**雙擊片段**輸入名稱（例如 `前奏`、`難點1`），下方就會出現紫色區間按鈕。

#### 步驟 3️⃣ 把區間綁定到 PDF 樂譜
- 點擊 **📄 樂譜圖示** 打開左右分割畫面（可拖曳中線調整比例，雙擊中線恢復 50/50）。
- 將右側列表的 **🟣 區間按鈕** 直接 **拖曳到 PDF 對應小節** 上放開，即建立互動錨點。

#### 步驟 4️⃣ 開始循環練琴與存檔
- **單段循環**：點任一區間按鈕或譜面錨點 → 影片與樂譜同步跳轉並無限循環。
- **多段連播**：按住 `Shift`（或開「多選」）依序點選多個區間 → 按 **`空白鍵`** 依序無縫連播。
- **隨時停止**：按 **`Esc`** 或 **輕點 PDF 空白處** 即可取消循環並暫停。
- **保存進度**：按 **`Ctrl + S`**（Mac 用 `Cmd + S`）存成 `.json`，下次拖進來直接繼續練！

---

### ✨ 6 大實用功能速查

| 圖示 / 功能 | 一句話看懂怎麼用 |
| :--- | :--- |
| **🐢 變速不變調** | 支援 **0.1x ~ 4.0x** 慢速拆解樂句，按 `5` (0.5x)、`8` (0.8x)、`1` (1.0x) 秒切速度。 |
| **🔍 框選放大 (`Z`)** | 按 `Z` 在影片上框出左手／指板特寫，自動放大置中；再點一下畫面還原。 |
| **✂ 剪刀精簡譜面** | 點擊樂譜工具列 **✂**：五線+六線合譜自動隱藏五線譜；**純六線譜自動標示行間與頁緣空白**（不硬湊五線譜），一鍵「精簡」讓每行緊密排滿！ |
| **✏️ 樂譜標註 & 匯出** | 內建 **文字 (`T`)、方框 (`R`)、線條 (`L`)、弧線 (`A`)**，畫完可一鍵「匯出 PDF」保存筆記。 |
| **🥁 內建節拍器** | 樂譜左側內建 **30–244 BPM** 高精度節拍器（`Enter` 開關、`←/→` 調速），不佔空間可收合。 |
| **📱 平板觸控友善** | 支援 iPad 波形解析、PDF 雙指縮放、波形區單指上下滑縮放寬度、中線握把拖曳調比例。 |

---

### ⌨️ 最常用的 10 個快捷鍵

| 按鍵 | 功能 |
| :--- | :--- |
| **`Space`** | 播放 / 暫停（在樂譜視窗也有效） |
| **`A` / `B`** | 切換「選取模式」/「分割模式」 |
| **`雙擊片段`** | 快速命名並建立練習區間 |
| **`Shift + 點擊區間`** | 多段依序循環播放（出現 `[1]` `[2]` 標記） |
| **`Esc` / 點譜面空白** | 取消循環選取並停止播放 |
| **`5` / `8` / `1`** | 切換慢速 `0.5x` / `0.8x` / 原速 `1.0x` |
| **`Z`** | 框選放大影片局部細節 |
| **`←` / `→`** | 切換上一段 / 下一段區間 |
| **`Ctrl/Cmd + Z / Y`** | 復原 / 重做 |
| **`Ctrl/Cmd + S`** | 快速儲存 `.json` 專案檔 |

<details>
<summary>📌 展開完整進階快捷鍵（剪輯、標註、節拍器）</summary>

#### 主播放器進階鍵
| 按鍵 | 功能 |
| :--- | :--- |
| **`R` / `` ` ``** | 將框選範圍或選取片段建立為區間 |
| **`M`** | 合併多個已選取片段 |
| **`[` / `]`** | 全選播放頭以左 / 以右的所有片段 |
| **`Del` / `Backspace`** | 刪除選取的片段 |
| **`Ctrl/Cmd + ← / →`** | 左右調整區間按鈕順序 |
| **`Enter`** | 時間軸一鍵填滿螢幕 |
| **`Ctrl/Cmd + 滾輪`** | 縮放時間軸（或於平板在波形區單指上下滑） |
| **`+` / `-`、`2` `3` `4`** | 微調速度 (±0.1x) / 切換 2x, 3x, 4x |
| **`Ctrl/Cmd + L`** | 快速匯入檔案 |

#### 樂譜編輯視窗進階鍵
| 按鍵 | 功能 |
| :--- | :--- |
| **`Enter`** | 節拍器 開始 / 暫停 |
| **`←` / `→`** | 調整節拍器 BPM (±5)；選取標註時為微調位置 |
| **`T` / `R` / `L` / `A`** | 切換 文字 / 方框 / 線條 / 弧線 工具 |
| **`Ctrl/Cmd + 拖曳標註`** | 快速複製並移動標註 |
| **`Ctrl/Cmd + C / V`** | 複製 / 貼上標註 |
| **`Ctrl/Cmd + B / I / U`** | 文字標註 粗體 / 斜體 / 底線 |
| **`方向鍵`（+ `Shift` 加速）** | 微調選取標註位置 |
| **`Del` / `Backspace`** | 刪除選取的標註 |
| **`Ctrl/Cmd + 滾輪`** | 縮放 PDF 譜面 |

</details>

</details>

<br>

<details>
<summary><h2 style="display: inline-block; cursor: pointer;">🇺🇸 English — 3-Minute Quick Start</h2></summary>

### 🧭 4-Step Workflow

```mermaid
flowchart LR
    A["📂 1. Drop Files<br/>Video / PDF / JSON"] --> B["✂️ 2. Mark Sections<br/>Double-click clips"]
    B --> C["📄 3. Pin to Score<br/>Drag buttons onto PDF"]
    C --> D["🔁 4. Loop & Save<br/>Slow down & practice"]
```

### 📖 Quick Start

1. **Drop Your Files**: Drag your **video**, **PDF sheet music**, and/or `.json` project file straight into the browser (recommended video: **< 30 min, < 500 MB**).
2. **Create Practice Regions**: Press **`B`** to split clips on the waveform, then switch to **`A`** and **double-click** any clip to name it (purple buttons appear below).
3. **Sync with PDF Sheet Music**: Click the **📄 Sheet Music** icon to open split-screen mode, then **drag** purple region buttons directly onto measures on the PDF to create interactive anchors.
4. **Loop & Save**:
   - **Single Loop**: Click any region button or PDF anchor to sync and loop immediately.
   - **Multi-Section Loop**: Hold **`Shift`** (or enable Multi-Select) and click regions in order → press **`Space`** to loop them sequentially.
   - **Stop**: Press **`Esc`** or **click any blank area on the PDF** to clear loops and pause.
   - **Save**: Press **`Ctrl/Cmd + S`** to save your `.json` project.

### ✨ Key Features

| Feature | What it does |
| :--- | :--- |
| **🐢 Pitch-Preserved Speed** | **0.1x – 4.0x** speed control with instant presets (`5` = 0.5x, `8` = 0.8x, `1` = 1.0x). |
| **🔍 Video Crop & Zoom (`Z`)** | Press `Z` and drag a box over hands/fretboard to zoom in; click again to reset. |
| **✂ Smart Score Compactor** | Click **✂** in the sheet toolbar: auto-hides 5-line staves on combined scores, or **marks only blank gaps on pure 6-line TABs** to save vertical space cleanly. |
| **✏️ Score Annotations & PDF Export** | Add **Text (`T`), Box (`R`), Line (`L`), Arc (`A`)** and export an annotated PDF. |
| **🥁 Built-in Metronome** | **30–244 BPM** Web Worker metronome docked in the sheet view (`Enter` to toggle). |
| **📱 iPad & Touch Ready** | iOS waveform decoding, PDF pinch-to-zoom, swipe-to-zoom waveform, draggable split handle. |

### ⌨️ Essential Hotkeys

| Key | Action |
| :--- | :--- |
| **`Space`** | Play / Pause (works in both player and score view) |
| **`A` / `B`** | Select Mode / Split Mode |
| **`Double-Click Clip`** | Name and create a practice region |
| **`Shift + Click Regions`** | Queue multiple regions for sequential looping |
| **`Esc` / Click Blank PDF** | Clear loop selection and pause |
| **`5` / `8` / `1`** | Speed presets (`0.5x` / `0.8x` / `1.0x`) |
| **`Z`** | Toggle video Crop & Zoom |
| **`←` / `→`** | Previous / Next region |
| **`Ctrl/Cmd + Z / Y`** | Undo / Redo |
| **`Ctrl/Cmd + S`** | Save `.json` project |

</details>

