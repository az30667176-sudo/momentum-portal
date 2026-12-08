# Momentum Portal — Supabase 資料庫

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## Supabase 資料庫

**Project ID**: `vxhupgvaynfnsvoexlqj`
**URL**: `https://vxhupgvaynfnsvoexlqj.supabase.co`

### 資料表

#### `gics_universe`
| 欄位 | 型別 | 說明 |
|------|------|------|
| gics_code | text PK | MD5(sector_subindustry)[:8].upper() |
| sector | text | GICS Sector |
| sub_industry | text UNIQUE | GICS Sub-Industry |
| updated_at | timestamptz | 自動更新 |

#### `stock_universe`
| 欄位 | 型別 | 說明 |
|------|------|------|
| ticker | text PK | 股票代碼（BRK.B → BRK-B）|
| company | text | 公司名稱 |
| gics_code | text FK→gics_universe | |
| index_member | text | SP500/SP400/SP600 |
| is_active | boolean | |
| updated_at | timestamptz | |

#### `daily_sub_returns`
| 欄位 | 型別 | 說明 |
|------|------|------|
| date | date PK part | |
| gics_code | text PK part → gics_universe | |
| ret_1d/1w/1m/3m/6m/12m | float8 | 報酬率（%）|
| mom_6m/mom_12m | float8 | Skip-month 動能（%）|
| mom_score | float8 | 0–100 綜合動能分數 |
| rank_today | int | 截面排名（1=最強）|
| rank_prev_week | int | 上週排名 |
| delta_rank | int | 排名變化（正=進步）|
| stock_count | int | 有效成分股數 |
| obv_trend | float8 | OBV 斜率（標準化）|
| rvol | float8 | 相對成交量（今/均）|
| vol_mom | float8 | 成交量動能（近/前期）|
| pv_divergence | text | confirmed/price_vol_neg/capitulation/weak |
| breadth_pct | float8 | 暫未計算 |
| sharpe_8w 等風險指標 | float8 | 暫未計算 |

#### `daily_stock_returns`
| 欄位 | 型別 | 說明 |
|------|------|------|
| date | date PK part | |
| ticker | text PK part | |
| gics_code | text FK→gics_universe | |
| ret_1d/1w/1m/3m/6m/12m | float8 | 報酬率（%）｜**ret_6m/ret_12m 為 2026-03-29 後加入** |
| mom_score | float8 | 動能分數（截面 Z-score，0–100）|
| rank_in_sub | int | 在同 sub-industry 的排名（1=最強）|
| rvol | float8 | 相對成交量 |

#### `backtest_presets`（2026-04 新增）
| 欄位 | 型別 | 說明 |
|------|------|------|
| id | bigserial PK | |
| name | text UNIQUE | preset 名稱（upsert onConflict: 'name'）|
| config | jsonb | 完整 `BacktestConfig`（filters, rebal, weighting, SL/TP 等）|
| created_at | timestamptz | |
| updated_at | timestamptz | |

### 資料量（截至 2026-04-07）
- gics_universe: 155–156 rows
- stock_universe: ~1,506 rows（is_active = true）
- daily_sub_returns: ~3 年歷史（回測引擎抓取範圍）
- daily_stock_returns: ~1,500 rows/天（每日 pipeline 寫入）

---
