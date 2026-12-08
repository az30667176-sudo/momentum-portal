# Momentum Portal — 前端與回測引擎

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## 前端架構

### 環境變數
`frontend/.env.local`：
```
SUPABASE_URL=https://vxhupgvaynfnsvoexlqj.supabase.co
SUPABASE_SERVICE_KEY=<service_role_key>
```

### 本機開發
```bash
cd momentum-portal/frontend
npm install
npm run dev          # http://localhost:3000
npm run build        # 確認建置無誤
```

### 頁面路由
| 路徑 | NavBar Tab | 說明 |
|------|------|------|
| `/` | 產業總覽 | Heatmap 首頁，155 格 sub-industry sector view |
| `/stocks` | 個股排名 | StockRanking：依 Sub-industry heatmap + 報酬排名表（可點欄位排序）|
| `/backtest` | 回測專區 | BacktestEngine：篩選器 + 回測 + 即時訊號 + Preset 管理 |
| `/research` | 研究分享 | redirect → `/research/weekly` |
| `/research/weekly` | 研究分享 ▸ 輪動週報 | 列表頁，讀 `content/research/weekly/*.json` |
| `/research/weekly/[slug]` | 研究分享 ▸ 輪動週報 | 詳情頁，`generateStaticParams` 預渲染所有期數 |
| `/research/stock` | 研究分享 ▸ 個股想法 | placeholder |
| `/research/sector` | 研究分享 ▸ 產業分享 | 列表頁，讀 `content/research/sector/*.json` |
| `/research/sector/[slug]` | 研究分享 ▸ 產業分享 | 詳情頁，`force-static` + `generateStaticParams` |
| `/sub/[gicsCode]` | （子頁）| Sub-industry 詳頁：走勢圖、量化指標、個股排名表 |
| `/stock/[ticker]` | （子頁）| 個股詳頁：K 線圖 + 副指標、報酬摘要、RVol（從 `/sub/` 點入）|

### StockHeatmap 時間窗口
`1D / 1W / 1M / 3M / 6M / 1Y`（已移除「動能」窗口）
每格 tile 顯示：報酬值 + ticker + Mom Score（`M:NN`）

### StockRanking 排名表
- 只有兩個 tab：**依 Sub-industry 分類**（含 StockHeatmap）、**報酬排名**
- 欄位：1W / 1M / 3M / 6M / 1Y / Mom Score，點欄位標題可切換升降排序
- Mom Score 顯示策略：優先用 stock-level `mom_score`，null 時 fallback 到同 sub-industry 的 `mom_score`

### Supabase 查詢注意事項
PostgREST 預設 server-side 1,000-row 上限，`.limit()` 在 client 端設定會被覆蓋。
凡是查詢超過 1,000 筆的資料表，一律使用 `.range()` 分頁：
```typescript
const [page1, page2] = await Promise.all([
  supabase.from('table').select('...').range(0, 999),
  supabase.from('table').select('...').range(1000, 1999),
])
const data = [...(page1.data ?? []), ...(page2.data ?? [])]
```
目前 `stock_universe`（~1,506 rows）和 `daily_stock_returns`（~1,500 rows/天）均已套用此模式。

### ISR 快取
目前所有頁面設定 `export const revalidate = 0`（停用 ISR 快取），每次請求都從 Supabase 拉最新資料。
若未來要加快頁面速度，可改回 `revalidate = 300`（5 分鐘快取）。

---

## 回測引擎（BacktestEngine）

### 架構
- `BacktestEngine.tsx`：前端 UI（Client Component），含 4 個 tab：篩選 / 回測 / 穩健性 / 即時訊號
- `/api/dry-scan`：掃描符合條件的 sub-industry（maxDuration=30s）
- `/api/run-backtest`：完整回測（maxDuration=60s）
- `/api/run-robustness`：穩健性測試
- `/api/scan-signal`：即時訊號掃描（POST `{ config }` → `ScanSignalResult`，maxDuration=60s）
- `/api/presets`：preset CRUD（GET 列表 / POST upsert by name / DELETE ?id=）
- `lib/backtestEngine.ts`：Server-side 資料抓取 + 計算邏輯（含 `runSignalScan()`）

### 即時訊號 / Preset 管理（2026-04 新增）
回測專區的「📅 即時訊號」tab 提供兩段功能：
1. **Preset 管理**：把當前 `BacktestConfig` 用一個名字存到 `backtest_presets` 表，未來可一鍵載入
2. **掃描最近一個週五的訊號**：用當前 config 對最近交易日跑一次 single-day 篩選 + 排名 + 選股 + 計算權重，再用 Yahoo Finance Chart API（`query1.finance.yahoo.com/v8/finance/chart`）抓最新收盤價，回傳每檔候選股的：
   - sub-industry / ticker / 權重
   - 入場價（最新收盤）
   - 停損絕對價（`entryPrice * (1 + stopLossPct/100)`，stopLossPct 為負）
   - 停利絕對價（`entryPrice * (1 + takeProfitPct/100)`）

**Yahoo ticker 轉換**：`BRK.B → BRK-B`（`ticker.replace('.', '-')`）

**最近週五計算（UTC）**：`if (dow >= 5) delta = dow - 5; else delta = dow + 2`，再從 sub history 找 ≤ 該日的最近交易日當作 `scanDate`

### 資料抓取策略（backtestEngine.ts）
回測需要抓取 `daily_sub_returns` 全量歷史（3 年，~120K rows），用 OFFSET-based 分頁：

```typescript
const CHUNK = 10000
const BATCH = 2   // 2 concurrent queries（折衷：1 太慢超 Vercel 60s；3 會 DB timeout）
const MAX_CHUNKS = 20
```

**注意事項**：
- `BATCH=3`：Supabase free tier 多個並行 OFFSET 掃描互相競爭，導致 statement timeout
- `BATCH=1`：循序查詢太慢（12+ queries），超過 Vercel 60 秒限制
- `BATCH=2`：目前可用的折衷值，~6 batches × 2 queries = ~12–18 秒
- 回測 sub history 使用 `unstable_cache`（5 分鐘），cache key `sub-history-v4`

---
