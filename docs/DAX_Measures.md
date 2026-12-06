# DAX measures - RetailOps

Updated 2026-12-05. 115 measures across 10 display folders. Generated from the TMDL files in `RetailOps.SemanticModel/definition/tables`.

## Conventions

- **Net sales** is the measure `Total Sales` (name kept for backward compatibility; visuals label it "Net sales").
- **Currency** measures use `"₦"#,0`; visuals apply K / M / bn display units.
- **Time intelligence** never projects beyond `[Last Sales Date]` (31 Dec 2025). The calendar runs to 2026 only because returns were lodged in Jan 2026.
- **Prior-year** measures use `SAMEPERIODLASTYEAR` over dates up to the last sales date, so partial periods compare like-for-like.
- **Returns** default to a *sale-date* (cohort) basis through `FactReturns → FactSales → DimDate`. Measures in `07 Returns\Return-Date Basis` activate the inactive `ReturnDate` relationship with `USERELATIONSHIP` and switch the sale-date path off with `CROSSFILTER(..., NONE)` so there is exactly one date path (no ambiguity, no double counting).
- **Sales and refunds are reported separately.** The only net-of-refund figure is the clearly labelled `Net Sales After Approved Refunds`.
- `08 Labels & Narrative` holds text measures for dynamic titles; `09 Formatting` holds hidden colour measures used by conditional formatting.

## Index

