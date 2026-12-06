# RetailOps — Executive Sales Dashboard (Power BI)

An end-to-end Power BI project for a fictional Nigerian multi-store retailer: Power Query ETL, a star-schema semantic model with **115 documented DAX measures**, and a five-page executive report covering sales, profitability, products, customers, stores and returns.

The project is saved in **Power BI Project (PBIP)** format, so the model (TMDL) and the report (PBIR JSON) are plain text and fully version-controlled.

![Executive Overview](screenshots/01-executive-overview.png)

---

## Business problem

Management needed a single place to answer:

- How are **net sales and gross margin** tracking against last year, and what is driving the change?
- Which **categories, products and stores** create (or destroy) profit?
- Who are our **customers**, how often do they come back, and how do they pay?
- How much revenue is lost to **returns and refunds**, and why are customers returning items?

## Headline insights (FY2025)

| KPI | Value | vs prior year |
|---|---|---|
| Net sales | ₦1.15bn | ▼ 2.3% |
| Gross profit | ₦305.0M | ▼ 3.3% |
| Gross margin | 26.5% | ▼ 0.3 pts |
| Transactions | 2,487 | ▼ 1.0% |
| Return rate | 2.1% | ▲ 0.7 pts |

- **Sports (−₦13.0M) and Beauty (−₦11.5M)** account for most of the ₦26.7M year-over-year decline; Fashion (+₦6.8M) is the only category with meaningful growth.
- **Groceries** is the largest category (20% of sales), but **North West** — the top region — has below-average margin.
- **93% of customers are repeat buyers**, and sales are split almost evenly between online and in-store channels.
- **Late delivery** is the most common return reason, concentrated in Fashion; ₦5.7M of refunds are still pending a decision.

---

## Report pages

### 1. Executive Overview
KPI cards with YoY variance, auto-generated headline narrative, monthly net sales vs prior year with rolling 3-month average, gross-sales-to-gross-profit waterfall, category contribution to YoY change, and regional performance coloured by margin.

### 2. Sales Trends
![Sales Trends](screenshots/02-sales-trends.png)
YTD / QTD / MTD tracking, YoY growth by month, category rank changes by quarter (ribbon chart), and a weekday × month heatmap of buying patterns.

### 3. Product & Category Performance
![Product & Category Performance](screenshots/03-product-category-performance.png)
Category sales mix treemap, product profitability scatter (margin vs net sales, sized by units), decomposition tree for gross-profit drivers, and a product leaderboard with conditional formatting.

### 4. Customer & Store Performance
![Customer & Store Performance](screenshots/04-customer-store-performance.png)
Active and repeat customer KPIs, store × category heatmap, customer segment scorecard, lifetime-value tiers (top 20% / next 30% / bottom 50%), payment mix by channel, and store ranking.

### 5. Returns Analysis
![Returns Analysis](screenshots/05-returns-analysis.png)
Return rate and refund KPIs, refunds by return month split by approval status, return reasons, a category × reason hotspot matrix, and return rate by store.

**Also included:** drill-through pages for **Store Detail** and **Product Detail** (right-click a store or product), and a custom **report-page tooltip**.

---

## Data model

Star schema built from five CSV sources (5,000 sales transactions, 125 returns, 80 products, 650 customers, 12 stores, 1 Jan 2024 – 31 Dec 2025).

```
                 DimDate
                    │ (1)
        ┌───────────┼──────────────┐
        │ *         │              │ * (inactive — ReturnDate,
DimProduct ─1──*  FactSales  *──1─ DimStore      used via USERELATIONSHIP)
                    │ *   │ (1)
              (1)   │     └──────*  FactReturns
          DimCustomer
```

| Table | Type | Description |
|---|---|---|
| `FactSales` | Fact | One row per sales transaction (grain: `SalesID`) |
| `FactReturns` | Fact | One row per return (grain: `ReturnID`), linked to the original sale |
| `DimDate` | Dimension | Calendar table generated in Power Query |
| `DimProduct` | Dimension | Product, category, brand |
| `DimCustomer` | Dimension | Customer, segment, location |
| `DimStore` | Dimension | Store, region, store type |
| `Profit Bridge` | Helper | Disconnected table driving the gross-profit waterfall |

All relationships are single-direction, many-to-one, and validated to have zero orphan keys.

## DAX highlights

