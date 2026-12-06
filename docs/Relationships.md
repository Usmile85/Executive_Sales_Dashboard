# Relationships

| Name | From (many) | To (one) | Active | Direction | Status | Confidence | Evidence |
|---|---|---|---|---|---|---|---|
| FactSales_SalesDate_DimDate | FactSales[SalesDate] | DimDate[Date] | yes | single | auto_approved | 1.00 | ev_containment_1 |
| FactSales_Product_DimProduct | FactSales[ProductID] | DimProduct[ProductID] | yes | single | auto_approved | 1.00 | ev_containment_2 |
| FactSales_Customer_DimCustomer | FactSales[CustomerID] | DimCustomer[CustomerID] | yes | single | auto_approved | 1.00 | ev_containment_3 |
| FactSales_Store_DimStore | FactSales[StoreID] | DimStore[StoreID] | yes | single | auto_approved | 1.00 | ev_containment_4 |
| FactReturns_Sales_FactSales | FactReturns[SalesID] | FactSales[SalesID] | yes | single | approved | 1.00 |  |
| FactReturns_ReturnDate_DimDate | FactReturns[ReturnDate] | DimDate[Date] | no (USERELATIONSHIP) | single | approved | 1.00 |  |

## Filter propagation (2026-12-05)

- Dimension filters reach `FactReturns` through `FactReturns[SalesID] → FactSales[SalesID]`, so every product, store, customer and channel filter applies to returns via the original sale.
- Date filters reach returns by **sale date** by default (cohort view). Return-date measures use
  `USERELATIONSHIP(FactReturns[ReturnDate], DimDate[Date])` together with `CROSSFILTER(FactSales[SalesDate], DimDate[Date], NONE)`,
  which leaves exactly one date path to `FactReturns`.
- Verified on 2025 data: sale-date basis 53 returns, return-date basis 55 returns; across all years both total 125.
- The disconnected `Profit Bridge` table has no relationships by design.
- No relationship was added, removed or changed during the upgrade.
