# Momentum Portal — 研究分享：週報、產業分享、日報

> 從 CLAUDE.md 原文搬出(2026-12-08),內容未改。索引見 CLAUDE.md。

## 研究分享 / 輪動週報（/research）

### 目的
每週產出一篇結合 portal 量化訊號 + 公開新聞的板塊輪動分析文章，仿 Goldman Sachs *US Weekly Kickstart* 的「1 個 thesis + 多個 exhibit + 操作清單」結構。

### 路由架構（List + Detail，內容由 JSON 驅動）
- `/research` → redirect 到 `/research/weekly`
- `/research/weekly`：列表頁，讀 `frontend/content/research/weekly/*.json`，按日期 desc 顯示縮圖 + 標題 + 副標 + 日期
- `/research/weekly/[slug]`：詳情頁，`force-static` + `generateStaticParams`（所有 JSON 在 build 時全部預渲染）
- `/research/stock`：個股想法（placeholder）
- `/research/sector`：產業分享列表頁，讀 `frontend/content/research/sector/*.json`
- `/research/sector/[slug]`：產業分享詳情頁，`force-static` + `generateStaticParams`
- 全域共用：`app/research/layout.tsx` 提供標題 + `ResearchSubNav`

### 內容 JSON Schema（`frontend/lib/research.ts` 的 `ResearchIssue`）
```ts
{
  slug: "2026-04-03",                       // 等同檔名
  issue: 1,                                  // 第幾期
  date: "2026-04-03",                        // 內容當週日期
  snapshotDate: "2026-04-06",                // portal 快照日
  title: "反彈裡的兩個錯位",
  subtitle: "一句副標",
  imageDir: "/research/weekly/2026-04-03",   // public 路徑
  coverImage: "01_sector_1w.png",            // 列表縮圖（通常 = 圖一）
  intro: ["第一段...", "第二段...", ...],    // 開場 N 段
  exhibits: [{
    number, title, image, caption, body,
    links?: [{ label, href }],              // 圖下方綠色可點標籤（連到 /sub/ 或 /stock/）
    chartData?: { type, items, ... }         // 有此欄位 → 渲染互動式 recharts 取代靜態 PNG
  }, ...],
  actions: ["操作 1", "操作 2", ...],        // 下一次 rebal 的具體動作
  sources: [{ title, url }, ...]             // 新聞來源
}
```
JSON 內的 `intro / exhibits.body / actions` 字串支援 inline `**bold**` 和 `` `code` `` 兩種 markup（由 `components/WeeklyMarkdown.tsx` 的 `<Inline>` 渲染）。

### 互動式圖表架構（2026-04-11 新增）

每個 exhibit 可包含 `chartData` 欄位，有此欄位時前端會用 `components/ExhibitChart.tsx`（recharts，`'use client'`，`next/dynamic` lazy load）渲染互動式圖表取代靜態 PNG。點擊任一資料點可跳到對應的 `/sub/[gicsCode]` 或 `/stock/[ticker]` 頁面。

**核心原則：互動式圖表只用於 portal 資料**
- 圖表資料來自 portal（sub-industry / 個股數據）且每個資料點可連結到 `/sub/` 或 `/stock/` 頁面 → 用 `chartData`（互動式）
- 圖表資料來自外部來源（產業報告、公司財報、宏觀數據）→ 用 matplotlib 產靜態 PNG（`image` 欄位）
- 不要把外部數據硬塞進 `chartData`，點了跳到不相關的頁面只會讓使用者困惑

**支援的圖表類型**：
| type | 用途 | items 欄位 |
|------|------|------|
| `hbar` | 水平條形圖 | `{ label, value, href }` + 可選 `xLabel?, xUnit?` |
| `scatter` | 散點圖 | `{ label, x, y, href, color? }` + `xLabel, yLabel, quadrants?, colorLabels?` |

`hbar` 預設 X 軸標籤 `1W return (%)`、單位 `%`。若資料不是百分比報酬，必須設定 `xLabel` 和 `xUnit`（例：`"xLabel": "交期（週）", "xUnit": " 週"`）。

`scatter` 的 `colorLabels` 欄位用於自訂圖例標籤（`Record<hexColor, label>`），避免 fallback 到 hardcoded "Other"。

**非互動式圖表的 href 處理**：若 `href` 為空字串 `""`，ExhibitChart 不會顯示手型游標和「點擊任一列可查看詳情」提示。

