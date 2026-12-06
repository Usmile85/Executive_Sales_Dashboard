# Approval trail

| Decision | Kind | Ref | Origin | Confidence | Status | Reviewer | Evidence |
|---|---|---|---|---|---|---|---|
| D-REL-FactSales_Customer_DimCustomer | relationship | FactSales_Customer_DimCustomer | deterministic | 1.00 | auto_approved | engine | ev_containment_3 |
| D-REL-FactSales_Product_DimProduct | relationship | FactSales_Product_DimProduct | deterministic | 1.00 | auto_approved | engine | ev_containment_2 |
| D-REL-FactSales_SalesDate_DimDate | relationship | FactSales_SalesDate_DimDate | deterministic | 1.00 | auto_approved | engine | ev_containment_1 |
| D-REL-FactSales_Store_DimStore | relationship | FactSales_Store_DimStore | deterministic | 1.00 | auto_approved | engine | ev_containment_4 |

## Evidence

- `ev_containment_1` (containment): FactSales[SalesDate] -> DimDate[Date]: 5000/5000 child values found in parent; parent key unique=True; null child values=0.
- `ev_containment_2` (containment): FactSales[ProductID] -> DimProduct[ProductID]: 5000/5000 child values found in parent; parent key unique=True; null child values=0.
- `ev_containment_3` (containment): FactSales[CustomerID] -> DimCustomer[CustomerID]: 5000/5000 child values found in parent; parent key unique=True; null child values=0.
- `ev_containment_4` (containment): FactSales[StoreID] -> DimStore[StoreID]: 5000/5000 child values found in parent; parent key unique=True; null child values=0.
- `ev_uniqueness_1` (uniqueness): FactSales grain ['SalesID']: 5000 rows, 0 duplicate keys.