| Folder | Measure | Format | Description |
|---|---|---|---|
| 01 Sales | Category Share % | `0.0%` | Share of net sales across the selected product scope. |
| 01 Sales | Discount Amount | `"₦"#,0` | Total discount given, NGN. |
| 01 Sales | Discount Rate % | `0.0%` | Discount amount as a share of gross sales. |
| 01 Sales | Gross Sales | `"₦"#,0` | Gross sales before discount (Quantity x Unit Price), NGN. |
| 01 Sales | Online Sales Share % | `0.0%` | Share of net sales made through the Online channel. |
| 01 Sales | Sales Share % | `0.0%` | Share of net sales within the current visual selection (all visible items = 100%). |
| 01 Sales | Total Sales | `"₦"#,0` | Net sales (gross sales less discounts), NGN. Labelled 'Net Sales' on the report. Sales and refunds are reported separately. |
| 02 Profitability | Cost of Sales | `"₦"#,0` | Total cost of goods sold, NGN. |
| 02 Profitability | Gross Profit | `"₦"#,0` | Net sales minus cost of sales, NGN. |
| 02 Profitability | Gross Profit Margin | `0.0%` | Gross profit as a share of net sales. |
| 02 Profitability | Gross Profit per Transaction | `"₦"#,0` | Average gross profit per sales transaction, NGN. |
| 02 Profitability | Profit Bridge Value | `"₦"#,0` | Signed steps for the gross sales to gross profit waterfall; the total equals Gross Profit. |
| 03 Volume & Basket | Average Selling Price | `"₦"#,0` | Net sales per unit sold, NGN. |
| 03 Volume & Basket | Average Transaction Value | `"₦"#,0` | Net sales per transaction, NGN. |
| 03 Volume & Basket | Sales Transactions | `#,0` | Distinct sales transactions. |
| 03 Volume & Basket | Units Sold | `#,0` | Total units sold. |
| 03 Volume & Basket | Units per Transaction | `#,0.0` | Average basket size in units. |
| 04 Time Intelligence | ATV PY | `"₦"#,0` | Average transaction value for the same period last year. |
| 04 Time Intelligence | ATV YoY % | `+0.0%;-0.0%;0.0%` | Year-over-year change in average transaction value. |
| 04 Time Intelligence | Gross Margin PY | `0.0%` | Gross profit margin for the same period last year. |
| 04 Time Intelligence | Gross Margin YoY Δ | `+0.0%;-0.0%;0.0%` | Change in gross margin versus last year, in percentage points. |
| 04 Time Intelligence | Gross Profit PY | `"₦"#,0` | Gross profit for the same period last year. |
| 04 Time Intelligence | Gross Profit YoY % | `+0.0%;-0.0%;0.0%` | Year-over-year gross profit growth. |
| 04 Time Intelligence | Last Sales Date | `d mmm yyyy` | Latest date with sales data. Time-intelligence measures never project beyond it. |
| 04 Time Intelligence | Net Sales Growth % | `+0.0%;-0.0%;0.0%` | Year-over-year net sales growth. |
| 04 Time Intelligence | Net Sales YoY Δ | `"₦"#,0` | Net sales change versus the same period last year, NGN. |
| 04 Time Intelligence | Sales MTD | `"₦"#,0` | Net sales month-to-date. |
| 04 Time Intelligence | Sales MoM % | `+0.0%;-0.0%;0.0%` | Month-over-month net sales growth (current month-to-date vs previous full month). |
| 04 Time Intelligence | Sales PQTD | `"₦"#,0` | Net sales for the same quarter-to-date window one year earlier. |
| 04 Time Intelligence | Sales PYTD | `"₦"#,0` | Net sales for the same year-to-date window one year earlier. |
| 04 Time Intelligence | Sales Previous Month | `"₦"#,0` | Net sales for the full month before the current month in context. |
| 04 Time Intelligence | Sales Previous Year | `"₦"#,0` | Net sales for the same period one year earlier (blank for periods after the last sales date). |
| 04 Time Intelligence | Sales QTD | `"₦"#,0` | Net sales quarter-to-date. |
| 04 Time Intelligence | Sales QTD YoY % | `+0.0%;-0.0%;0.0%` | Quarter-to-date net sales growth versus the same quarter last year. |
| 04 Time Intelligence | Sales Rolling 3M Avg | `"₦"#,0` | Average monthly net sales over the three months ending at the current period. |
| 04 Time Intelligence | Sales YTD | `"₦"#,0` | Net sales year-to-date, ending at the last date in context (capped at the last sales date). |
| 04 Time Intelligence | Sales YTD YoY % | `+0.0%;-0.0%;0.0%` | Year-to-date net sales growth versus prior year-to-date. |
| 04 Time Intelligence | Transactions PY | `#,0` | Sales transactions for the same period last year. |
| 04 Time Intelligence | Transactions YoY % | `+0.0%;-0.0%;0.0%` | Year-over-year growth in transactions. |
| 04 Time Intelligence | Units PY | `#,0` | Units sold for the same period last year. |
| 04 Time Intelligence | Units YoY % | `+0.0%;-0.0%;0.0%` | Year-over-year growth in units sold. |
| 05 Customer | Active Customers | `#,0` | Customers with at least one transaction in context. |
| 05 Customer | Active Customers PY | `#,0` | Active customers in the same period last year. |
| 05 Customer | Active Customers YoY % | `+0.0%;-0.0%;0.0%` | Year-over-year change in active customers. |
| 05 Customer | New Customers | `#,0` | Active customers whose first-ever purchase falls inside the period in context. |
| 05 Customer | Repeat Customer Rate | `0.0%` | Share of active customers with more than one transaction in context. |
| 05 Customer | Sales per Customer | `"₦"#,0` | Net sales per active customer, NGN. |
| 05 Customer | Transactions per Customer | `#,0.0` | Average purchase frequency per active customer. |
| 06 Product & Store | Product Sales Rank | `#,0` | Rank of a product by net sales within the current selection. |
| 06 Product & Store | Products Sold | `#,0` | Distinct products with sales in context. |
| 06 Product & Store | Store Sales Rank | `#,0` | Rank of a store by net sales within the current selection. |
| 06 Product & Store | Store Sales vs Avg % | `+0.0%;-0.0%;0.0%` | Store net sales relative to the average selected store. |
| 07 Returns | Approval Rate % | `0.0%` | Approved share of decided returns (pending excluded). |
| 07 Returns | Approved Refund Amount | `"₦"#,0` | Approved refunds only (excludes pending and rejected). Sale-date basis. |
| 07 Returns | Approved Returns | `#,0` | Number of approved return records. |
| 07 Returns | Average Days to Return | `#,0.0` | Average days between the sale and the return. |
| 07 Returns | Average Refund per Return | `"₦"#,0` | Average refund requested per return record, NGN. |
| 07 Returns | Net Sales After Approved Refunds | `"₦"#,0` | Clearly labelled net-of-returns view: net sales less approved refunds on the same sales. Pending and rejected are not deducted. |
| 07 Returns | Pending Refund Amount | `"₦"#,0` | Refunds awaiting a decision, reported separately. Sale-date basis. |
| 07 Returns | Pending Returns | `#,0` | Number of return records awaiting a decision. |
| 07 Returns | Refund % of Sales | `0.00%` | Approved refunds as a share of net sales for the same sales. |
| 07 Returns | Refund Requested Amount | `"₦"#,0` | All refund requests regardless of status. Sale-date basis. |
| 07 Returns | Rejected Refund Amount | `"₦"#,0` | Rejected refund requests - excluded from approved refunds. Sale-date basis. |
| 07 Returns | Rejected Returns | `#,0` | Number of rejected return records. |
| 07 Returns | Return Rate | `0.0%` | Distinct returned SalesID / distinct SalesID. Cohort view: returns are attributed to the sale date, so the rate is never inflated by returns of sales outside the period. |
| 07 Returns | Return Rate PY | `0.0%` | Return rate for the same sales period last year. |
| 07 Returns | Return Rate YoY Δ | `+0.0%;-0.0%;0.0%` | Change in return rate versus last year, in percentage points. |
| 07 Returns | Return Records | `#,0` | Number of return records. Sale-date basis. |
| 07 Returns | Returned Sales Value | `"₦"#,0` | Original net sales value of transactions that were returned (each sale counted once). |
| 07 Returns | Returned Units | `#,0` | Units returned. |
| 07 Returns\Return-Date Basis | Approved Refunds (Return Date) | `"₦"#,0` | Approved refunds dated by ReturnDate. |
| 07 Returns\Return-Date Basis | Pending Refunds (Return Date) | `"₦"#,0` | Pending refunds dated by ReturnDate. |
| 07 Returns\Return-Date Basis | Refund Requested (Return Date) | `"₦"#,0` | All refund requests dated by ReturnDate. |
| 07 Returns\Return-Date Basis | Rejected Refunds (Return Date) | `"₦"#,0` | Rejected refunds dated by ReturnDate. |
| 07 Returns\Return-Date Basis | Return Records (Return Date) | `#,0` | Return records dated by ReturnDate (activates the inactive ReturnDate relationship and disables the sale-date path). |
| 07 Returns\Return-Date Basis | Returned Units (Return Date) | `#,0` | Units returned, dated by ReturnDate. |
| 08 Labels & Narrative | Executive Headline | `text` | One-sentence executive narrative that reacts to every slicer. |
| 08 Labels & Narrative | Filter Context Label | `text` | Summary of the active category, region and channel filters. |
| 08 Labels & Narrative | KPI ATV YoY Label | `text` | Average transaction value YoY comparison label. |
| 08 Labels & Narrative | KPI Approval Label | `text` | Approval rate label. |
| 08 Labels & Narrative | KPI Customers YoY Label | `text` | Active customers YoY label. |
| 08 Labels & Narrative | KPI Gross Profit YoY Label | `text` | Gross profit YoY comparison label. |
| 08 Labels & Narrative | KPI Margin YoY Label | `text` | Gross margin change label in percentage points. |
| 08 Labels & Narrative | KPI MoM Label | `text` | Month-over-month label. |
| 08 Labels & Narrative | KPI Pending Label | `text` | Pending returns label. |
| 08 Labels & Narrative | KPI QTD Label | `text` | QTD vs prior-year QTD label. |
| 08 Labels & Narrative | KPI Return Rate Label | `text` | Return rate change label (lower is better). |
| 08 Labels & Narrative | KPI Rolling 3M Label | `text` | Rolling three-month average label. |
| 08 Labels & Narrative | KPI Sales YoY Label | `text` | Net sales YoY comparison label for KPI cards. |
| 08 Labels & Narrative | KPI Transactions YoY Label | `text` | Transactions YoY comparison label. |
| 08 Labels & Narrative | KPI Units YoY Label | `text` | Units sold YoY label. |
| 08 Labels & Narrative | KPI YTD Label | `text` | YTD vs prior YTD label. |
| 08 Labels & Narrative | Page Subtitle | `text` | Dynamic page subtitle: period, filter scope and data freshness. |
| 08 Labels & Narrative | Period Label | `text` | Human-readable period in context, e.g. 'Jan – Dec 2025'. |
| 08 Labels & Narrative | Product Detail Title | `text` | Title for the product drill-through page. |
| 08 Labels & Narrative | Store Detail Title | `text` | Title for the store drill-through page. |
| 08 Labels & Narrative | Title Product Scatter | `text` | Dynamic title for the product scatter. |
| 08 Labels & Narrative | Title Profit Bridge | `text` | Dynamic title for the profit bridge waterfall. |
| 08 Labels & Narrative | Title Returns Trend | `text` | Dynamic title for the returns trend (return-date basis). |
| 08 Labels & Narrative | Title Sales Trend | `text` | Dynamic chart title. |
| 08 Labels & Narrative | Title YoY Bridge | `text` | Dynamic title for the YoY contribution waterfall. |
| 08 Labels & Narrative | Tooltip Title | `text` | Header for the report-page tooltip; names the hovered item. |
| 09 Formatting | CF ATV YoY Color (hidden) | `text` | Status colour for ATV YoY. |
| 09 Formatting | CF Customers YoY Color (hidden) | `text` | Status colour for active customers YoY. |
| 09 Formatting | CF Gross Profit YoY Color (hidden) | `text` | Status colour for gross profit YoY. |
| 09 Formatting | CF Growth Bar Color (hidden) | `text` | Bar colour for YoY growth columns (green growth, coral decline). |
| 09 Formatting | CF Margin YoY Color (hidden) | `text` | Status colour for gross margin change. |
| 09 Formatting | CF Margin vs Avg Color (hidden) | `text` | Blue when margin is at or above the selection average, amber when below. |
| 09 Formatting | CF MoM Color (hidden) | `text` | Status colour for MoM growth. |
| 09 Formatting | CF QTD Color (hidden) | `text` | Status colour for QTD growth. |
| 09 Formatting | CF Return Rate Color (hidden) | `text` | Status colour for return rate change (a rise is bad). |
| 09 Formatting | CF Sales YoY Color (hidden) | `text` | Status colour for net sales YoY. |
| 09 Formatting | CF Transactions YoY Color (hidden) | `text` | Status colour for transactions YoY. |
| 09 Formatting | CF Units YoY Color (hidden) | `text` | Status colour for units YoY. |
| 09 Formatting | CF YTD Color (hidden) | `text` | Status colour for YTD growth. |