**gics_code 計算**（用於 `href` 欄位）：
```python
import hashlib
gics_code = hashlib.md5(f"{sector}_{sub_industry}".encode()).hexdigest()[:8].upper()
# 例：Copper → /sub/9D3B3E86
```
**注意**：sector 名稱必須與 `gics_universe` 表中的 sector 一致（不是直覺的分類）。寫 JSON 前用 Python 計算並驗證 DB 存在。

**除了 `chartData`，也保留 `links` 欄位**：在圖片/圖表下方顯示綠色可點標籤（pill chips），連到相關的 sub/stock 頁面。互動式圖表和靜態 PNG 都可同時有 `links`。

### 主題與 UX
- 強制 light mode：`<main>` 寫死 `bg-white text-black`，全頁面不使用任何 `dark:` 變體。原因是 root layout 沒設深色背景，手機系統開暗色會白底白字
- 寬度 `max-w-3xl`，類似 Substack / Medium
- 圖片用 `next/image` 的 `unoptimized` 跳過 Vercel 圖片優化
- 標題格式：`第 N 期 · <文章標題>`

### 圖表產出流程（手動，目前 3 個獨立 script）
```bash
cd momentum-portal
venv/Scripts/python.exe scripts/fetch_weekly_rotation.py 1>scripts/rot.json 2>scripts/rot.err
PYTHONIOENCODING=utf-8 venv/Scripts/python.exe scripts/analyze_rotation.py   # 印文字摘要供寫稿參考
venv/Scripts/python.exe scripts/make_charts.py                                # 產生 6 張 PNG → scripts/charts/
mkdir -p frontend/public/research/weekly/<YYYY-MM-DD>
cp scripts/charts/*.png frontend/public/research/weekly/<YYYY-MM-DD>/
# 然後新增 frontend/content/research/weekly/<YYYY-MM-DD>.json（schema 見上）
# 不需要動任何 React 程式碼 — 列表頁自動排序、詳情頁靠 generateStaticParams 自動渲染
```

### 6 張 Exhibit 的固定槽位
| 編號 | 檔名 | 互動 | 內容 |
|------|------|------|------|
| 1 | `01_sector_1w.png` | 靜態 | 板塊一週報酬條形圖（11 sector，無對應詳情頁） |
| 2 | `02_rotation_map.png` | 靜態 | 1W vs 3M 散點圖（sector 層級，無對應詳情頁） |
| 3 | `03_top_bottom_subs.png` | `hbar` | 單週最強最弱 12 個次產業，點擊跳 `/sub/` |
| 4 | `04_energy_unwind.png` | `scatter` | mom_score top-20 散點，橘=能源/藍=其他，點擊跳 `/sub/` |
| 5 | `05_rank_delta.png` | `hbar` | `delta_rank` Top/Bottom 10，點擊跳 `/sub/` |
| 6 | `06_materials_split.png` | `hbar` | 原物料板塊內部金屬 vs 化學，點擊跳 `/sub/` |

### 週報寫作規範（2026-04-11 定版）

**定位**：給客戶看的專業研究報告，仿 Goldman Sachs *US Weekly Kickstart*。

**結構要求**：
1. **單一 thesis 貫穿全文**：每期只有一個核心判斷，6 張圖從不同角度支撐同一條主線。不能「見人說人話、見鬼說鬼話」—— 不能圖三說一個故事、圖四說另一個故事。
2. **跨期敘事連貫**：intro 第一段必須回顧上週的核心判斷，說明本週是驗證還是推翻。每張圖的 body 應引用上週同一張圖的觀察做對比（例：「上週說 X，本週 Y 驗證了這個判斷」）。
3. **actions 第一條永遠是績效回顧**：用 ✓/✗ 逐條檢視上週建議的本週表現，附具體數字。這是建立信任的關鍵。
4. **不能有被打臉的語氣**：即使上週判斷被市場否定，也要用專業口吻解釋為什麼分析框架仍然有效、配置需要如何修正。不說「我錯了」，說「配置需要調整」。

**口吻**：
- 中文為主，口語化但專業。不要英文句構的翻譯腔。
- 可用少量英文術語（`mom_score`、`delta_rank`、`risk-on`）但不要整句英文。
- 簡潔有力，每個段落都要有 insight，不要流水帳描述數據。
- 從 portal 數據 × 新聞產生 insight，不是純看圖說故事。

