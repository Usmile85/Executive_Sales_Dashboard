# Validation report

45/45 checks passed.

| Check | Expected | Actual | Status | Detail |
|---|---|---|---|---|
| IR structural validation | True | True | PASS |  |
| no unapproved decisions | True | True | PASS |  |
| stg_Sales_Raw: M structure | True | True | PASS |  |
| stg_Sales_Clean: M structure | True | True | PASS |  |
| stg_Product_Raw: M structure | True | True | PASS |  |
| stg_Product_Clean: M structure | True | True | PASS |  |
| stg_Customer_Raw: M structure | True | True | PASS |  |
| stg_Customer_Clean: M structure | True | True | PASS |  |
| stg_Store_Raw: M structure | True | True | PASS |  |
| stg_Store_Clean: M structure | True | True | PASS |  |
| stg_Returns_Raw: M structure | True | True | PASS |  |
| stg_Returns_Clean: M structure | True | True | PASS |  |
| DimProduct: columns present | True | True | PASS |  |
| DimProduct[ProductID] unique and non-null | True | True | PASS |  |
| DimProduct: M structure | True | True | PASS |  |
| DimCustomer: columns present | True | True | PASS |  |
| DimCustomer[CustomerID] unique and non-null | True | True | PASS |  |
| DimCustomer: M structure | True | True | PASS |  |
| DimStore: columns present | True | True | PASS |  |
| DimStore[StoreID] unique and non-null | True | True | PASS |  |
| DimStore: M structure | True | True | PASS |  |
| FactSales: columns present | True | True | PASS |  |
| FactSales grain ['SalesID'] unique | True | True | PASS | 0 duplicate keys |
| FactSales: M structure | True | True | PASS |  |
| DimDate: columns present | True | True | PASS |  |
| DimDate[Date] unique and non-null | True | True | PASS |  |
| DimDate: M structure | True | True | PASS |  |
| FactReturns: columns present | True | True | PASS |  |
| FactReturns grain ['ReturnID'] unique | True | True | PASS | 0 duplicate keys |
| FactReturns: M structure | True | True | PASS |  |
| relationship FactSales_SalesDate_DimDate: no orphans | True | True | PASS | 0 orphan values |
| relationship FactSales_SalesDate_DimDate: single direction, many-to-one | True | True | PASS |  |
| relationship FactSales_Product_DimProduct: no orphans | True | True | PASS | 0 orphan values |
| relationship FactSales_Product_DimProduct: single direction, many-to-one | True | True | PASS |  |
| relationship FactSales_Customer_DimCustomer: no orphans | True | True | PASS | 0 orphan values |
| relationship FactSales_Customer_DimCustomer: single direction, many-to-one | True | True | PASS |  |
| relationship FactSales_Store_DimStore: no orphans | True | True | PASS | 0 orphan values |
| relationship FactSales_Store_DimStore: single direction, many-to-one | True | True | PASS |  |
| relationship FactReturns_Sales_FactSales: no orphans | True | True | PASS | 0 orphan values |
| relationship FactReturns_Sales_FactSales: single direction, many-to-one | True | True | PASS |  |
| relationship FactReturns_ReturnDate_DimDate: no orphans | True | True | PASS | 0 orphan values |
| relationship FactReturns_ReturnDate_DimDate: single direction, many-to-one | True | True | PASS |  |
| DimDate: contiguous daily dates | True | True | PASS |  |
| DimDate covers FactSales[SalesDate] | True | True | PASS |  |
| DimDate covers FactReturns[ReturnDate] | True | True | PASS |  |

## Upgrade validation (2026-12-05)

Executive dashboard upgrade. Expected values were computed independently from the raw CSVs in `Data/Raw` (Python); actual values were queried from the refreshed model in Power BI Desktop (DAX). Context: `DimDate[Year] = 2025` unless stated.

### Measures

| Check | Expected (CSV) | Actual (DAX) | Status |
|---|---|---|---|
| Net sales (Total Sales) | 1,151,404,379.01 | 1,151,404,379.01 | PASS |
| Gross sales | 1,239,307,582.98 | 1,239,307,582.98 | PASS |
| Discount amount | 87,903,203.97 | 87,903,203.97 | PASS |
| Cost of sales | 846,396,721.66 | 846,396,721.66 | PASS |
| Gross profit | 305,007,657.35 | 305,007,657.35 | PASS |
| Gross profit margin | 26.490% | 26.490% | PASS |
| Profit bridge total = gross profit | 305,007,657.35 | 305,007,657.35 | PASS |
| Sales transactions / units | 2,487 / 10,014 | 2,487 / 10,014 | PASS |
| Sales previous year (2024) | 1,178,146,062.40 | 1,178,146,062.40 | PASS |
| Net sales growth % | −2.27% | −2.27% | PASS |
| Sales QTD / PQTD (Q4) | 291,790,577.27 / 301,179,361.11 | same | PASS |
| Sales MTD (Dec) / previous month (Nov) | 91,741,796.44 / 108,044,729.95 | same | PASS |
| Rolling 3-month average (Oct–Dec) | 97,263,525.76 | 97,263,525.76 | PASS |
| Month context Jan–Mar 2025 (PM, MoM, YTD, PY) | consistent month-by-month | consistent | PASS |
| Active / new customers | 639 / 14 | 639 / 14 | PASS |
| Repeat customer rate | 93.11% | 93.11% | PASS |
| Online sales share | 50.22% | 50.22% | PASS |
| Return records (sale-date) | 53 | 53 | PASS |
| Return rate (sale-date) 2025 / 2024 | 2.131% / 2.865% | 2.131% / 2.865% | PASS |
| Approved / pending / rejected refunds | 7,792,425.91 / 5,732,951.95 / 676,557.24 | same | PASS |
| Returned units | 137 | 137 | PASS |
| Approval rate | 84.21% | 84.21% | PASS |
| Average days to return | 15.72 | 15.72 | PASS |
| Returned sales value | 21,803,377.13 | 21,803,377.13 | PASS |
| Return records (return-date) | 55 | 55 | PASS |
| Refunds by status (return-date) | 8,349,291.24 / 6,300,234.88 / 636,607.58 | same | PASS |

### Filter propagation and double counting

| Check | Result | Status |
|---|---|---|
| Sum of category net sales = total net sales (2025) | 1,151.4M = 1,151.4M | PASS |
| Sum of category YoY Δ = total YoY Δ | −26.74M = −26.74M | PASS |
| Category return records sum to total (sale-date / return-date) | 53 / 55 | PASS |
| Returns reconcile across bases, all years | 72 + 53 = 125; 68 + 55 + 2 = 125 | PASS |
| Each SalesID returned at most once | max 1 | PASS |
| Net sales = gross − discount, row level | 0 violations / 5,000 | PASS |
| Periods after last sales date return blank (2026) | sales, PY, YTD blank; 2 return-date records shown | PASS |
| Customer value tiers | 130 / 195 / 325 customers (20% / 30% / 50%) | PASS |

### Report definition

| Check | Result | Status |
|---|---|---|
| `powerbi-report-author validate` | 0 errors; warnings: dropdown slicer header height, offline schema fetch | PASS |
| Pages render with data (Desktop screenshots) | 5 pages + 2 drill-through + 1 tooltip | PASS |
| Page navigation (Ctrl+click in Desktop) | navigates, active state follows | PASS |
| Slicer sync across pages (region, channel) | filter applied on every page | PASS |
| Power Query transformations | unchanged | PASS |
| Star schema / relationships | unchanged | PASS |

Known cosmetic item: the weekday × month heatmap on Sales Trends needs a short horizontal scroll to reach its Total column.