## 01 Sales

### Category Share %

- Table: FactSales
- Format: `0.0%`
- Depends on: Total Sales
- Logic: Share of net sales across the selected product scope.

```dax
Category Share % =
DIVIDE([Total Sales], CALCULATE([Total Sales], ALLSELECTED(DimProduct)))
```

### Discount Amount

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: -
- Logic: Total discount given, NGN.

```dax
Discount Amount =
SUM(FactSales[DiscountAmountNGN])
```

### Discount Rate %

- Table: FactSales
- Format: `0.0%`
- Depends on: Discount Amount, Gross Sales
- Logic: Discount amount as a share of gross sales.

```dax
Discount Rate % =
DIVIDE([Discount Amount], [Gross Sales])
```

### Gross Sales

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: -
- Logic: Gross sales before discount (Quantity x Unit Price), NGN.

```dax
Gross Sales =
SUM(FactSales[GrossSalesNGN])
```

### Online Sales Share %

- Table: FactSales
- Format: `0.0%`
- Depends on: Total Sales
- Logic: Share of net sales made through the Online channel.

```dax
Online Sales Share % =
DIVIDE(CALCULATE([Total Sales], KEEPFILTERS(FactSales[SalesChannel] = "Online")), [Total Sales])
```

### Sales Share %

- Table: FactSales
- Format: `0.0%`
- Depends on: Total Sales
- Logic: Share of net sales within the current visual selection (all visible items = 100%).

```dax
Sales Share % =
DIVIDE([Total Sales], CALCULATE([Total Sales], ALLSELECTED()))
```

### Total Sales

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: -
- Logic: Net sales (gross sales less discounts), NGN. Labelled 'Net Sales' on the report. Sales and refunds are reported separately.

```dax
Total Sales =
SUM(FactSales[NetSalesNGN])
```


## 02 Profitability

### Cost of Sales

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: -
- Logic: Total cost of goods sold, NGN.

```dax
Cost of Sales =
SUM(FactSales[CostAmountNGN])
```

### Gross Profit

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Cost of Sales, Total Sales
- Logic: Net sales minus cost of sales, NGN.

```dax
Gross Profit =
[Total Sales] - [Cost of Sales]
```

### Gross Profit Margin

- Table: FactSales
- Format: `0.0%`
- Depends on: Gross Profit, Total Sales
- Logic: Gross profit as a share of net sales.

```dax
Gross Profit Margin =
DIVIDE([Gross Profit], [Total Sales])
```

### Gross Profit per Transaction

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Gross Profit, Sales Transactions
- Logic: Average gross profit per sales transaction, NGN.

```dax
Gross Profit per Transaction =
DIVIDE([Gross Profit], [Sales Transactions])
```

### Profit Bridge Value

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Cost of Sales, Discount Amount, Gross Profit, Gross Sales
- Logic: Signed steps for the gross sales to gross profit waterfall; the total equals Gross Profit.

```dax
Profit Bridge Value =
VAR _step = SELECTEDVALUE('Profit Bridge'[Step])
RETURN
    SWITCH(
        TRUE(),
        NOT ISINSCOPE('Profit Bridge'[Step]), [Gross Profit],
        _step = "Gross Sales", [Gross Sales],
        _step = "Discounts", -[Discount Amount],
        _step = "Cost of Sales", -[Cost of Sales]
    )
```


## 03 Volume & Basket

### Average Selling Price

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Total Sales, Units Sold
- Logic: Net sales per unit sold, NGN.

```dax
Average Selling Price =
DIVIDE([Total Sales], [Units Sold])
```

### Average Transaction Value

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Sales Transactions, Total Sales
- Logic: Net sales per transaction, NGN.

```dax
Average Transaction Value =
DIVIDE([Total Sales], [Sales Transactions])
```

### Sales Transactions

- Table: FactSales
- Format: `#,0`
- Depends on: -
- Logic: Distinct sales transactions.

```dax
Sales Transactions =
DISTINCTCOUNT(FactSales[SalesID])
```

### Units Sold

- Table: FactSales
- Format: `#,0`
- Depends on: -
- Logic: Total units sold.

```dax
Units Sold =
SUM(FactSales[Quantity])
```

### Units per Transaction

- Table: FactSales
- Format: `#,0.0`
- Depends on: Sales Transactions, Units Sold
- Logic: Average basket size in units.

```dax
Units per Transaction =
DIVIDE([Units Sold], [Sales Transactions])
```


## 04 Time Intelligence

### ATV PY

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Sales Previous Year, Transactions PY
- Logic: Average transaction value for the same period last year.

```dax
ATV PY =
DIVIDE([Sales Previous Year], [Transactions PY])
```

