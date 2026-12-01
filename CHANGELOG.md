# 修改紀錄

## 2026-12-01

### 期中報告簡報製作規範
- **新增 `midterm/presentation-guide.html`**：12 個單元上完後的個人專題報告規範，每人約 30 分鐘。
  - 時間分配建議：專案報告約 5 分鐘、UI 設計約 20 分鐘、總結約 5 分鐘
  - Part A 專案報告：封面、專題目的（點子發想、功能思考、流程與架構、Wireframe 四個區塊先以 `hidden` 隱藏，移除屬性即可恢復）
  - Part B UI 設計：設計系統、主要頁面、次頁與狀態頁、響應式設計、設計原則檢查、實際操作展示
  - Part C 總結：AI 協作紀錄、未來目標與下一步
  - 製作格式：簡報工具不限，可繳交雲端連結（Canva、Google Slides、Figma Slides、GitHub Pages）或 PDF
- **`index.html`**：Claude Skills 區塊新增「期中報告簡報製作規範」卡片。

### Unit 10：主要頁面 UI 設計實作（含 AI 輔助）
- **簡報 `Unit_10/slides.html`**：取代原本的空白版本，共 29 張，沿用 Unit 09 版型。
  - Part 1 從線框稿到高保真：保真度光譜、高保真升級五步驟（可切換 Wireframe / High-Fidelity 的示範）、視覺層級與瞇眼測試、常見地雷
  - Part 2 核心頁面設計：首頁、列表頁、表單頁的任務，卡片結構，真實內容壓力測試（可切換三種資料狀態）
  - Part 3 AI 輔助設計：AI 與設計者分工，介面文案、假資料、視覺風格與圖片、設計審查四組可複製的提示詞，常見地雷
  - Part 4 設計資源與工作流程：UI Kit 選用、單頁 2 小時時間配置、設計說明寫法、互評檢核表（五項指標，滿分 100）、改造練習（SaaS 專案卡片問題診斷與重構驗收規格）、交件前檢查表
  - 本堂小結、練習 10 作業說明與資源連結（Unit 09 範本、uiux-check Skill、Unit 02 提示詞）
- 第 12 張壓力測試：加長示範標題讓截斷效果可見，每張卡片底部加上「沒處理／處理後」的差異說明。
- 手機寬度（768px 以下）時，左右兩欄的示範版面改為上下排列。

### Unit 11：次頁、狀態頁與細節優化（案例展示）
- **簡報 `Unit_11/slides.html`**：取代原本的空白版本，共 27 張，沿用 Unit 10 版型。
  - Part 1 次頁設計：從 User Flow 找出待補頁面、細節頁結構、表單與結帳頁、常見地雷
  - Part 2 介面狀態：五種介面狀態（可切換的「我的報名」示範）、空狀態三種情境、依等待時間選擇載入方式、錯誤訊息寫法、狀態文案提示詞、常見地雷
  - Part 3 細節優化與案例：微互動（可點擊的收藏與報名示範）、精修前後對照、狀態設計與次頁流程各三個案例
  - Part 4 原型與小測試：Figma Prototype 常用設定、測試步驟與腳本範本、測試紀錄與筆記示範
  - 交件前檢查表、本堂小結、練習 11 與 12 作業說明
- **`Unit_11/README.md`、`index.html`**：單元目標與簡介加入 Prototype 與小型易用性測試。

### 待確認
- Unit 10 第 16 張提到的 Figma 插件名稱（JSON to Figma、Google Sheets Sync）尚未查證。
- Unit 11 第 22 張的 Figma 用語（`On tap` / `On click`、`Change to`、`After delay`、Scroll behavior `Fixed`）尚未對照實際介面。
- Unit 11 第 19、20 張的產品案例描述（Chrome 離線頁、Airbnb 預訂列、Duolingo 完成頁等）尚未對照實際畫面。

## 2026-11-24

### Repo 設定
- 新增 `.gitignore`，忽略 `.agents/`、`.vscode/`、`AGENTS.md`。（`1a9d969`）
- 遠端網址改為新的 repo 名稱：`https://github.com/sexfat/2026UIUX-Class-tibame.git`（只改本機 git 設定，沒有 commit）。