**chartData 填寫規則（週報）**：
- 圖 3、5、6 為 `hbar` 類型：從 `make_charts.py` 產出的 PNG 讀取數值，填入 `items`
- 圖 4 為 `scatter` 類型：從 `analyze_rotation.py` 的文字摘要或 PNG 讀取 mom_score 和 1W return
- 每個 `href` 必須用 Python `hashlib.md5(f"{sector}_{sub_industry}".encode()).hexdigest()[:8].upper()` 計算，並在 Supabase `gics_universe` 驗證存在
- 圖 1、2 不加 `chartData`（sector 層級無對應頁面）

### 產業分享（/research/sector）— 2026-04-11 新增

**架構**：與週報共用 `ResearchIssue` schema + `ExhibitChart` 元件。每篇文章是一個 JSON 檔 + 靜態圖檔。
- JSON 路徑：`frontend/content/research/sector/<slug>.json`
- 圖檔路徑：`frontend/public/research/sector/<slug>/`
- `imageDir` 格式：`/research/sector/<slug>`

**圖表策略（互動 vs 靜態）**：
- **Portal 量化數據**（sub-industry 報酬、排名、mom_score 等）→ 用 `chartData`（互動式 recharts），`href` 指向 `/sub/[gicsCode]`
- **外部產業數據**（公司財報、交期、capex、裝機量等）→ 用 `scripts/make_sector_charts.py` 產 matplotlib 靜態 PNG，`image` 欄位指向 PNG 檔名
- 同一篇文章可混用兩種：例如前 3 張圖互動式（portal 數據）、後 3 張圖靜態（產業基本面）

**產業分享圖表產出流程**：
```bash
cd momentum-portal
# 編輯 scripts/make_sector_charts.py（依文章需求客製圖表）
PYTHONIOENCODING=utf-8 venv/Scripts/python.exe scripts/make_sector_charts.py
# PNG 自動存到 frontend/public/research/sector/<slug>/
# 然後新增 frontend/content/research/sector/<slug>.json
```

**matplotlib 中文字型**：已驗證 `Microsoft JhengHei`（微軟正黑體）在 Windows 可正常渲染中文標題和標籤。

**已有文章**：
- `heavy-electrical-equipment`：重電產業分析（GEV/AZZ），6 張 exhibit（前 3 互動 + 後 3 靜態 PNG）

### 日報（/research/daily）— 2026-04-22 新增

**定位**：給自己看的每日盤後研究筆記，仿 JPMorgan *Daily Market Intelligence*。風格比週報更即時、更聚焦，但維持同樣的專業口吻和跨期連貫性。

**架構**：
- JSON 路徑：`frontend/content/research/daily/<YYYY-MM-DD>.json`
- 列表頁：與週報混合顯示在 `/research/weekly`（「輪動報告」tab），以日期 desc 排序
- 詳情頁：`/research/weekly/<slug>`（共用路由，依 JSON 的 `type` 欄位判斷渲染模板）

**核心原則**：
1. **跨日連貫性**：每份日報 intro 必須說明昨日核心判斷今天是驗證、深化，還是出現裂縫
2. **3 日動能視角**：任何指標都要對照「今天 vs 昨天 vs 3 天前」的趨勢，單日數據雜訊太多
3. **動能延續性是核心問題**：每份結尾都要回答「今天的訊號是雜訊，還是趨勢正在建立？」用 `momentum_autocorrelation` + `price_trend_r2` + `delta_rank` 聯合判斷
4. **不能有被打臉的語氣**（同週報）：用「訊號出現分歧，需要再觀察 1-2 個交易日確認方向」，不說「昨天說錯了」

**日報 5 個區塊**：
| Section | 內容 | 長度 |
|---------|------|------|
| 1. 今日市場定調 | risk-on/off? 和昨天比? 最值得關注的一件事? | 3-4 句 |
| 2. 動能領先板塊 | mom_score 前 5（排除無 3 日基礎的暴衝），每個含量化摘要 + 新聞 + 延續性評估 + 個股聚焦 | 每板塊 3-5 句 |
| 3. 動能警示板塊 | momentum_decay_rate < -10 OR delta_rank 連 2 天惡化 | 2-3 個板塊 |
| 4. 近 5 日比較 | 前 3 板塊的 5 日迷你趨勢表（mom_score / CMF / delta_rank / rvol） | 表格 + 解讀 |
| 5. 今日結論 | 核心判斷 1 句 + 延續性總評 + 明日觀察重點 2-3 條 | 短 |