### ATV YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: ATV PY, Average Transaction Value
- Logic: Year-over-year change in average transaction value.

```dax
ATV YoY % =
VAR _cur = [Average Transaction Value]
VAR _prev = [ATV PY]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Gross Margin PY

- Table: FactSales
- Format: `0.0%`
- Depends on: Gross Profit PY, Sales Previous Year
- Logic: Gross profit margin for the same period last year.

```dax
Gross Margin PY =
DIVIDE([Gross Profit PY], [Sales Previous Year])
```

### Gross Margin YoY Δ

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Gross Margin PY, Gross Profit Margin
- Logic: Change in gross margin versus last year, in percentage points.

```dax
Gross Margin YoY Δ =
IF(ISBLANK([Gross Margin PY]) || ISBLANK([Gross Profit Margin]), BLANK(), [Gross Profit Margin] - [Gross Margin PY])
```

### Gross Profit PY

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Gross Profit, Last Sales Date
- Logic: Gross profit for the same period last year.

```dax
Gross Profit PY =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Gross Profit], SAMEPERIODLASTYEAR(_dates)))
```

### Gross Profit YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Gross Profit, Gross Profit PY
- Logic: Year-over-year gross profit growth.

```dax
Gross Profit YoY % =
VAR _cur = [Gross Profit]
VAR _prev = [Gross Profit PY]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Last Sales Date

- Table: FactSales
- Format: `d mmm yyyy`
- Depends on: -
- Logic: Latest date with sales data. Time-intelligence measures never project beyond it.

```dax
Last Sales Date =
CALCULATE(MAX(FactSales[SalesDate]), REMOVEFILTERS())
```

### Net Sales Growth %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Sales Previous Year, Total Sales
- Logic: Year-over-year net sales growth.

```dax
Net Sales Growth % =
VAR _cur = [Total Sales]
VAR _prev = [Sales Previous Year]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Net Sales YoY Δ

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Sales Previous Year, Total Sales
- Logic: Net sales change versus the same period last year, NGN.

```dax
Net Sales YoY Δ =
IF(ISBLANK([Sales Previous Year]), BLANK(), [Total Sales] - [Sales Previous Year])
```

### Sales MTD

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales month-to-date.

```dax
Sales MTD =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], EOMONTH(_end, -1) + 1, _end)))
```

### Sales MoM %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Sales MTD, Sales Previous Month
- Logic: Month-over-month net sales growth (current month-to-date vs previous full month).

```dax
Sales MoM % =
VAR _cur = [Sales MTD]
VAR _prev = [Sales Previous Month]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Sales PQTD

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales for the same quarter-to-date window one year earlier.

```dax
Sales PQTD =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
VAR _endPY = EDATE(_end, -12)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], DATE(YEAR(_endPY), (QUARTER(_endPY) - 1) * 3 + 1, 1), _endPY)))
```

### Sales PYTD

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales for the same year-to-date window one year earlier.

```dax
Sales PYTD =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
VAR _endPY = EDATE(_end, -12)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], DATE(YEAR(_endPY), 1, 1), _endPY)))
```

### Sales Previous Month

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales for the full month before the current month in context.

```dax
Sales Previous Month =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], EOMONTH(_end, -2) + 1, EOMONTH(_end, -1))))
```

### Sales Previous Year

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales for the same period one year earlier (blank for periods after the last sales date).

```dax
Sales Previous Year =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], SAMEPERIODLASTYEAR(_dates)))
```

### Sales QTD

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales quarter-to-date.

```dax
Sales QTD =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], DATE(YEAR(_end), (QUARTER(_end) - 1) * 3 + 1, 1), _end)))
```

### Sales QTD YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Sales PQTD, Sales QTD
- Logic: Quarter-to-date net sales growth versus the same quarter last year.

```dax
Sales QTD YoY % =
VAR _cur = [Sales QTD]
VAR _prev = [Sales PQTD]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Sales Rolling 3M Avg

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Average monthly net sales over the three months ending at the current period.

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

### Sales YTD

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Last Sales Date, Total Sales
- Logic: Net sales year-to-date, ending at the last date in context (capped at the last sales date).

```dax
Sales YTD =
VAR _ls = [Last Sales Date]
VAR _end = MIN(MAX(DimDate[Date]), _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Total Sales], DATESBETWEEN(DimDate[Date], DATE(YEAR(_end), 1, 1), _end)))
```

### Sales YTD YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Sales PYTD, Sales YTD
- Logic: Year-to-date net sales growth versus prior year-to-date.

```dax
Sales YTD YoY % =
VAR _cur = [Sales YTD]
VAR _prev = [Sales PYTD]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Transactions PY

- Table: FactSales
- Format: `#,0`
- Depends on: Last Sales Date, Sales Transactions
- Logic: Sales transactions for the same period last year.

```dax
Transactions PY =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Sales Transactions], SAMEPERIODLASTYEAR(_dates)))
```

### Transactions YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Sales Transactions, Transactions PY
- Logic: Year-over-year growth in transactions.

```dax
Transactions YoY % =
VAR _cur = [Sales Transactions]
VAR _prev = [Transactions PY]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### Units PY

- Table: FactSales
- Format: `#,0`
- Depends on: Last Sales Date, Units Sold
- Logic: Units sold for the same period last year.

```dax
Units PY =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Units Sold], SAMEPERIODLASTYEAR(_dates)))
```

### Units YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Units PY, Units Sold
- Logic: Year-over-year growth in units sold.

```dax
Units YoY % =
VAR _cur = [Units Sold]
VAR _prev = [Units PY]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```


## 05 Customer

### Active Customers

- Table: FactSales
- Format: `#,0`
- Depends on: -
- Logic: Customers with at least one transaction in context.

```dax
Active Customers =
DISTINCTCOUNT(FactSales[CustomerID])
```

### Active Customers PY

- Table: FactSales
- Format: `#,0`
- Depends on: Active Customers, Last Sales Date
- Logic: Active customers in the same period last year.

```dax
Active Customers PY =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Active Customers], SAMEPERIODLASTYEAR(_dates)))
```

### Active Customers YoY %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Active Customers, Active Customers PY
- Logic: Year-over-year change in active customers.

```dax
Active Customers YoY % =
VAR _cur = [Active Customers]
VAR _prev = [Active Customers PY]
RETURN
    IF(ISBLANK(_cur) || ISBLANK(_prev), BLANK(), DIVIDE(_cur - _prev, _prev))
```

### New Customers

