# Report design - RetailOps executive dashboard

Updated 2026-12-05. Canvas 1280 × 720, dark executive theme (`RetailOpsExecutive-*.json`).

## Design system

| Token | Value | Use |
|---|---|---|
| Canvas | `#0A1020` | page background |
| Rail | `#0E1629` | left navigation and filter rail |
| Surface / border | `#121B2F` / `#1F2B45` | cards and chart containers (10 px radius, 1 px border) |
| Text | `#EEF2F8` / `#97A3BC` / `#647089` | primary / secondary / muted |
| Accent | `#5B8CFF` | net sales, selected states |
| Supporting | teal `#3DC9B8`, gold `#E3B866`, violet `#A78BFA`, coral `#F2867A` | KPI accent bars, category palette |
| Status | good `#2DD4A3`, bad `#FF6B7A`, warn `#F5B65B` | YoY indicators, waterfall increase/decrease, pending |

Typography: Segoe UI / Segoe UI Semibold. Page title 22 px, chart titles 12 px, subtitles 9 px, KPI values 22 px.

## Shared frame (every page)

- Left rail: brand, page navigator (Ctrl+click in Desktop), synced slicers: Fiscal year (single-select, default 2025), Store region, Product category, Sales channel.
- Header: page title and a dynamic subtitle (`[Page Subtitle]`: period · filter scope · data freshness).
- KPI row: card per metric with a coloured YoY/period comparison (subtitle driven by `KPI * Label` and `CF * Color` measures).

## Pages

| Page | Business question | Visuals |
|---|---|---|
| Executive Overview | How are we doing and why? | 6 KPIs; dynamic headline; net sales vs prior year with rolling 3-month average; gross sales → gross profit waterfall; YoY change by category waterfall; net sales by region coloured by margin vs average |
| Sales Trends | Is momentum improving? | YTD/QTD/MTD/rolling KPIs; monthly trend vs PY; YoY growth by month (green/coral); category ranking ribbon by quarter; weekday × month heatmap |
| Product & Category Performance | Which products make money? | Treemap of category mix; product profitability scatter (sales × margin × units); decomposition tree of gross profit; product leaderboard with data bars and margin/growth colouring |
| Customer & Store Performance | Who buys and where? | Customer KPIs; store × category heatmap; segment scorecard; customer value tiers by segment; payment mix by channel; store ranking coloured by margin |
| Returns Analysis | What is coming back and why? | Return KPIs; refunds by return month and status (return-date basis); refund value by reason and status; category × reason hotspot heatmap; return rate by store |
| Store Detail (drill-through) | Detail behind one store | Back button, store KPIs, trend, category mix, top products |
| Product Detail (drill-through) | Detail behind one product | Back button, product KPIs, trend, sales by store, returns by reason |
| Tooltip - Snapshot | Context on hover | Net sales, margin, transactions, return rate with YoY indicators |

Drill-through: right-click any store (heatmap, store ranking, return rate by store) or product (scatter, leaderboard).
