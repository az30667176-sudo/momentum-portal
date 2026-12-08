# Momentum Portal — 已知問題與常見問題(含「跑這週的週報」SOP)

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## 已知問題與修正記錄

### 1. Wikipedia 403 Forbidden
- **原因**：`pd.read_html(url)` 使用 Python 預設 User-Agent，被 Wikipedia 封鎖
- **修正**：改用 `requests.get(url, headers=WIKI_HEADERS)` 帶瀏覽器 UA，再 `pd.read_html(StringIO(resp.text))`

### 2. `No module named 'pipeline'`
- **原因**：`python pipeline/main.py` 把 `pipeline/` 加入 sys.path，破壞 package import
- **修正**：main.py 頂部 `sys.path.insert(0, str(Path(__file__).resolve().parent.parent))`

### 3. Windows cp1252 Unicode 錯誤
- **原因**：logging handler 無法編碼 `→` 字元
- **修正**：`open(sys.stdout.fileno(), mode='w', encoding='utf-8', buffering=1)`

### 4. Supabase NaN JSON 序列化失敗
- **原因**：pandas 計算產生 `float('nan')`，JSON 無法序列化
- **修正**：`writer.py` 的 `_sanitize()` 把 NaN/Inf 換成 None

### 5. gics_code FK 違反
- **原因**：不同 Wikipedia 頁面對同一 sub_industry 用不同 sector 名稱，導致每筆股票 hashlib 計算出不同 gics_code
- **修正**：建立 canonical `sub_to_gics_code` dict，以 `drop_duplicates(subset=["sub_industry"])` 後的 sector 為準

### 6. supabase>=2.3.4 安裝失敗
- **原因**：新版拉入 pyiceberg，需要 C++ 編譯器
- **修正**：固定 `supabase==2.9.1`

### 7. Vercel 前端 CSS 完全失效
- **原因**：缺少 `postcss.config.js`，Tailwind 在 Vercel 建置時無法編譯
- **修正**：新增 `frontend/postcss.config.js`（`tailwindcss` + `autoprefixer`）

### 8. TypeScript 建置錯誤（`type Window` 衝突）
- **原因**：`StockHeatmap.tsx` 和 `Heatmap.tsx` 內定義的 `type Window` 與瀏覽器全域 `Window` 衝突
- **修正**：重新命名為 `TimeWindow`（StockHeatmap）和 `SubWindow`（Heatmap）；另在 `next.config.js` 加入 `typescript: { ignoreBuildErrors: true }` 防止 TS 錯誤擋住 Vercel 建置

### 9. Supabase 1,000-row server-side 上限導致個股資料不完整
- **原因**：PostgREST 預設 server-side 限制 1,000 rows，`.limit(2000)` 在 client 端設定無效；`stock_universe`（1,501 rows）和 `daily_stock_returns`（1,500 rows）各自只回傳 1,000 筆（不同子集），導致 ~316 支個股顯示「—」
- **修正**：`supabase.ts` 的 `getStockHeatmap()` 改用兩段平行 `.range()` 查詢（0–999 和 1000–1999）拼接完整資料

### 10. yfinance 批次下載靜默遺漏部分 ticker
- **原因**：`yf.download(batch)` 多 ticker 下載有時靜默丟棄個別 ticker
- **修正**：`fetcher.py` 下載完成後比對預期 vs 實際 tickers，遺漏者逐一重試補抓

### 11. GitHub Actions 排程時間錯誤
- **原因**：原本 `30 1 * * 2-6`（UTC 01:30）距收盤超過 5 小時
- **修正**：改為 `30 21 * * 1-5`（UTC 21:30 = 美東 17:30，收盤後 1.5 小時）

### 12. 個股 6M/1Y 報酬及 Mom Score 顯示「—」
- **原因**：`daily_stock_returns` 缺少 `ret_6m`/`ret_12m` 欄位；pipeline 的 `mom_score` 寫死為 None
- **修正**：
  1. 執行 `migrate_stock_returns.py`（ALTER TABLE 加欄位）
  2. `main.py` 加入 `ret_6m`/`ret_12m` 並跑截面 `calc_momentum_score()` 計算 stock-level mom_score
  3. `lib/types.ts` 加入 `ret_6m`/`ret_12m` 到 `StockReturn` 和 `StockHeatmapEntry`
  4. `supabase.ts` 的 `getStockHeatmap()` retSelect 改為 `'*'`

### 13. FORCE_RERUN=true 仍被「非交易日」擋住
- **原因**：`FORCE_RERUN=true` 只略過「資料已存在」檢查，未略過 `is_market_open_today()`
- **修正**：`main.py` 在最頂部讀取 `force_rerun_early`，同時略過兩道檢查

### 14. 回測引擎 statement timeout（第 2、3 次執行）
- **原因**：`backtestEngine.ts` 原用 `BATCH=3` 並行 OFFSET 查詢，多個並行掃描競爭 Supabase free tier 連線池
- **修正**：改為 `BATCH=2`（折衷：BATCH=1 太慢超 Vercel 60s；BATCH=3 讓 DB timeout）

