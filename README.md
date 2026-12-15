# Dirty Cafe Sales: Data Cleaning and Analysis

Cleaning and analysis of a messy dataset of **10,000 cafe transactions from 2023** in Excel, ending with a sales dashboard.

## Project goal

Find the problems in the raw data, fix them with documented rules, and analyze sales by item, month, location and payment method.

## The data

Each row is one transaction: `Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`.

Missing or invalid values (blank, `ERROR` or `UNKNOWN`) in the raw data:

| Column | Problem rows |
|---|---|
| Item | 969 |
| Quantity | 479 |
| Price Per Unit | 533 |
| Total Spent | 502 |
| Payment Method | 3,178 |
| Location | 3,961 |
| Transaction Date | 460 |

## Cleaning rules

| Issue | Column | Fix |
|---|---|---|
| Missing item | Item | Inferred from `Price Per Unit`; otherwise set to `Unknown` |
| Missing quantity | Quantity | `Total Spent / Price Per Unit` |
| Missing price | Price Per Unit | `Total Spent / Quantity` |
| Missing total | Total Spent | `Price Per Unit * Quantity` |
| Wrong value (`9.04`) | Total Spent | Recalculated as `Price Per Unit * Quantity` |
| Missing value | Payment Method, Location | Grouped under `Unknown` |
| Missing date | Transaction Date | Could not be recovered |
| New column | Month | Added from the transaction date |

## Results

- Total revenue: **89,303.92** across 10,000 transactions.
- Top items by revenue: **Salad** (19,113), **Sandwich** (13,752) and **Smoothie** (13,362). The lowest is **Cookie** (3,616).
- Monthly revenue is steady, between about 6,650 (February) and 7,360 (June). Transactions with an unrecoverable date account for 4,173.50.
- Payment methods are evenly split among known values (digital wallet 2,291, credit card 2,273, cash 2,258), but **31.8%** of transactions have no payment method recorded.
- Location is split almost equally between takeaway (3,022) and in-store (3,017), with **39.6%** unknown.

## Workbook contents

`analysis/cafe_sales_analysis.xlsx` has five sheets: the raw data, a summary of issues and fixes, the cleaned data, pivot tables, and the dashboard.

## Repository structure

```
analysis/   Excel workbook (raw data, cleaning log, clean data, pivots, dashboard)
```

## Tools

Microsoft Excel (data cleaning, formulas, pivot tables, slicers and charts).
