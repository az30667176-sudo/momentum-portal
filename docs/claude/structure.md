# Momentum Portal — 目錄結構

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## 目錄結構

```
all-weather-usStock-portal/
├── CLAUDE.md                    # 本文件
├── fix_universe.py              # 一次性修正腳本（已執行完畢）
├── create_tables.py             # 一次性建表腳本（已執行完畢）
├── migrate_stock_returns.py     # 一次性 DDL：加 ret_6m/ret_12m（已執行完畢）
└── momentum-portal/
    ├── .env                     # SUPABASE_URL, SUPABASE_SERVICE_KEY（不 commit）
    ├── requirements.txt
    ├── venv/                    # Python 虛擬環境
    ├── .github/
    │   └── workflows/
    │       └── pipeline.yml     # 每日 UTC 21:30（美東 17:30）自動執行
    ├── pipeline/
    │   ├── __init__.py
    │   ├── universe.py          # 抓 Wikipedia S&P 1500 成分股
    │   ├── fetcher.py           # yfinance 批次下載價格（含個別 retry 補抓機制）
    │   ├── calculator.py        # 計算報酬、動能分數、排名
    │   ├── volume.py            # OBV Trend、RVol、Vol Momentum、PV Divergence
    │   ├── writer.py            # Supabase upsert（帶 retry 和 sanitize）
    │   └── main.py              # Pipeline 主程式
    ├── migrate_presets.py       # 一次性 DDL：建立 backtest_presets 表（已執行完畢）
    ├── scripts/                 # 週報/產業分享圖表產生流程（手動執行）
    │   ├── fetch_weekly_rotation.py  # 從 Supabase 拉最近 ~20 天 daily_sub_returns + universe → scripts/rot.json
    │   ├── analyze_rotation.py       # 讀 rot.json，輸出板塊/排名/廣度文字摘要
    │   ├── make_charts.py            # 產生 6 張週報 PNG 圖表 → scripts/charts/*.png
    │   ├── make_sector_charts.py     # 產生產業分享靜態 PNG → frontend/public/research/sector/<slug>/
    │   └── charts/              # 週報圖表暫存（複製到 frontend/public/weekly/<date>/ 後即可刪）
    └── frontend/
        ├── .env.local           # SUPABASE_URL, SUPABASE_SERVICE_KEY（不 commit）
        ├── package.json
        ├── next.config.js       # typescript.ignoreBuildErrors: true
        ├── postcss.config.js    # Tailwind/autoprefixer（Vercel 必要）
        ├── tailwind.config.ts
        ├── app/
        │   ├── layout.tsx       # 全域 layout，掛 NavBar
        │   ├── page.tsx         # /「產業總覽」→ Heatmap（revalidate = 0）
        │   ├── stocks/page.tsx  # /stocks「個股排名」→ StockRanking（revalidate = 0）
        │   ├── backtest/page.tsx # /backtest「回測專區」→ BacktestEngine
        │   ├── research/        # /research「研究分享」
        │   │   ├── layout.tsx           # 共用標題 + ResearchSubNav
        │   │   ├── page.tsx             # redirect → /research/weekly
        │   │   ├── weekly/page.tsx      # 輪動週報列表（讀 content/research/weekly/*.json）
        │   │   ├── weekly/[slug]/page.tsx # 單期文章（force-static + generateStaticParams）
        │   │   ├── stock/page.tsx       # 個股想法 placeholder
        │   │   ├── sector/page.tsx      # 產業分享列表頁
        │   │   └── sector/[slug]/page.tsx # 產業分享詳情頁（force-static + generateStaticParams）
        │   ├── sub/[gicsCode]/page.tsx  # Sub-industry 詳頁 → SubDetail（revalidate = 0）
        │   └── api/
        │       ├── dry-scan/route.ts        # 回測：掃描符合條件的 sub
        │       ├── run-backtest/route.ts    # 回測：完整 backtest
        │       ├── run-robustness/route.ts  # 回測：穩健性測試
        │       ├── scan-signal/route.ts     # 即時訊號掃描（最近一個週五）
        │       └── presets/route.ts         # backtest preset GET/POST/DELETE
        ├── components/
        │   ├── NavBar.tsx       # 4 個 tab：產業總覽 / 個股排名 / 回測專區 / 研究分享
        │   ├── ResearchSubNav.tsx # /research 三個子分頁切換
        │   ├── ExhibitChart.tsx  # 互動式圖表（recharts hbar/scatter），點擊跳 /sub/ 或 /stock/
        │   ├── WeeklyMarkdown.tsx # JSON 內 **bold** / `code` 的迷你 inline renderer
        │   ├── StockHeatmap.tsx # ~1,500 格個股 heatmap（在 /stocks 的「依Sub-industry分類」tab 使用）
        │   ├── Heatmap.tsx      # 155 格 sub-industry heatmap（首頁使用）
        │   ├── StockRanking.tsx # 個股排名（依Sub-industry heatmap + 報酬排名表，可排序）
        │   ├── SubDetail.tsx    # 排名走勢、量化圖表、個股排名表
        │   ├── QuantPanel.tsx   # 16 個量化指標卡片
        │   └── BacktestEngine.tsx # 策略回測引擎 UI（含 Preset 管理 + 即時訊號 tab）
        ├── content/
        │   └── research/
        │       ├── weekly/
        │       │   ├── 2026-04-03.json  # 第 1 期「反彈裡的兩個錯位」
        │       │   └── 2026-04-10.json  # 第 2 期「停火行情的贏家與輸家」
        │       └── sector/
        │           └── heavy-electrical-equipment.json  # 重電產業分析
        ├── public/
        │   └── research/
        │       └── weekly/
        │           ├── 2026-04-03/      # 第 1 期的 6 張 PNG（01_*.png ~ 06_*.png）
        │           └── 2026-04-10/      # 第 2 期的 6 張 PNG
        └── lib/
            ├── types.ts         # TypeScript 型別定義（含 BacktestPreset, ScanSignalResult）
            ├── supabase.ts      # Server-side Supabase 查詢函式（分頁查詢）
            ├── research.ts      # research JSON 讀檔 helper（getAllIssues / getIssue / getAllSlugs）
            └── backtestEngine.ts # 回測 + 即時訊號的資料抓取與計算邏輯（Server-side）
```

---
