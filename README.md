<div align="center">
  <img src="playerdemo.gif" alt="OLDMAN'S Player Demo" width="800px">
  <img src="02.png" alt="OLDMAN'S Player Demo" width="800px">
</div>

# OLDMAN'S Instrument Practice Player (老人的樂器練習播放器)

<br>

<details open>
<summary><h2 style="display: inline-block; cursor: pointer;">🇹🇼 繁體中文 (點擊收合 / 展開)</h2></summary>

「老人的播放器」是一款專為樂器演奏與歌唱學習者打造的輕量化、免安裝、全本地運作網頁版練習工具。

本專案源於練習複雜樂曲（如指彈吉他、鋼琴等）時的真實痛點：傳統影音平台難以精準反覆練習幾秒鐘的樂句、無法在畫面上局部放大手型細節，更難以將影片段落與 PDF 樂譜、節拍器整合在同一個工作流程中。本工具直接在瀏覽器中提供非線性剪輯 (NLE) 時間軸、雙向同步 PDF 互動樂譜、樂譜標註繪圖與高精度節拍器，一次解決所有練琴需求。

## 🚀 Live Demo

[### 👉 點我開始使用 ###](https://eledgetw.github.io/OLDMAN_PLAYER/)

## 📖 快速上手 (Quick Start)

1. **一次拖曳匯入所有檔案**：點擊「匯入」或直接將練習影片、PDF 樂譜、既有的 `.json` 專案檔拖曳至瀏覽器視窗即可載入。
2. **建立練習區段**：在時間軸的影片片段上**雙擊滑鼠左鍵**，或於選取模式下使用 `Shift + 點擊` 兩點框選後點擊「定義區間」（或按 `R`），即可命名並於下方產生區間按鈕。
3. **開啟樂譜並建立雙向錨點**：點擊頂部的「樂譜」圖示即預設以左右分割畫面開啟樂譜區（中線附平板手指拉動點可拖曳調整比例，雙擊重設 50/50，亦可一鍵彈出為獨立分頁）；載入 PDF 後，將右側列表的區間按鈕直接**拖曳**至樂譜對應小節，即可建立互動錨點。
4. **單段循環與多段依序 Loop 練習**：
   - **單點任意區間按鈕／錨點**：播放器與譜面同步跳轉至該段落並立即循環播放（未設定譜面錨點的區段則維持播放不跳轉）。
   - **按住 `Shift` 或開啟「多選」按鈕依序點擊多個區間**：按鈕與譜面錨點會變為**藍色並標示序號 (`[1]`, `[2]`...)**，譜面與播放器同步定位但不自動開始播放；可自由捲動譜面後再繼續加選，按空白鍵即依序無縫循環播放所有選中區段。
   - **一鍵取消循環與多選**：隨時按 `Esc`，或直接**點擊 PDF 譜面任何空白處／非區間錨點的任何其他物件**，皆會自動取消已選取區間與「多選」按鈕狀態，並於播放中自動停止播放（單指捲動與雙指縮放譜面不會誤觸取消）。
5. **隨時存檔與匯出**：按 `Ctrl/Cmd + S` 可直接覆蓋儲存 `.json` 專案檔（完整保留剪輯片段、區間、我的最愛、樂譜錨點與所有標註）；在樂譜視窗中亦可點擊「匯出 PDF」將所有筆記與標註合成為新 PDF。

## 🌟 核心功能總覽

### 🎬 影片播放與畫面輔助
- **變速不變調**：支援 **0.1x 至 4.0x** 連續微調與常用倍速預設（`0.5x`、`0.8x`、`1.0x`、`2.0x`、`3.0x`），變速與播放狀態皆有大字體 Toast 提示。
- **框選局部放大 (`Z`)**：點擊右側框選放大按鈕或按 `Z`，在影片上框選任意區域（如指板、手型細節），自動等比例放大並置中顯示；再次點擊畫面即可復原。
- **右側懸浮控制列**：快速切換上一段／下一段區間、將當前區間加入或取消「我的最愛」（`★` 金色外發光標記）、開啟樂譜視窗。
- **雙語介面**：右上角一鍵切換繁體中文與英文介面。

### 🎞️ 非線性時間軸 (NLE) 與音訊波形
- **高解析度視覺波形**：本地解析最高 **15,000 個音訊採樣點**並搭配峰值顏色漸變（藍→橘→紅），直覺判讀強拍與節奏；內建 **iOS / iPad 專屬 FFmpeg.wasm 解析引擎**，在行動裝置上也能順暢產生波形。
- **虛擬播放引擎**：播放中以硬體進度驅動虛擬時間，減少 iPad 掉幀與卡頓；時間軸空白處自動黑屏靜音；主視窗退居背景（專心看譜）時由 `timeupdate` 自動接手維持循環不斷線。
- **剪輯與軌道管理**：支援選取模式 (`A`) 與分割模式 (`B`)、物理防撞拖曳（防止片段重疊）、多選片段無縫**合併 (`M`)**、左右全選 (`[` / `]`) 與刪除片段。
- **自由縮放與即時預覽**：支援 `1x`–`10x` 縮放、`Ctrl/Cmd + 滾輪` 縮放、`Enter` 一鍵填滿螢幕、滑鼠滑過時間軸即時預覽畫面，並可上下拖曳分隔線調整編輯區高度。在平板／觸控裝置上，於波形視窗**單指上滑放大、下滑縮小**波形寬度（自動鎖定手指位置不跑位），左右滑動則維持原本水平捲動。

### 🔁 自定義區間與多段依序 Loop 播放
- **區間管理與階層辨識**：支援拖曳排序與 `Ctrl/Cmd + ←/→` 調整順序；被包含在大區間內的子區間會自動以黃色顯示；我的最愛以金色發光邊框突顯。
- **跨裝置雙向同步跳轉**：點擊播放器按鈕、時間軸片段、譜面側邊欄或 PDF 錨點，皆會同步定位影片與樂譜位置。
- **多段依序循環 (`Shift + 點擊` / 「多選」按鈕)**：支援按點擊順序將多個區間串接成循環播放佇列，於播放器、譜面側邊欄與 PDF 錨點同步以藍色與 `[1]`、`[2]` 序號標示；連續區間銜接採低開銷無縫切換以減少停頓；按 `Esc` 或點擊 PDF 譜面空白處／非區間物件即可一鍵取消選取與「多選」按鈕並停止播放。

### 📄 智慧 PDF 樂譜編輯與標註系統
- **左右分割與獨立分頁彈性切換**：預設以左右分割畫面內嵌顯示，中線設有**平板手指專用拉動握把點**，方便觸控拖曳調整兩側畫面比例（雙擊／雙點重設 50/50），亦可一鍵彈出為獨立分頁／視窗（雙螢幕用）。支援側邊欄收合／展開、滑鼠滾輪與平板雙指縮放 (Pinch-to-zoom)、「置中」自動適應寬度，以及底部**即時頁數與閱讀百分比進度條**。
- **跨視窗播放連動與譜面一鍵停播**：譜面頂部內建大型播放／暫停按鈕與常用倍速切換鍵（`0.3X`、`0.5X`、`0.8X`、`1.0X`），無須切回主視窗即可操作影片。當已選取循環區間或多選反藍區塊時（無論是否在播放中），點擊 PDF 譜面任何空白處或非區間錨點的其他物件（文字、方框、線條、弧線、隱藏帶等），即自動取消選取區間與「多選」按鈕並停止播放。
- **跨區多選模式**：點擊側邊欄「跨區」按鈕，可一次勾選多個區間並以涵蓋起訖點建立連續大範圍循環。
- **四大樂譜標註工具**（皆附可拖曳浮動屬性面板）：
  - **文字 (`T`)**：自訂文字／邊框色、背景色、邊框粗細與樣式、字體大小（10–72px）、粗體／斜體／底線（`Ctrl/Cmd + B/I/U`）、對齊方式與橫向／直向書寫。
  - **方框 (`R`)**：支援拖曳繪製、遮罩或重點框選、邊框色（含無外框）、背景色、線條粗細與樣式、直角／圓角切換與右下角縮放手把。
  - **線條 (`L`)**：支援拖曳繪製（按住 `Shift` 鎖定水平／垂直）、兩端點自由拖曳與樣式調整。
  - **弧線 (`A`)**：二次貝茲曲線（適合繪製圓滑線／連音線），支援起點、終點與中間弧度控制點調整。
- **直覺編輯與 PDF 匯出**：支援 `Ctrl/Cmd + 拖曳` 快速複製標註、`Ctrl/Cmd + C / V` 複製貼上、方向鍵微調位置（按住 `Shift` 加速）、全域 `Undo / Redo`，並可點擊**「匯出 PDF」**將原始樂譜與所有標註合成輸出為 `*_annotated.pdf`。

### 🥁 內建高精度節拍器
- 整合於樂譜視窗左側，採用 **Web Audio API + Web Worker** 獨立排程，確保節拍穩定不飄移。
- 支援 **30–244 BPM** 調整、可上下拖曳定位並收合為左下角小圖示，不遮擋樂譜內容。

### 💾 專案存取與復原系統
- 支援 **File System Access API**，透過「匯入」開啟的 `.json` 檔案可直接按 `Ctrl/Cmd + S` 原地覆蓋存檔（不支援的瀏覽器自動回退下載）。
- 完整全域 **Undo / Redo**（`Ctrl/Cmd + Z / Y`），涵蓋時間軸剪輯、區間變更與樂譜標註操作。

## 🛠 影片規格建議

由於播放器需在本地解碼音訊以繪製高解析度波形，效能取決於裝置記憶體：

- **建議長度**：30 分鐘以內。
- **建議大小**：500MB 以內。

## ⌨️ 快捷鍵一覽

### 主播放器視窗
| 按鍵 | 功能 |
| :--- | :--- |
| **Space (空白鍵)** | 播放 / 暫停 |
| **A / B** | 切換 **選取模式 (A)** / **分割模式 (B)** |
| **Z** | 開啟 / 關閉 **框選放大模式** |
| **R** | 將目前框選範圍建立為自定義區間 |
| **\` (倒引號)** | 針對目前選取片段快速定義區間 |
| **雙擊片段** | 快速框選該片段並彈出命名視窗 |
| **Shift + 點擊區間按鈕 / 片段** | 加入多段依序 Loop 序列（變藍、同步跳轉但不自動播放） |
| **Shift + 點擊時間軸背景** | 兩點框選循環範圍並選取範圍內片段 |
| **Esc** | 取消所有已選取的區間按鈕與多段 Loop 序列 |
| **M** | 合併多個已選取的時間軸片段 |
| **[ / ]** | 全選播放頭以左 / 以右的所有片段 |
| **Del / Backspace** | 刪除選取的時間軸片段 |
| **方向鍵 ← / →** | 在已定義的區間標籤間快速切換 |
| **Ctrl/Cmd + ← / →** | 左右調整當前區間標籤的排序順序 |
| **Enter** | 時間軸一鍵填滿（適應螢幕） |
| **Ctrl/Cmd + 滾輪** | 縮放時間軸（滑鼠位於時間軸區域時） |
| **平板單指上下滑波形** | 上滑放大、下滑縮小音訊波形寬度（左右滑維持水平捲動） |
| **拖曳分割中線握把點** | 左右調整影片與樂譜分割畫面寬度（雙擊／雙點重設 50/50） |
| **+ / -** | 微調播放速度（±0.1x） |
| **1, 2, 3, 4** | 常用倍速切換（1.0x, 2.0x, 3.0x, 4.0x） |
| **5, 8** | 慢速預設（0.5x, 0.8x） |
| **Ctrl/Cmd + Z / Y** | 復原 (Undo) / 重做 (Redo)（亦支援 `Ctrl/Cmd + Shift + Z`） |
| **Ctrl/Cmd + S / L** | 快速存檔 (匯出 JSON) / 快速載入 (匯入檔案) |

### 樂譜編輯視窗
| 按鍵 | 功能 |
| :--- | :--- |
| **Space (空白鍵)** | 連動控制主畫面播放 / 暫停 |
| **Enter** | 節拍器 開始 / 暫停 |
| **方向鍵 ← / →** | 節拍器速度調整（±5 BPM）；若有選取標註則為微調位置 |
| **方向鍵 ↑ / ↓ / ← / →** | 微調已選取標註位置（按住 `Shift` 增大移動幅度） |
| **T / R / L / A** | 切換 **文字 (T)** / **方框 (R)** / **線條 (L)** / **弧線 (A)** 工具 |
| **Shift + 點擊區間 / 錨點** | 加入多段依序 Loop 序列（變藍、同步跳轉但不自動播放） |
| **Esc** | 取消所有已選取的區間按鈕與多段 Loop 序列 |
| **點擊譜面空白處 / 非區間物件** | 取消已選取區間與「多選」按鈕狀態，並停止播放（若正在播放中） |
| **Ctrl/Cmd + B / I / U** | 切換文字標註 粗體 / 斜體 / 底線 |
| **Ctrl/Cmd + C / V** | 複製 / 貼上選取的文字或方框標註 |
| **Ctrl/Cmd + 拖曳標註** | 快速複製並拖曳標註（支援文字、方框、線條、弧線） |
| **Delete / Backspace** | 刪除目前選取的標註 |
| **Ctrl/Cmd + 滾輪** | 縮放 PDF 譜面 |
| **Ctrl/Cmd + Z / Y** | 復原 (Undo) / 重做 (Redo) |
| **Ctrl/Cmd + S** | 快速儲存專案 JSON |

</details>

<br>

<details>
<summary><h2 style="display: inline-block; cursor: pointer;">🇺🇸 English (Click to expand / collapse)</h2></summary>

OLDMAN'S Player is a lightweight, zero-install, 100% local browser-based video and sheet music practice tool designed for instrumentalists and vocalists.

Built to solve the everyday frustrations of practicing complex pieces (like fingerstyle guitar or piano), it replaces clunky video platforms with a non-linear editing (NLE) timeline, bi-directional PDF sheet music syncing, built-in score annotation tools, video region zooming, and a precision metronome—all in one browser workspace.

## 🚀 Live Demo

[### 👉 Click Here to Start ###](https://eledgetw.github.io/OLDMAN_PLAYER/)

## 📖 Quick Start Guide

1. **Drag & Drop All Files at Once**: Click **Import** or drag and drop your practice video, PDF sheet music, and `.json` project file directly into the browser window.
2. **Create Practice Regions**: **Double-click** any clip on the timeline—or use `Shift + Click` in Select Mode to mark a range and click **Define Region** (or press `R`)—to name and create a region button at the bottom.
3. **Sync PDF Sheet Music**: Click the **Sheet Music** icon to open the score in split-screen mode by default (with a tablet-friendly center grab handle to drag-resize the split width, double-click/double-tap to reset 50/50, or one-click pop-out into a standalone tab/window). Load your PDF and **drag** region buttons from the sidebar directly onto the corresponding measures to place interactive anchors.
4. **Single-Region & Multi-Region Sequential Looping**:
   - **Plain click** any region button or anchor to jump both the player and sheet music to that section and start looping immediately (if no sheet anchor is placed yet, playback continues without jumping).
   - **Hold `Shift` or toggle the Multi-Select button** and click multiple regions in order: selected buttons and sheet anchors turn **blue with sequence badges (`[1]`, `[2]`...)** and sync both views without auto-playing. Scroll freely to add more sections, then press **Space** to seamlessly loop through all selected blue regions in order.
   - **Instant Cancel & Stop**: Press **`Esc`** anytime, or **click/tap any blank area or non-region-anchor object on the PDF score** to automatically clear the selected loop region(s), turn off the Multi-Select button if active, and stop playback if currently playing (scrolling and two-finger pinch-zooming will not cancel playback).
5. **Save & Export**: Press `Ctrl/Cmd + S` to overwrite/save your `.json` project (preserving clips, regions, favorites, anchors, and all score annotations). Inside the sheet music window, click **Export PDF** to bake all annotations into a new PDF file.

## 🌟 Full Feature Breakdown

### 🎬 Video Playback & Visual Controls
- **Variable Speed (Pitch-Preserved)**: Adjust playback speed from **0.1x to 4.0x** via slider, quick presets (`0.5x`, `0.8x`, `1.0x`, `2.0x`, `3.0x`), or hotkeys with large on-screen toast feedback.
- **Crop & Zoom (`Z`)**: Click the zoom button or press `Z` to drag a selection box over any part of the video (e.g., fretboard or hand posture) to zoom and center it; click the video again to reset.
- **Floating Quick Controls**: Jump to previous/next region, toggle **Favorite (`★`)** on the active region (highlighted with a glowing amber border), and launch Sheet Music Mode.
- **Bilingual Interface**: Instant toggle between Traditional Chinese and English.

### 🎞️ Non-Linear Timeline (NLE) & Audio Waveform
- **High-Resolution Waveform**: Locally decodes up to **15,000 audio samples** with peak color gradients (blue → orange → red) for clear rhythm visualization, plus a dedicated **FFmpeg.wasm engine for iOS / iPad**.
- **Virtual Play Engine**: Hardware-driven virtual clock prevents stuttering on iPad, automatically mutes/blacks out empty timeline gaps, and hands off loop enforcement to `timeupdate` when the main player runs in the background while viewing sheet music.
- **Timeline Editing**: Select (`A`) and Split (`B`) modes, anti-collision clip dragging, seamless **Merge Clips (`M`)**, select-left/right (`[` / `]`), and clip deletion.
- **Zoom & Scrub Preview**: `1x`–`10x` zoom slider, `Ctrl/Cmd + Scroll` zooming, `Enter` to fit screen, hover scrub preview, and a draggable divider to resize the timeline height. On tablets/touchscreens, **swipe up/down with one finger on the waveform window** to zoom waveform width anchored under your finger (horizontal swipes keep normal scrolling).

### 🔁 Custom Regions & Multi-Region Sequential Loop
- **Region Organization**: Drag-and-drop reordering or `Ctrl/Cmd + ←/→`; nested sub-regions automatically display in yellow; favorites glow in amber.
- **Bi-Directional Sync**: Clicking regions from the bottom bar, timeline clips, score sidebar, or PDF anchors synchronizes both video playback and sheet music scroll position.
- **Sequential Multi-Region Loop (`Shift + Click` / Multi-Select Button)**: Queue multiple regions in custom order with blue highlights and `[1]`, `[2]` sequence indicators across the player, sidebar, and PDF anchors. Uses low-overhead switching for smooth transitions and works reliably even in background tabs. Press `Esc` or click/tap any blank area or non-region object on the PDF score to clear selections, deactivate Multi-Select, and stop playback.

### 📄 Smart PDF Sheet Music & Annotation Suite
- **Split-Screen & Standalone Tab Workspace**: Opens inline in split-screen mode by default with a **tablet-friendly centered grab handle** along the divider for effortless touch resizing (double-click/double-tap to reset 50/50), plus one-click pop-out into a standalone tab/window. Features a collapsible/resizable sidebar, `Ctrl/Cmd + Scroll` and two-finger pinch-to-zoom, auto-fit Center button, and a bottom **live page & percentage progress bar**.
- **Remote Video Controls & Tap-to-Stop on Score**: Large Play/Pause button and speed presets (`0.3X`, `0.5X`, `0.8X`, `1.0X`) built directly into the sheet music toolbar. Whenever a loop region or multi-select blue regions are active (playing or paused), clicking/tapping any blank PDF area or any non-region-anchor object (text, box, line, arc, hide band, etc.) automatically clears the selected region(s), turns off the Multi-Select button, and stops playback if playing.
- **Cross-Region Mode**: Select multiple regions in the sidebar to loop continuously from the earliest start to the latest end.
- **Four Score Annotation Tools** (with draggable floating property panels):
  - **Text (`T`)**: Stroke/text color, background fill, border width & style, font size (10–72px), Bold/Italic/Underline (`Ctrl/Cmd + B/I/U`), alignment, and horizontal/vertical writing direction.
  - **Box (`R`)**: Drag-to-draw boxes or masks with stroke (including borderless), fill, width, style, sharp/rounded corners, and corner resize handle.
  - **Line (`L`)**: Drag-to-draw lines (hold `Shift` to snap horizontally/vertically) with adjustable endpoints and stroke styles.
  - **Arc (`A`)**: Quadratic Bézier curves (ideal for slurs/ties) with draggable start, end, and curvature control points.
- **Editing & Annotated PDF Export**: Supports `Ctrl/Cmd + Drag` duplication, `Ctrl/Cmd + C / V` copy/paste, arrow-key nudging (`Shift` for larger steps), full Undo/Redo, and **Export PDF** (`jsPDF`) to save an `*_annotated.pdf` with all markings rendered in high resolution.

### 🥁 Built-in Precision Metronome
- Docked on the left of the sheet music window using **Web Audio API + Web Worker** scheduling for rock-solid timing.
- **30–244 BPM** vertical slider, `Enter` to start/stop, `← / →` for ±5 BPM steps, draggable vertical placement, and collapsible compact button mode.

### 💾 Project Persistence & History
- Uses the **File System Access API** so `Ctrl/Cmd + S` overwrites the opened `.json` file directly (with automatic download fallback on unsupported browsers).
- Full **Undo / Redo** (`Ctrl/Cmd + Z / Y`) across timeline edits, regions, and all sheet music annotations.

## 🛠 Recommended Video Specs

Because audio waveforms are decoded locally in your browser's memory:

- **Recommended Length**: Under 30 minutes.
- **Recommended File Size**: Under 500MB.

## ⌨️ Hotkeys

### Main Player Window
| Key | Action |
| :--- | :--- |
| **Space** | Play / Pause |
| **A / B** | Switch between **Select (A)** and **Split (B)** modes |
| **Z** | Toggle **Crop & Zoom** mode |
| **R** | Define Region from current loop selection |
| **\` (Backtick)** | Quickly define region from selected clip |
| **Double-Click Clip** | Select clip range and prompt to name a region |
| **Shift + Click Region / Clip** | Add to sequential Loop queue (turns blue, jumps views without auto-playing) |
| **Shift + Click Timeline BG** | Two-point range selection |
| **Esc** | Deselect all regions and clear multi-region Loop queue |
| **M** | Merge selected timeline clips |
| **[ / ]** | Select all clips to the Left / Right of the playhead |
| **Del / Backspace** | Delete selected timeline clips |
| **Arrow Left / Right** | Switch between defined region labels |
| **Ctrl/Cmd + Arrow Left / Right** | Reorder current region label left/right |
| **Enter** | Zoom timeline to fit screen |
| **Ctrl/Cmd + Scroll** | Zoom timeline (while hovering over timeline) |
| **Tablet Vertical Swipe on Waveform** | Swipe up to zoom in, swipe down to zoom out waveform width (horizontal swipe scrolls) |
| **Drag Split Divider Handle** | Resize split-screen video/sheet widths (double-click / double-tap to reset 50/50) |
| **+ / -** | Fine-tune playback speed (±0.1x) |
| **1, 2, 3, 4** | Speed presets (1.0x, 2.0x, 3.0x, 4.0x) |
| **5, 8** | Slow-motion presets (0.5x, 0.8x) |
| **Ctrl/Cmd + Z / Y** | Undo / Redo (`Ctrl/Cmd + Shift + Z` also supported) |
| **Ctrl/Cmd + S / L** | Quick Save (Export JSON) / Quick Load (Import files) |

### Sheet Music Window
| Key | Action |
| :--- | :--- |
| **Space** | Play / Pause main player video |
| **Enter** | Start / Stop Metronome |
| **Arrow Left / Right** | Adjust Metronome BPM (±5 BPM), or nudge selected annotation |
| **Arrow Keys** | Nudge selected annotation (hold `Shift` for larger steps) |
| **T / R / L / A** | Toggle **Text (T)** / **Box (R)** / **Line (L)** / **Arc (A)** tool |
| **Shift + Click Region / Anchor** | Add to sequential Loop queue (turns blue, jumps views without auto-playing) |
| **Esc** | Deselect all regions and clear multi-region Loop queue |
| **Click Blank PDF / Non-Region Object** | Clear selected loop region(s), deactivate Multi-Select button, and stop playback (if playing) |
| **Ctrl/Cmd + B / I / U** | Toggle Bold / Italic / Underline on selected text |
| **Ctrl/Cmd + C / V** | Copy / Paste selected text or box annotation |
| **Ctrl/Cmd + Drag Annotation** | Duplicate and drag annotation (Text, Box, Line, Arc) |
| **Delete / Backspace** | Delete selected annotation |
| **Ctrl/Cmd + Scroll** | Zoom PDF sheet music |
| **Ctrl/Cmd + Z / Y** | Undo / Redo |
| **Ctrl/Cmd + S** | Quick Save project JSON |

</details>

---

## 🧋 Support This Project

✨ 喜歡這個專案嗎？ / Love this project? ✨

如果這個工具節省了您的時間 ⏱️ 或對您的練習有所啟發 💡，
歡迎點擊下方圖示請我喝一杯珍珠奶茶！
If this tool saved you time or inspired your practice, consider buying me a boba!

[![Buy me a Boba](https://s3.ap-southeast-1.amazonaws.com/media.anyonelab.com/images/boba/boba-embed-icon.png)](https://eledgetw.bobaboba.me) [![Buy me a Boba](https://s3.ap-southeast-1.amazonaws.com/media.anyonelab.com/images/boba/boba-embed-icon.png)](https://eledgetw.bobaboba.me) [![Buy me a Boba](https://s3.ap-southeast-1.amazonaws.com/media.anyonelab.com/images/boba/boba-embed-icon.png)](https://eledgetw.bobaboba.me)

←←(點擊珍奶圖示支持作者 / Click the boba to support)