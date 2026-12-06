# Data dictionary - RetailOps

IR schema version 1.0.

## DimProduct (dimension)

Product dimension - one row per ProductID.

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| ProductID | Text | PK |  |  | none |
| ProductName | Text |  |  |  | none |
| Category | Text |  |  |  | none |
| Subcategory | Text |  |  |  | none |
| Brand | Text |  |  |  | none |
| IsActive | Text |  |  |  | none |

## DimCustomer (dimension)

Customer dimension - one row per CustomerID.

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| CustomerID | Text | PK |  |  | none |
| CustomerName | Text |  |  |  | none |
| Segment | Text |  |  |  | none |
| State | Text |  |  |  | none |
| JoinDate | Date |  |  | yyyy-MM-dd | none |

## DimStore (dimension)

Store dimension - one row per StoreID.

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| StoreID | Text | PK |  |  | none |
| StoreName | Text |  |  |  | none |
| State | Text |  |  |  | none |
| Region | Text |  |  |  | none |
| StoreType | Text |  |  |  | none |

## FactSales (fact)

Sales fact - one row per sales transaction line (SalesID).

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| SalesID | Text | PK | yes |  | none |
| SalesDate | Date |  | yes | yyyy-MM-dd | none |
| ProductID | Text |  | yes |  | none |
| CustomerID | Text |  | yes |  | none |
| StoreID | Text |  | yes |  | none |
| Quantity | Whole number |  | yes | #,##0 | sum |
| UnitPriceNGN | Fixed decimal |  | yes | #,##0.00 | none |
| DiscountRate | Decimal |  | yes | 0% | none |
| GrossSalesNGN | Fixed decimal |  | yes | #,##0.00 | sum |
| DiscountAmountNGN | Fixed decimal |  | yes | #,##0.00 | sum |
| NetSalesNGN | Fixed decimal |  | yes | #,##0.00 | sum |
| CostAmountNGN | Fixed decimal |  | yes | #,##0.00 | sum |
| PaymentMethod | Text |  |  |  | none |
| SalesChannel | Text |  |  |  | none |

## DimDate (date)

Calendar dimension. SalesDate is the active role; ReturnDate is a separate inactive role.

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| Date | Date | PK |  | yyyy-MM-dd | none |
| Year | Whole number |  |  | 0 | none |
| Quarter Number | Whole number |  | yes | 0 | none |
| Quarter | Text |  |  |  | none |
| Year Quarter Number | Whole number |  | yes | 0 | none |
| Year Quarter | Text |  |  |  | none |
| Month Number | Whole number |  | yes | 0 | none |
| Month | Text |  |  |  | none |
| Month Short | Text |  |  |  | none |
| Year Month Number | Whole number |  | yes | 0 | none |
| Year Month | Text |  |  |  | none |
| Day of Month | Whole number |  |  | 0 | none |
| Weekday Number | Whole number |  | yes | 0 | none |
| Weekday | Text |  |  |  | none |
| Is Weekend | True/False |  |  |  | none |

## FactReturns (fact)

Returns fact - one row per return record (ReturnID).

| Column | Type | Key | Hidden | Format | Summarise |
|---|---|---|---|---|---|
| ReturnID | Text | PK |  |  | none |
| SalesID | Text |  |  |  | none |
| ReturnDate | Date |  |  |  | none |
| QuantityReturned | Whole number |  |  | 0 | sum |
| RefundAmountNGN | Fixed decimal |  |  |  | sum |
| ReturnReason | Text |  |  |  | none |
| ReturnStatus | Text |  |  |  | none |

## Model additions (2026-12-05)

Calculated objects added during the executive dashboard upgrade. No Power Query step was changed.

### DimDate - calculated columns

| Column | Type | Hidden | Definition |
|---|---|---|---|
| Month Year | Text | | `FORMAT(DimDate[Date], "mmm yyyy")`, sorted by `Year Month Number` |
| Is Sales Period | Boolean | yes | `DimDate[Date] <= MAX(FactSales[SalesDate])`; used as a visual filter so trends stop at the last sales date |

### DimCustomer - calculated columns

| Column | Type | Hidden | Definition |
|---|---|---|---|
| Lifetime Net Sales | Decimal | yes | Lifetime net sales of the customer (row-level `SUMX` over FactSales, no context transition) |
| Value Tier Order | Whole number | yes | 1 = top 20% of customers by lifetime net sales, 2 = next 30%, 3 = bottom 50% (`RANKX`) |
| Value Tier | Text | | "Top 20%", "Next 30%", "Bottom 50%"; sorted by `Value Tier Order` |

### FactReturns - visibility

`ReturnID` and `SalesID` are now hidden (technical keys).

### Profit Bridge (calculated table, disconnected)

| Column | Type | Hidden | Definition |
|---|---|---|---|
| Step | Text | | Gross Sales, Discounts, Cost of Sales |
| Step Order | Whole number | yes | 1-3, sort order for `Step` |

Source: `DATATABLE(...)`. Not related to any table; drives the gross sales → gross profit waterfall through `[Profit Bridge Value]`.
