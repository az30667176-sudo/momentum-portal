# Momentum Portal — Pipeline 與 GitHub Actions

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## Pipeline 架構

### 執行方式
```bash
cd momentum-portal
venv\Scripts\activate

# 一般模式（只跑今天）
python pipeline/main.py

# 強制重跑今天（同時略過「非交易日」和「資料已存在」兩道檢查）
set FORCE_RERUN=true && python pipeline/main.py

# 回填 52 週歷史（首次執行）
python pipeline/main.py --backfill
```

### 資料流
1. `universe.py` → Wikipedia 抓 S&P 500/400/600，合併去重（SP500 優先）
2. `fetcher.py` → yfinance 批次下載 420 天收盤價和成交量；批次遺漏的 ticker 逐一補抓
3. `calculator.py` → 計算 ret_1d~12m、skip-month mom_6m/12m、截面 z-score 動能分數、排名
4. `volume.py` → OBV Trend、RVol、Vol Momentum、PV Divergence
5. `main.py` → 個股 ret_6m/ret_12m 組裝後，跑截面 `calc_momentum_score()` 計算 stock-level mom_score
6. `writer.py` → upsert 到 Supabase（分批 100 筆，最多 retry 3 次）

### gics_code 生成規則
```python
import hashlib
gics_code = hashlib.md5(f"{sector}_{sub_industry}".encode()).hexdigest()[:8].upper()
```
**重要**：同一個 sub_industry 必須用相同的 sector 字串（以 `drop_duplicates(subset=["sub_industry"])` 後的值為準），否則 FK 違反。

---

## GitHub Actions

**Repo**: `az30667176-sudo/momentum-portal`（私有）
**排程**: `30 21 * * 1-5`（UTC 21:30 週一到週五 = 美東 17:30，收盤後 1.5 小時）
**Secrets 已設定**: `SUPABASE_URL`, `SUPABASE_SERVICE_KEY`

手動觸發：GitHub → Actions → Daily Data Pipeline → Run workflow
- `force_rerun: true`：強制重跑今天（略過「非交易日」和「資料已存在」兩道檢查）
- `backfill: true`：回填 52 週歷史（首次執行用）

---