### Unit 09：元件、樣式與設計系統概念
- **簡報 `Unit_09/slides.html`**：取代原本的空白版本，共 23 張，沿用 Unit 08 版型。（`fa48fdf`、`00e9a58`）
  - Part 1 樣式與設計權杖：Design Tokens、Primitive 與 Semantic 兩層命名（含可切換 Light / Dark 的示範卡片）、Figma Styles 與 Variables 比較、常見地雷
  - Part 2 元件與原子設計：五層架構、母元件與實例的繼承與覆寫、常見地雷
  - Part 3 變體與屬性控制：按鈕狀態矩陣、四種元件屬性、變體爆炸（48 → 24 ＋ Boolean）
  - Part 4 設計系統與交付：三大支柱、Auto Layout 與 CSS Flexbox / Tailwind 對照、Do / Don't 說明文件、常見地雷
  - 第 22 張本堂小結、第 23 張「範本與資源」（Figma 範本檔案與說明頁兩張連結卡片）
  - 課堂實作（「按鈕與表單元件系統化改造」60 分鐘）依需求暫不放入
- **Figma 範本插件 `Unit_09/figma-template/`**：（`fa48fdf`、`19599ae`）
  - `plugin/`（`manifest.json`、`code.js`）與 `unit09-design-system-plugin.zip`：在新的 Figma 檔案執行一次，建立 106 個 Variables（Primitive ＋ Semantic Light / Dark）、13 個文字樣式、陰影與 Focus 效果、漸層，以及 Foundations、Components（Icon、Button 45 個變體、Input Field、Badge、Booking Card）、Preview 頁面
  - `tokens/*.tokens.json`（W3C Design Tokens 格式）與 `tokens.css`：和插件同一份資料產生
  - 修正：component set 高度被固定為 100px；Booking Card 的 Badge 標籤改為「待補資料」；Button 改為每列 5 個 State 的表格排列
- **範本說明頁 `Unit_09/figma-template.html`**：範本內容與元件屬性表、直接複製 Figma 檔案的步驟、插件匯入步驟、匯入後確認清單、Token 檔案下載（附下載按鈕）。（`fa48fdf`、`ce63a72`）
- **Figma 範本檔案**：https://www.figma.com/design/J6gMn8zPlpR6gX62ZQMnRK（建在 Ateam 團隊；需將分享權限設為 Anyone with the link → can view，學生才能開啟並 Duplicate）

### Claude Skill：uiux-check
- 新增 `skills/uiux-check/`：依 Unit 06 十大易用性原則、Unit 07 完形心理學與 Laws of UX、Unit 08 介面視覺基礎審查 UI/UX，輸出依嚴重度排序的問題清單與修正建議。（`19599ae`）
  - `references/`：三個單元的規則與檢查問題
  - `scripts/contrast.py`：WCAG 對比度計算
  - `scripts/css_audit.py`：掃描 CSS 的間距、字級、行高、圓角與寫死色碼
- 新增 `skills/README.md`（Skill 結構說明、Claude Code 與網頁版安裝方式、使用範例）與 `skills/uiux-check.zip`。
- 同一份 Skill 也安裝在本機 `~/.claude/skills/uiux-check`。

### 主頁與 README
- `Unit_09/README.md`：單元目標與課程介紹依新簡報改寫（Tokens、原子設計、變體與屬性、設計系統交付、Figma 範本）。
- `index.html`：Unit 09 卡片加上「Figma 範本」按鈕；新增「Claude Skills」區塊與 uiux-check 卡片（安裝說明、下載 zip）。（`fa48fdf`、`00e9a58`）
- `README.md`：Unit 09 加上 Figma 範本連結；新增「Claude Skills」表格。（`fa48fdf`、`19599ae`）

### 待確認
- Figma 範本檔案的分享權限。
- 修正後的插件尚未在 Figma 桌面版實際執行過（已用模擬環境測試）。
- `skills/README.md` 中的 `npx degit` 指令與 Claude 網頁版上傳 Skill 的選單名稱尚未實測。