- Table: FactSales
- Format: `#,0`
- Depends on: -
- Logic: Active customers whose first-ever purchase falls inside the period in context.

```dax
New Customers =
VAR _start = MIN(DimDate[Date])
VAR _customers =
    ADDCOLUMNS(
        VALUES(FactSales[CustomerID]),
        "@first", CALCULATE(MIN(FactSales[SalesDate]), ALLEXCEPT(FactSales, FactSales[CustomerID]))
    )
RETURN
    COUNTROWS(FILTER(_customers, [@first] >= _start)) + 0
```

### Repeat Customer Rate

- Table: FactSales
- Format: `0.0%`
- Depends on: Active Customers
- Logic: Share of active customers with more than one transaction in context.

```dax
Repeat Customer Rate =
DIVIDE(COUNTROWS(FILTER(VALUES(FactSales[CustomerID]), CALCULATE(COUNTROWS(FactSales)) > 1)), [Active Customers])
```

### Sales per Customer

- Table: FactSales
- Format: `"₦"#,0`
- Depends on: Active Customers, Total Sales
- Logic: Net sales per active customer, NGN.

```dax
Sales per Customer =
DIVIDE([Total Sales], [Active Customers])
```

### Transactions per Customer

- Table: FactSales
- Format: `#,0.0`
- Depends on: Active Customers, Sales Transactions
- Logic: Average purchase frequency per active customer.

```dax
Transactions per Customer =
DIVIDE([Sales Transactions], [Active Customers])
```


## 06 Product & Store

### Product Sales Rank

- Table: FactSales
- Format: `#,0`
- Depends on: Total Sales
- Logic: Rank of a product by net sales within the current selection.

```dax
Product Sales Rank =
IF(ISINSCOPE(DimProduct[ProductName]), RANKX(ALLSELECTED(DimProduct[ProductName]), [Total Sales], , DESC, DENSE))
```

### Products Sold

- Table: FactSales
- Format: `#,0`
- Depends on: -
- Logic: Distinct products with sales in context.

```dax
Products Sold =
DISTINCTCOUNT(FactSales[ProductID])
```

### Store Sales Rank

- Table: FactSales
- Format: `#,0`
- Depends on: Total Sales
- Logic: Rank of a store by net sales within the current selection.

```dax
Store Sales Rank =
IF(ISINSCOPE(DimStore[StoreName]), RANKX(ALLSELECTED(DimStore[StoreName]), [Total Sales], , DESC, DENSE))
```

### Store Sales vs Avg %

- Table: FactSales
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Total Sales
- Logic: Store net sales relative to the average selected store.

```dax
Store Sales vs Avg % =
IF(ISINSCOPE(DimStore[StoreName]), DIVIDE([Total Sales], AVERAGEX(ALLSELECTED(DimStore[StoreName]), [Total Sales])) - 1)
```


## 07 Returns

### Approval Rate %

- Table: FactReturns
- Format: `0.0%`
- Depends on: Approved Returns, Rejected Returns
- Logic: Approved share of decided returns (pending excluded).

```dax
Approval Rate % =
DIVIDE([Approved Returns], [Approved Returns] + [Rejected Returns])
```

### Approved Refund Amount

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: -
- Logic: Approved refunds only (excludes pending and rejected). Sale-date basis.

```dax
Approved Refund Amount =
CALCULATE(SUM(FactReturns[RefundAmountNGN]), KEEPFILTERS(FactReturns[ReturnStatus] = "Approved"))
```

### Approved Returns

- Table: FactReturns
- Format: `#,0`
- Depends on: -
- Logic: Number of approved return records.

```dax
Approved Returns =
CALCULATE(COUNTROWS(FactReturns), KEEPFILTERS(FactReturns[ReturnStatus] = "Approved"))
```

### Average Days to Return

- Table: FactReturns
- Format: `#,0.0`
- Depends on: -
- Logic: Average days between the sale and the return.

```dax
Average Days to Return =
AVERAGEX(FactReturns, DATEDIFF(RELATED(FactSales[SalesDate]), FactReturns[ReturnDate], DAY))
```

### Average Refund per Return

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Refund Requested Amount, Return Records
- Logic: Average refund requested per return record, NGN.

```dax
Average Refund per Return =
DIVIDE([Refund Requested Amount], [Return Records])
```

### Net Sales After Approved Refunds

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Approved Refund Amount, Total Sales
- Logic: Clearly labelled net-of-returns view: net sales less approved refunds on the same sales. Pending and rejected are not deducted.

```dax
Net Sales After Approved Refunds =
[Total Sales] - [Approved Refund Amount]
```

### Pending Refund Amount

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: -
- Logic: Refunds awaiting a decision, reported separately. Sale-date basis.

```dax
Pending Refund Amount =
CALCULATE(SUM(FactReturns[RefundAmountNGN]), KEEPFILTERS(FactReturns[ReturnStatus] = "Pending"))
```

### Pending Returns

- Table: FactReturns
- Format: `#,0`
- Depends on: -
- Logic: Number of return records awaiting a decision.

```dax
Pending Returns =
CALCULATE(COUNTROWS(FactReturns), KEEPFILTERS(FactReturns[ReturnStatus] = "Pending"))
```

### Refund % of Sales

- Table: FactReturns
- Format: `0.00%`
- Depends on: Approved Refund Amount, Total Sales
- Logic: Approved refunds as a share of net sales for the same sales.

```dax
Refund % of Sales =
DIVIDE([Approved Refund Amount], [Total Sales])
```

### Refund Requested Amount

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: -
- Logic: All refund requests regardless of status. Sale-date basis.

```dax
Refund Requested Amount =
SUM(FactReturns[RefundAmountNGN])
```

### Rejected Refund Amount

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: -
- Logic: Rejected refund requests - excluded from approved refunds. Sale-date basis.

```dax
Rejected Refund Amount =
CALCULATE(SUM(FactReturns[RefundAmountNGN]), KEEPFILTERS(FactReturns[ReturnStatus] = "Rejected"))
```

### Rejected Returns

- Table: FactReturns
- Format: `#,0`
- Depends on: -
- Logic: Number of rejected return records.

```dax
Rejected Returns =
CALCULATE(COUNTROWS(FactReturns), KEEPFILTERS(FactReturns[ReturnStatus] = "Rejected"))
```

### Return Rate

- Table: FactReturns
- Format: `0.0%`
- Depends on: Sales Transactions
- Logic: Distinct returned SalesID / distinct SalesID. Cohort view: returns are attributed to the sale date, so the rate is never inflated by returns of sales outside the period.