### 15. 回測圖表等權Top20曲線扭曲 Y 軸
- **原因**：等權 Top20 累積報酬達 ~1200%，使策略線和 SPY 線視覺上無法辨讀
- **修正**：移除 `BacktestEngine.tsx` 中的 `ewCurve` Line component

### 16. 週報頁手機顯示一片白
- **原因**：原本用 `text-gray-700 dark:text-gray-300` 等 dark mode 變體，但 root layout 沒設深色背景。手機系統開暗色 → 文字變白、背景仍白 → 白底白字看不見
- **修正**：`/weekly` 頁鎖死 light mode：`<main>` 加 `bg-white text-black min-h-screen`，所有 `dark:*` 變體全部移除

### 17. yfinance 寫入隔夜資料失敗（pipeline 重跑後資料還是舊的）
- **原因**：盤後 GitHub Actions 跑 pipeline 時，yfinance 偶爾還沒提供當日收盤價（特別是美東 17:30 排程剛好卡邊界），但 pipeline 仍會把舊一日的價格當「今日」寫入
- **修正**：`pipeline/main.py` 在抓完價格後比對 `close_to_date.index.max().date() < target_date`，若 yfinance 還沒到位就直接 return 不寫入，等下次排程重試

### 18. 個股重複欄導致 reindex 崩潰（pipeline 連續失敗）— 2026-06-23
- **症狀**：2026-06-22 ~ 06-23 daily pipeline 連續 3 次失敗，`Failed to load price data: Reindexing only valid with uniquely valued Index objects`（新版 pandas 措辭：`cannot reindex on an axis with duplicate labels`），緊接在 log 的 `ZWS：補回（13 天）` 之後
- **原因**：`fetcher.py` 的補抓（補回）loop 重新抓某檔（這次是 **ZWS**）時，yfinance 偶爾把它回成重複/MultiIndex 欄 `('ZWS','ZWS')`，與批次下載那欄相撞 → DataFrame 出現**重複 ticker 欄** → 下一個 `reindex(columns=...)` 拋錯，整條 load 中止（`main.py:422`）。**非登入/secret 問題**：前數週皆成功，是同一壞資料每日重演才連續失敗（登入若壞會「每次都失敗」）。快取 parquet 本身乾淨，重複欄是執行期下載+補抓+merge 才產生
- **修正**：`fetcher.py` 加 `_dedupe_cols()`（`df.loc[:, ~df.columns.duplicated(keep='last')]`，保留最新補抓那欄並 log 警告），套在 `_download_ohlcv` 補抓後 + `_merge` 合併後。無重複時 no-op，正常路徑零影響。任何「某檔變重複欄」的未來變形都一併擋掉。commit `ca73370`

### 19. 快取價格被洗壞：拆股接縫 + 當日列被 NaN 覆蓋 — 2026-10-15
- **症狀**：(a) APH/BKNG/CRWD/CVNA/DD/KLAC/MLI/MNST/POWL 歷史出現假的 ±60~200% 單日跳動，quant-bench 每次本機修補後下次 pull 又回來；(b) 最新一日只有 0~11 檔有價（10/13、10/14 都發生），下游 quant-bench 誤判整批持股出榜
- **原因**：(a) 增量下載只覆蓋最近 ~2 週，拆股後 yfinance auto_adjust 重調的舊歷史沒被回寫 → 接縫；(b) 每天第二輪排程 yfinance 回空的當日列，`_merge` 用 `keep='last'` 讓 NaN 整列蓋掉前一輪的好資料
- **修正**：`fetcher.py` 加 `_readjust_history()`（重疊區最早 3 天新/舊價比偏離 >2% 且一致 → 舊歷史乘比值、量 ÷ 比值）；`_merge` 改 `new.combine_first(old)`（NaN 不蓋舊值）；存檔前 `_drop_partial_tail()` 丟掉有價檔數 < 近 20 日中位數 80% 的尾列。快取一次性修復：9 檔 yfinance 全歷史重抓 + 10/14 列由前一 commit 回填

---

## 常見問題

**Q: yfinance 被限流（429）**
把 `fetcher.py` 的 `SLEEP_BETWEEN` 改成 3.0，`BATCH_SIZE` 改成 30。

**Q: Supabase upsert 外鍵錯誤**
確認 gics_universe 已先 upsert，且 gics_code 計算方式與 stock_universe 一致。

**Q: 前端 TypeScript 錯誤擋住 Vercel 建置**
`next.config.js` 已設定 `typescript: { ignoreBuildErrors: true }`，正常不影響建置。
若要查看具體錯誤，在本機執行 `npm run build`。

**Q: 前端看不到資料**
確認 `frontend/.env.local` 已設定 SUPABASE_URL 和 SUPABASE_SERVICE_KEY。