115 measures organised into display folders: Sales, Profitability, Volume & Basket, Time Intelligence, Customer, Product & Store, Returns, Labels & Narrative, and Formatting. Full definitions are in [`docs/DAX_Measures.md`](docs/DAX_Measures.md).

**Rolling 3-month average, capped at the last date with data:**
```dax
Sales Rolling 3M Avg =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
VAR _months =
    CALCULATETABLE(
        ADDCOLUMNS(VALUES(DimDate[Year Month Number]), "@sales", [Total Sales]),
        DATESBETWEEN(DimDate[Date], EOMONTH(_end, -3) + 1, _end)
    )
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), AVERAGEX(FILTER(_months, NOT ISBLANK([@sales])), [@sales]))
```

**Cohort return rate** (returns attributed to the sale date, so the rate is never inflated by returns of sales from other periods):
```dax
Return Rate =
DIVIDE(DISTINCTCOUNT(FactReturns[SalesID]), [Sales Transactions])
```

**Repeat customer rate:**
```dax
Repeat Customer Rate =
DIVIDE(
    COUNTROWS(FILTER(VALUES(FactSales[CustomerID]), CALCULATE(COUNTROWS(FactSales)) > 1)),
    [Active Customers]
)
```

## Business rules

- Net sales = Gross sales − Discounts; Gross profit = Net sales − Cost of sales.
- Sales and returns are reported separately; refunds are only netted off in the explicitly labelled *Net Sales After Approved Refunds* measure.
- Approval rate = Approved / (Approved + Rejected); pending refunds are reported on their own.
- Time intelligence stops at the last sales date (31 Dec 2025) — future periods return blank, not zero.
- The fiscal year slicer is single-select so year-over-year comparisons are always like-for-like.

See [`docs/Business_Rules.md`](docs/Business_Rules.md).

## Data quality & validation

The ETL uses a two-stage Power Query pattern — a **raw** stage that loads every column as text, then a **clean** stage that normalises whitespace and non-breaking spaces and applies explicit, culture-aware type conversion — so no values are silently altered or dropped.

**45 / 45 automated validation checks pass**, covering key uniqueness, fact grain, column presence, M query structure, orphan keys and relationship cardinality. See [`docs/Validation_Report.md`](docs/Validation_Report.md).

---

## Tech stack

- **Power BI Desktop** — PBIP / PBIR / TMDL project format
- **Power Query (M)** — staged ETL
- **DAX** — measures, time intelligence, dynamic titles and narrative
- **Report design** — custom dark theme, page navigation, synced slicers, drill-through, report-page tooltips, conditional formatting

## Repository structure

```
├── RetailOps.pbip                 # Open this in Power BI Desktop
├── RetailOps.Report/              # Report definition (PBIR JSON: pages, visuals, theme)
├── RetailOps.SemanticModel/       # Semantic model (TMDL: tables, measures, relationships)
├── data/                          # Source CSVs (fictional sample data)
├── docs/                          # Data dictionary, DAX reference, rules, validation
├── screenshots/                   # Report page images used in this README
└── model.ir.json                  # Model build specification
```

## How to run

1. Install a recent version of **Power BI Desktop** (with PBIP support enabled).
2. Clone this repository.
3. Open `RetailOps.pbip`.
4. Go to **Transform data → Edit parameters** and set **`p_SourceFolder`** to the full path of this repo's [`data/`](data) folder on your machine (for example `C:\Projects\Executive_Sales_Dashboard\data`).
5. Click **Refresh**.

The five source CSVs (`FactSales`, `FactReturns`, `DimProduct`, `DimCustomer`, `DimStore`) are in [`data/`](data); column layouts are described in [`docs/Data_Dictionary.md`](docs/Data_Dictionary.md).

## Documentation

| Document | Contents |
|---|---|
| [Data Dictionary](docs/Data_Dictionary.md) | Every table and column, with types and descriptions |
| [DAX Measures](docs/DAX_Measures.md) | All 115 measures with logic, format and dependencies |
| [Relationships](docs/Relationships.md) | Model relationships and filter propagation |
| [Business Rules](docs/Business_Rules.md) | Calculation rules and assumptions |
| [Report Design](docs/Report_Design.md) | Theme tokens, layout and design decisions |
| [Validation Report](docs/Validation_Report.md) | Automated data and model checks |

---

*All data is fictional and was generated for demonstration purposes. Amounts are in Nigerian Naira (₦).*