**延續性判斷標準**：
| autocorrelation | price_trend_r2 | 判斷 |
|-----------------|---------------|------|
| > 0.2 | > 0.75 | 延續性強，值得持續關注 |
| > 0.2 | 0.5–0.75 | 趨勢存在但有震盪，注意進場時機 |
| -0.2 到 0.2 | 任何 | 動能不穩定，訊號可信度低 |
| < -0.2 | 任何 | 均值回歸傾向，追高風險高 |

**日報 JSON Schema**：
```json
{
  "slug": "2026-04-22",
  "type": "daily",
  "date": "2026-04-22",
  "title": "一句話核心判斷",
  "marketSentiment": "risk-on | risk-off | neutral",
  "spyReturn": -0.4,
  "intro": "今日市場定調的 3-4 句話",
  "topSectors": [
    {
      "name": "Semiconductors",
      "gicsCode": "XXXXXXXX",
      "momScore": 92,
      "deltaRank": 7,
      "cmf": 0.18,
      "autocorr": 0.31,
      "r2": 0.88,
      "continuity": "strong | watch | noise",
      "analysis": "量化訊號摘要",
      "news": "新聞脈絡",
      "focusStocks": [
        { "ticker": "NVDA", "momScore": 97, "ret1d": 2.3, "note": "連續 3 日量能擴張" }
      ]
    }
  ],
  "warningSectors": [
    {
      "name": "...",
      "gicsCode": "...",
      "momentumDecay": -15,
      "deltaRank": -5,
      "consecutiveDays": 3,
      "reason": "警示原因",
      "news": "新聞背景",
      "action": "操作含義"
    }
  ],
  "fiveDayTrend": [
    {
      "name": "Semiconductors",
      "gicsCode": "...",
      "days": ["2026-04-16", "2026-04-17", "2026-04-18", "2026-04-21", "2026-04-22"],
      "momScore": [72, 78, 81, 88, 92],
      "cmf": [-0.04, 0.01, 0.08, 0.11, 0.18],
      "deltaRank": [-3, 1, 2, 5, 7],
      "rvol": [0.9, 1.1, 1.2, 1.4, 1.6],
      "interpretation": "連續 5 日改善，趨勢確認"
    }
  ],
  "conclusion": "今日核心判斷 1 句話",
  "continuityAssessment": "趨勢建立 | 趨勢維持 | 出現分歧",
  "tomorrowWatch": ["觀察重點 1", "觀察重點 2"],
  "sources": [{ "title": "...", "url": "..." }]
}
```

**日報 vs 週報的關係**：
- 日報是週報的「原料庫」。出週報時，Section 2 的板塊分析可直接引用本週最強 2-3 份日報觀察
- 週報的「跨期承接感」有一部分來自日報的連貫記錄

**出日報 SOP**：

Step 1：確認 pipeline 已跑完，抓今日資料
```bash
cd momentum-portal
python scripts/fetch_daily_snapshot.py > scripts/daily_snap.json
```

Step 2：讀近 3 份日報 JSON，看昨日核心判斷 + 哪些板塊被點名

Step 3：用 WebSearch 搜今日新聞（mom_score 前 5 板塊 + 大盤事件）

Step 4：寫 JSON → `frontend/content/research/daily/<今日日期>.json`

Step 5：commit + push
```bash
git add frontend/content/research/daily/
git commit -m "feat(daily): <日期> — <一句話核心判斷>"
git push
```

**口吻規範（補充日報特有）**：
- 要有：跨日比較語言（「延續昨日」「連續 N 日」）、具體數字支撐、每個板塊明確的延續性判斷
- 不要有：流水帳、沒有跨日比較的孤立數據、模糊語氣（「可能」→「需要再觀察 1-2 日確認」）、一次列 17 個指標（每板塊只講 3-4 個最關鍵的）

### 已知 limitation / 下一步
- 自動化策略：選擇 **本機 Windows Task Scheduler 排程**，每週六早上呼叫 Claude Code 自動跑寫稿 → commit → push（吃 Max 額度，不付 API 錢）。**目前尚未實作**，仍然手動觸發 Claude Code session 來寫稿
- 個股想法（`/research/stock`）目前只有 placeholder 頁
- 日報所需的部分指標（CMF、momentum_autocorrelation、price_trend_r2、momentum_decay_rate、MFI）尚未在 pipeline 中計算，需新增到 `calculator.py`

---