**Q: 個股顯示「—」**
- 確認 `daily_stock_returns` 當天有資料（pipeline 有跑）
- 確認 `supabase.ts` 的查詢使用 `.range()` 分頁（非 `.limit()`），以繞過 1,000-row 上限

**Q: 回測 timeout / 回測只顯示 1 年資料**
- `CHUNK × MAX_CHUNKS` 必須 ≥ DB 實際 row 數（3年 × 155 sub × 260天 ≈ 120K rows）
- 目前設定：`CHUNK=10000, MAX_CHUNKS=20`（上限 200K rows）
- 若再次 timeout：考慮 `BATCH=1`（超慢但穩）或改用 Supabase Edge Function 直連 PostgreSQL

**Q: 新增風險指標（sharpe_8w 等）**
目前這些欄位在 DB 存在但值為 null。需要在 `calculator.py` 的 `aggregate_sub_industry()` 加入計算，並在 `main.py` 的 `run_pipeline_for_date()` 組裝 record 時加入對應欄位。

**Q: 出新一期週報**（Claude Code 半自動 SOP — 使用者只需說「跑這週的週報」）

> 自動化策略：階段 A — Claude Code 互動式半自動。使用者每週六（或 ad-hoc）打開 Claude Code 講「跑這週的週報」，由 Claude 照下面流程跑完，使用者審稿後叫 Claude commit + push。**完全吃 Max 額度，零 API 錢。**未來文章品質穩定後再考慮升級到 Claude Agent SDK / GitHub Actions 全自動。

**Step 1：抓資料 + 產圖**
```bash
cd momentum-portal
venv/Scripts/python.exe scripts/fetch_weekly_rotation.py 1>scripts/rot.json 2>scripts/rot.err
PYTHONIOENCODING=utf-8 venv/Scripts/python.exe scripts/analyze_rotation.py   # 看文字摘要
venv/Scripts/python.exe scripts/make_charts.py                                # 產生 6 張 PNG
```

**Step 2：讀過去 3 期 JSON 當參考**
- `ls frontend/content/research/weekly/*.json | sort | tail -3`，逐個 Read
- 重點看：上週的 thesis 是什麼？actions 是什麼？以維持「承接感」
- 寫稿時要做到：
  - 如果上週的 thesis 已被市場驗證 / 失效，明白指出
  - 如果某個 actions 延續上週，要說「續上週」
  - 如果是新增/減碼，要說「調整」
  - 避免重複論述，避免每週都當第一次寫

**Step 3：抓本週新聞（WebSearch）**
- 主題範圍：油價 / OPEC / Fed / CPI / PPI / 主要板塊事件 / 個別大事
- 優先用 Bloomberg、CNBC、Morningstar、S&P Global、JPMorgan、EIA、Schwab 等大來源
- 把所有引用都列在 `sources` 欄位

**Step 4：寫 JSON**
- 路徑：`frontend/content/research/weekly/<本週週五日期>.json`
- 模板：複製上一期 JSON，依 `lib/research.ts` 的 `ResearchIssue` schema 改寫
- 必填欄位：`slug`、`issue`（上期 + 1）、`date`、`snapshotDate`、`title`、`subtitle`、`imageDir`、`coverImage`、`intro`、`exhibits`、`actions`、`sources`
- 字串內可用 `**bold**` 和 `` `code` `` markup（由 `<Inline>` 渲染）
- `imageDir` 格式：`/research/weekly/<日期>`
- **互動圖表**：圖 3/4/5/6 必須填寫 `chartData` + `links`。圖 1/2 只需 `links`（無 `chartData`）
  - 用 Python 計算每個 sub-industry 的 gics_code 並驗證 DB 存在
  - 從 PNG 圖表讀取數值填入 `items`
- **寫作規範**：遵循「週報寫作規範」section 的所有要求（單一 thesis、跨期連貫、績效回顧、專業口吻）

**Step 5：複製圖檔到 public**
```bash
mkdir -p frontend/public/research/weekly/<新日期>
cp scripts/charts/*.png frontend/public/research/weekly/<新日期>/
```

**Step 6：等使用者審稿**
- Claude 跑完 Step 1–5 後**先停下來**，讓使用者打開本機 dev server 或上傳 Vercel preview 看效果
- 使用者說「OK」之後 Claude 才執行 Step 7

**Step 7：commit + push**
```bash
git add -A frontend/content/research/weekly/ frontend/public/research/weekly/
git commit -m "feat(weekly): add issue N — <title>"
git push
```
Vercel 自動部署。不用改任何 React 程式碼。

**Q: 週報頁手機看不到字**
`/research/weekly/*` 已鎖 light mode（`bg-white text-black`）。如果未來新增段落務必避免 `dark:*` 變體，否則手機暗色系統會白底白字。

**Q: 即時訊號掃出來價格全部 null**
Yahoo Finance Chart API 對 `BRK.B` 這類 ticker 不認，需在 fetch 前轉成 `BRK-B`（已在 `runSignalScan` 中處理）。如果還是 null，可能是 Yahoo 對 IP 限流，可重試或加 sleep。
