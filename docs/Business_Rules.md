# Business rules and assumptions


## Assumptions

- currency: Nigerian Naira, per business requirements. (verified: True)

## Reporting rules (implemented in DAX)

- Net sales = Gross sales − Discounts (verified: 0 of 5,000 rows violate this). Gross profit = Net sales − Cost of sales.
- Sales and returns are shown separately. Refunds are never subtracted from net sales except in the explicitly labelled `Net Sales After Approved Refunds`.
- Approved refunds exclude Pending and Rejected; Pending is reported separately; Approval rate = Approved / (Approved + Rejected).
- Return rate = distinct returned SalesID / distinct SalesID, attributed to the **sale date** (cohort). Return-date views are labelled "Return-Date Basis".
- Time intelligence is capped at the last sales date (31 Dec 2025); periods after it return blank rather than zero.
- The report's Fiscal year slicer is single-select and defaults to the latest full year (2025), so year-over-year comparisons are always like-for-like.
- Customer value tiers rank customers by lifetime net sales: top 20%, next 30%, bottom 50%.