```dax
Return Rate =
DIVIDE(DISTINCTCOUNT(FactReturns[SalesID]), [Sales Transactions])
```

### Return Rate PY

- Table: FactReturns
- Format: `0.0%`
- Depends on: Last Sales Date, Return Rate
- Logic: Return rate for the same sales period last year.

```dax
Return Rate PY =
VAR _ls = [Last Sales Date]
VAR _dates = FILTER(VALUES(DimDate[Date]), DimDate[Date] <= _ls)
RETURN
    IF(MIN(DimDate[Date]) > _ls, BLANK(), CALCULATE([Return Rate], SAMEPERIODLASTYEAR(_dates)))
```

### Return Rate YoY Δ

- Table: FactReturns
- Format: `+0.0%;-0.0%;0.0%`
- Depends on: Return Rate, Return Rate PY
- Logic: Change in return rate versus last year, in percentage points.

```dax
Return Rate YoY Δ =
IF(ISBLANK([Return Rate PY]) || ISBLANK([Return Rate]), BLANK(), [Return Rate] - [Return Rate PY])
```

### Return Records

- Table: FactReturns
- Format: `#,0`
- Depends on: -
- Logic: Number of return records. Sale-date basis.

```dax
Return Records =
COUNTROWS(FactReturns)
```

### Returned Sales Value

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Total Sales
- Logic: Original net sales value of transactions that were returned (each sale counted once).

```dax
Returned Sales Value =
CALCULATE([Total Sales], FactReturns)
```

### Returned Units

- Table: FactReturns
- Format: `#,0`
- Depends on: -
- Logic: Units returned.

```dax
Returned Units =
SUM(FactReturns[QuantityReturned])
```


## 07 Returns\Return-Date Basis

### Approved Refunds (Return Date)

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Approved Refund Amount
- Logic: Approved refunds dated by ReturnDate.

```dax
Approved Refunds (Return Date) =
CALCULATE([Approved Refund Amount], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```

### Pending Refunds (Return Date)

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Pending Refund Amount
- Logic: Pending refunds dated by ReturnDate.

```dax
Pending Refunds (Return Date) =
CALCULATE([Pending Refund Amount], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```

### Refund Requested (Return Date)

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Refund Requested Amount
- Logic: All refund requests dated by ReturnDate.

```dax
Refund Requested (Return Date) =
CALCULATE([Refund Requested Amount], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```

### Rejected Refunds (Return Date)

- Table: FactReturns
- Format: `"₦"#,0`
- Depends on: Rejected Refund Amount
- Logic: Rejected refunds dated by ReturnDate.

```dax
Rejected Refunds (Return Date) =
CALCULATE([Rejected Refund Amount], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```

### Return Records (Return Date)

- Table: FactReturns
- Format: `#,0`
- Depends on: Return Records
- Logic: Return records dated by ReturnDate (activates the inactive ReturnDate relationship and disables the sale-date path).

```dax
Return Records (Return Date) =
CALCULATE([Return Records], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```

### Returned Units (Return Date)

- Table: FactReturns
- Format: `#,0`
- Depends on: Returned Units
- Logic: Units returned, dated by ReturnDate.

```dax
Returned Units (Return Date) =
CALCULATE([Returned Units], USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date]), CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE))
```


## 08 Labels & Narrative

### Executive Headline

- Table: FactSales
- Format: `text`
- Depends on: Gross Margin YoY Δ, Gross Profit Margin, Net Sales Growth %, Return Rate, Total Sales
- Logic: One-sentence executive narrative that reacts to every slicer.

```dax
Executive Headline =
VAR _s = [Total Sales]
VAR _g = [Net Sales Growth %]
VAR _m = [Gross Profit Margin]
VAR _mDelta = [Gross Margin YoY Δ]
VAR _topCat = MAXX(TOPN(1, VALUES(DimProduct[Category]), [Total Sales], DESC), DimProduct[Category])
VAR _topShare = DIVIDE(CALCULATE([Total Sales], DimProduct[Category] = _topCat), _s)
VAR _rr = [Return Rate]
RETURN
    IF(ISBLANK(_s), "No sales in the selected scope.",
        "Net sales " & SWITCH(TRUE(), ABS(_s) >= 1e9, "₦" & FORMAT(_s / 1e9, "#,0.00") & "bn", ABS(_s) >= 1e6, "₦" & FORMAT(_s / 1e6, "#,0.0") & "M", ABS(_s) >= 1e3, "₦" & FORMAT(_s / 1e3, "#,0.0") & "K", "₦" & FORMAT(_s, "#,0"))
        & IF(ISBLANK(_g), "", " (" & IF(_g >= 0, "+", "−") & FORMAT(ABS(_g), "0.0%") & " YoY)")
        & " at a " & FORMAT(_m, "0.0%") & " margin"
        & IF(ISBLANK(_mDelta), ". ", " (" & IF(_mDelta >= 0, "+", "−") & FORMAT(ABS(_mDelta) * 100, "0.0") & " pts). ")
        & _topCat & " leads with " & FORMAT(_topShare, "0%") & " of sales; "
        & FORMAT(_rr, "0.0%") & " of transactions returned.")
```

### Filter Context Label

- Table: FactSales
- Format: `text`
- Depends on: -
- Logic: Summary of the active category, region and channel filters.

```dax
Filter Context Label =
VAR _cat = IF(ISFILTERED(DimProduct[Category]), IF(COUNTROWS(VALUES(DimProduct[Category])) > 2, COUNTROWS(VALUES(DimProduct[Category])) & " categories", CONCATENATEX(VALUES(DimProduct[Category]), DimProduct[Category], ", ")), "All categories")
VAR _reg = IF(ISFILTERED(DimStore[Region]), IF(COUNTROWS(VALUES(DimStore[Region])) > 2, COUNTROWS(VALUES(DimStore[Region])) & " regions", CONCATENATEX(VALUES(DimStore[Region]), DimStore[Region], ", ")), "All regions")
VAR _ch = IF(ISFILTERED(FactSales[SalesChannel]), CONCATENATEX(VALUES(FactSales[SalesChannel]), FactSales[SalesChannel], ", ") & " channel", "All channels")
RETURN
    _cat & "  ·  " & _reg & "  ·  " & _ch
```

### KPI ATV YoY Label

- Table: FactSales
- Format: `text`
- Depends on: ATV YoY %
- Logic: Average transaction value YoY comparison label.

