# Momentum Portal — 專案參考文件

> 本文件是核心：概述與技術棧。細節已拆到 `docs/claude/`(原文照搬，2026-12-08),需要時再讀。
> 最後更新：2026-04-11（互動式圖表 + 週報寫作規範）

---

## 專案概述

S&P 1500 × GICS Sub-industry 動能研究 Portal。
- **資料層**：Python pipeline，每日從 yfinance 抓資料，計算量化指標，寫入 Supabase
- **排程層**：GitHub Actions，美東時間每日盤後自動執行（UTC 21:30 週一到週五）
- **前端層**：Next.js 14 App Router，部署在 Vercel（公開可見，GitHub repo 私有）
- **功能（NavBar 4 個 tab）**：
  - `/`「產業總覽」：155 格 sub-industry heatmap
  - `/stocks`「個股排名」：依 Sub-industry heatmap + 報酬排名表（可按欄位排序）
  - `/backtest`「回測專區」：策略回測引擎（含篩選器、回測、即時訊號 / Preset 管理）
  - `/research`「研究分享」：3 個子分頁
    - `/research/weekly`「輪動週報」：列表 + 詳情頁，內容由 `content/research/weekly/*.json` 驅動
    - `/research/stock`「個股想法」：placeholder（敬請期待）
    - `/research/sector`「產業分享」：placeholder（敬請期待）
  - `/sub/[gicsCode]`：Sub-industry 詳頁（不在 NavBar，從 heatmap 點擊進入）

---

## 技術棧（已驗證版本）

### Python Pipeline
| 套件 | 版本 | 說明 |
|------|------|------|
| Python | 3.14.3 | Windows |
| yfinance | ≥0.2.50 | 股價下載 |
| pandas | ≥2.2.0 | 資料處理 |
| numpy | ≥2.0.0 | 數值計算 |
| supabase | ==2.9.1 | **必須固定** 2.9.1，較新版拉入 pyiceberg 需要 C++ 編譯器 |
| python-dotenv | ≥1.0.0 | 環境變數 |
| requests | ≥2.31.0 | Wikipedia 爬取 |
| scipy | ≥1.13.0 | 統計計算 |
| html5lib | ≥1.1 | Wikipedia HTML 解析 |
| psycopg[binary] | ≥3.1 | 直連 PostgreSQL（DDL 用，不在 requirements.txt）|
| matplotlib | ≥3.10 | 週報圖表（`scripts/make_charts.py`，不在 requirements.txt）|

### Frontend
| 套件 | 版本 |
|------|------|
| Next.js | 14.2.5 |
| React | ^18 |
| TypeScript | ^5 |
| Tailwind CSS | ^3.4 |
| @supabase/supabase-js | ^2.45 |
| recharts | ^2.12 |

---


## 什麼時候讀哪份文件

| 要做的事 | 先讀 |
|---|---|
| 「跑這週的週報」、寫週報 | `docs/claude/troubleshooting.md` 的「出新一期週報」SOP + `docs/claude/research.md` 的週報寫作規範與 6 張 Exhibit 槽位 |
| 寫產業分享、日報、改 /research 頁面 | `docs/claude/research.md` |
| 跑或改 pipeline、回填、GitHub Actions 排程 | `docs/claude/pipeline.md` |
| 查或改 Supabase 資料表、寫查詢 | `docs/claude/database.md` |
| 改前端頁面、回測引擎、Preset | `docs/claude/frontend.md` |
| 找檔案在哪 | `docs/claude/structure.md` |
| 出錯、建置失敗、資料不完整 | `docs/claude/troubleshooting.md`(19 個已知問題 + 常見問題) |

## 一定要記得的

- Supabase 查詢超過 1,000 筆一律用 `.range()` 分頁，`.limit()` 會被 server 端上限蓋掉(細節見 `database.md`、`frontend.md`)。
- `supabase` Python 套件固定 2.9.1(見上方技術棧)。
- 改完前端先 `npm run build` 確認建置無誤再推(Vercel 會擋)。
- 日常執行：`python pipeline/main.py`;強制重跑 `set FORCE_RERUN=true && python pipeline/main.py`;前端 `cd frontend && npm run dev`。