```dax
KPI ATV YoY Label =
VAR _g = [ATV YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI Approval Label

- Table: FactReturns
- Format: `text`
- Depends on: Approval Rate %
- Logic: Approval rate label.

```dax
KPI Approval Label =
FORMAT([Approval Rate %], "0%") & " approval rate"
```

### KPI Customers YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Active Customers YoY %
- Logic: Active customers YoY label.

```dax
KPI Customers YoY Label =
VAR _g = [Active Customers YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI Gross Profit YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Gross Profit YoY %
- Logic: Gross profit YoY comparison label.

```dax
KPI Gross Profit YoY Label =
VAR _g = [Gross Profit YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI Margin YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Gross Margin YoY Δ
- Logic: Gross margin change label in percentage points.

```dax
KPI Margin YoY Label =
VAR _g = [Gross Margin YoY Δ]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g) * 100, "0.0") & " pts" & " vs prior year")
```

### KPI MoM Label

- Table: FactSales
- Format: `text`
- Depends on: Sales MoM %
- Logic: Month-over-month label.

```dax
KPI MoM Label =
VAR _g = [Sales MoM %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs previous month")
```

### KPI Pending Label

- Table: FactReturns
- Format: `text`
- Depends on: Pending Returns
- Logic: Pending returns label.

```dax
KPI Pending Label =
FORMAT([Pending Returns], "#,0") & " awaiting decision"
```

### KPI QTD Label

- Table: FactSales
- Format: `text`
- Depends on: Sales QTD YoY %
- Logic: QTD vs prior-year QTD label.

```dax
KPI QTD Label =
VAR _g = [Sales QTD YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs same quarter PY")
```

### KPI Return Rate Label

- Table: FactReturns
- Format: `text`
- Depends on: Return Rate YoY Δ
- Logic: Return rate change label (lower is better).

```dax
KPI Return Rate Label =
VAR _d = [Return Rate YoY Δ]
RETURN
    IF(ISBLANK(_d), "No prior-period comparison", IF(_d > 0, "▲ ", "▼ ") & FORMAT(ABS(_d) * 100, "0.0") & " pts vs prior year")
```

### KPI Rolling 3M Label

- Table: FactSales
- Format: `text`
- Depends on: Sales Rolling 3M Avg
- Logic: Rolling three-month average label.

```dax
KPI Rolling 3M Label =
"3-month average  " & SWITCH(TRUE(), ABS([Sales Rolling 3M Avg]) >= 1e9, "₦" & FORMAT([Sales Rolling 3M Avg] / 1e9, "#,0.00") & "bn", ABS([Sales Rolling 3M Avg]) >= 1e6, "₦" & FORMAT([Sales Rolling 3M Avg] / 1e6, "#,0.0") & "M", ABS([Sales Rolling 3M Avg]) >= 1e3, "₦" & FORMAT([Sales Rolling 3M Avg] / 1e3, "#,0.0") & "K", "₦" & FORMAT([Sales Rolling 3M Avg], "#,0"))
```

### KPI Sales YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Net Sales Growth %
- Logic: Net sales YoY comparison label for KPI cards.

```dax
KPI Sales YoY Label =
VAR _g = [Net Sales Growth %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI Transactions YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Transactions YoY %
- Logic: Transactions YoY comparison label.

```dax
KPI Transactions YoY Label =
VAR _g = [Transactions YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI Units YoY Label

- Table: FactSales
- Format: `text`
- Depends on: Units YoY %
- Logic: Units sold YoY label.

```dax
KPI Units YoY Label =
VAR _g = [Units YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs prior year")
```

### KPI YTD Label

- Table: FactSales
- Format: `text`
- Depends on: Sales YTD YoY %
- Logic: YTD vs prior YTD label.

```dax
KPI YTD Label =
VAR _g = [Sales YTD YoY %]
RETURN
    IF(ISBLANK(_g), "No prior-period comparison", IF(_g >= 0, "▲ ", "▼ ") & FORMAT(ABS(_g), "0.0%") & " vs PYTD")
```

### Page Subtitle

- Table: FactSales
- Format: `text`
- Depends on: Filter Context Label, Last Sales Date, Period Label
- Logic: Dynamic page subtitle: period, filter scope and data freshness.

```dax
Page Subtitle =
[Period Label] & "   |   " & [Filter Context Label] & "   |   Data through " & FORMAT([Last Sales Date], "d mmm yyyy")
```

### Period Label

- Table: FactSales
- Format: `text`
- Depends on: Last Sales Date
- Logic: Human-readable period in context, e.g. 'Jan – Dec 2025'.

```dax
Period Label =
VAR _ls = [Last Sales Date]
VAR _start = MIN(DimDate[Date])
VAR _end = MIN(MAX(DimDate[Date]), _ls)
RETURN
    IF(_start > _ls, "No sales data in period",
        IF(YEAR(_start) = YEAR(_end),
            IF(MONTH(_start) = MONTH(_end), FORMAT(_end, "mmmm yyyy"), FORMAT(_start, "mmm") & " – " & FORMAT(_end, "mmm yyyy")),
            FORMAT(_start, "mmm yyyy") & " – " & FORMAT(_end, "mmm yyyy")))
```

### Product Detail Title

- Table: FactSales
- Format: `text`
- Depends on: -
- Logic: Title for the product drill-through page.

```dax
Product Detail Title =
"Product detail  ·  " & SELECTEDVALUE(DimProduct[ProductName], "Multiple products") & IF(HASONEVALUE(DimProduct[ProductName]), "  (" & SELECTEDVALUE(DimProduct[Category]) & " · " & SELECTEDVALUE(DimProduct[Subcategory]) & " · " & SELECTEDVALUE(DimProduct[Brand]) & ")")
```

### Store Detail Title

- Table: FactSales
- Format: `text`
- Depends on: -
- Logic: Title for the store drill-through page.

```dax
Store Detail Title =
"Store detail  ·  " & SELECTEDVALUE(DimStore[StoreName], "Multiple stores") & IF(HASONEVALUE(DimStore[StoreName]), "  (" & SELECTEDVALUE(DimStore[StoreType]) & " · " & SELECTEDVALUE(DimStore[State]) & " · " & SELECTEDVALUE(DimStore[Region]) & ")")
```

### Title Product Scatter

- Table: FactSales
- Format: `text`
- Depends on: Products Sold
- Logic: Dynamic title for the product scatter.

```dax
Title Product Scatter =
"Product profitability map  ·  " & FORMAT([Products Sold], "#,0") & " products, margin vs net sales"
```

### Title Profit Bridge

- Table: FactSales
- Format: `text`
- Depends on: Gross Profit
- Logic: Dynamic title for the profit bridge waterfall.

```dax
Title Profit Bridge =
"From gross sales to " & SWITCH(TRUE(), ABS([Gross Profit]) >= 1e9, "₦" & FORMAT([Gross Profit] / 1e9, "#,0.00") & "bn", ABS([Gross Profit]) >= 1e6, "₦" & FORMAT([Gross Profit] / 1e6, "#,0.0") & "M", ABS([Gross Profit]) >= 1e3, "₦" & FORMAT([Gross Profit] / 1e3, "#,0.0") & "K", "₦" & FORMAT([Gross Profit], "#,0")) & " gross profit"
```

### Title Returns Trend

- Table: FactSales
- Format: `text`
- Depends on: Pending Refund Amount
- Logic: Dynamic title for the returns trend (return-date basis).

```dax
Title Returns Trend =
"Refunds by return month  ·  " & SWITCH(TRUE(), ABS([Pending Refund Amount]) >= 1e9, "₦" & FORMAT([Pending Refund Amount] / 1e9, "#,0.00") & "bn", ABS([Pending Refund Amount]) >= 1e6, "₦" & FORMAT([Pending Refund Amount] / 1e6, "#,0.0") & "M", ABS([Pending Refund Amount]) >= 1e3, "₦" & FORMAT([Pending Refund Amount] / 1e3, "#,0.0") & "K", "₦" & FORMAT([Pending Refund Amount], "#,0")) & " still pending"
```

### Title Sales Trend

- Table: FactSales
- Format: `text`
- Depends on: Period Label
- Logic: Dynamic chart title.

```dax
Title Sales Trend =
"Net sales vs prior year  ·  " & [Period Label]
```

### Title YoY Bridge

- Table: FactSales
- Format: `text`
- Depends on: Net Sales YoY Δ
- Logic: Dynamic title for the YoY contribution waterfall.

```dax
Title YoY Bridge =
VAR _d = [Net Sales YoY Δ]
RETURN
    IF(ISBLANK(_d), "Net sales change by category (no prior year in scope)",
        "Which categories drove the " & IF(_d >= 0, "+", "−") & SWITCH(TRUE(), ABS(ABS(_d)) >= 1e9, "₦" & FORMAT(ABS(_d) / 1e9, "#,0.00") & "bn", ABS(ABS(_d)) >= 1e6, "₦" & FORMAT(ABS(_d) / 1e6, "#,0.0") & "M", ABS(ABS(_d)) >= 1e3, "₦" & FORMAT(ABS(_d) / 1e3, "#,0.0") & "K", "₦" & FORMAT(ABS(_d), "#,0")) & " YoY change?")
```

### Tooltip Title

- Table: FactSales
- Format: `text`
- Depends on: -
- Logic: Header for the report-page tooltip; names the hovered item.

```dax
Tooltip Title =
SWITCH(
    TRUE(),
    HASONEVALUE(DimProduct[ProductName]), SELECTEDVALUE(DimProduct[ProductName]),
    HASONEVALUE(DimStore[StoreName]), SELECTEDVALUE(DimStore[StoreName]),
    HASONEVALUE(DimDate[Month Year]), SELECTEDVALUE(DimDate[Month Year]),
    HASONEVALUE(DimProduct[Category]), SELECTEDVALUE(DimProduct[Category]),
    HASONEVALUE(DimStore[Region]), SELECTEDVALUE(DimStore[Region]) & " region",
    HASONEVALUE(DimCustomer[Segment]), SELECTEDVALUE(DimCustomer[Segment]) & " customers",
    "Performance snapshot"
)
```


## 09 Formatting

### CF ATV YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: ATV YoY %
- Logic: Status colour for ATV YoY.

```dax
CF ATV YoY Color =
VAR _g = [ATV YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Customers YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Active Customers YoY %
- Logic: Status colour for active customers YoY.

```dax
CF Customers YoY Color =
VAR _g = [Active Customers YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Gross Profit YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Gross Profit YoY %
- Logic: Status colour for gross profit YoY.

```dax
CF Gross Profit YoY Color =
VAR _g = [Gross Profit YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Growth Bar Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Net Sales Growth %
- Logic: Bar colour for YoY growth columns (green growth, coral decline).

```dax
CF Growth Bar Color =
VAR _g = [Net Sales Growth %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Margin YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Gross Margin YoY Δ
- Logic: Status colour for gross margin change.

```dax
CF Margin YoY Color =
VAR _g = [Gross Margin YoY Δ]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Margin vs Avg Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Gross Profit Margin
- Logic: Blue when margin is at or above the selection average, amber when below.

```dax
CF Margin vs Avg Color =
VAR _m = [Gross Profit Margin]
VAR _avg = CALCULATE([Gross Profit Margin], ALLSELECTED())
RETURN
    IF(ISBLANK(_m), "#8C9AB5", IF(_m >= _avg, "#5B8CFF", "#F5B65B"))
```

### CF MoM Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Sales MoM %
- Logic: Status colour for MoM growth.

```dax
CF MoM Color =
VAR _g = [Sales MoM %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF QTD Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Sales QTD YoY %
- Logic: Status colour for QTD growth.

```dax
CF QTD Color =
VAR _g = [Sales QTD YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Return Rate Color

- Table: FactReturns
- Format: `text` · hidden
- Depends on: Return Rate YoY Δ
- Logic: Status colour for return rate change (a rise is bad).

```dax
CF Return Rate Color =
VAR _g = [Return Rate YoY Δ]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#FF6B7A", "#2DD4A3"))
```

### CF Sales YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Net Sales Growth %
- Logic: Status colour for net sales YoY.

```dax
CF Sales YoY Color =
VAR _g = [Net Sales Growth %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Transactions YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Transactions YoY %
- Logic: Status colour for transactions YoY.

```dax
CF Transactions YoY Color =
VAR _g = [Transactions YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF Units YoY Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Units YoY %
- Logic: Status colour for units YoY.

```dax
CF Units YoY Color =
VAR _g = [Units YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```

### CF YTD Color

- Table: FactSales
- Format: `text` · hidden
- Depends on: Sales YTD YoY %
- Logic: Status colour for YTD growth.

```dax
CF YTD Color =
VAR _g = [Sales YTD YoY %]
RETURN
    IF(ISBLANK(_g), "#8C9AB5", IF(_g >= 0, "#2DD4A3", "#FF6B7A"))
```
