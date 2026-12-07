# E-Commerce Order Data Auditing & Cleaning Pipeline (Python)

## Project Overview
Built an end-to-end data auditing and cleaning pipeline in Python (Pandas) to transform a messy 1,000-row e-commerce order dataset into a verified, analysis-ready dataset of 924 records.

## Key Data Issues Identified & Resolved
- **Deduplication:** Identified and removed 40 exact duplicate `order_id` entries (`keep='first'`).
- **Missing Value Handling:**
  - Standardized `region` casing/whitespace and imputed 16 missing values as `'unknown'`.
  - Removed 24 records missing critical `quantity` values and imputed 20 missing `discount_pct` values.
  - Cross-verified 105 remaining `delivery_date` nulls against `order_status`—confirming they belong strictly to `In Transit` (59) and `Cancelled` (46) orders, with 0 missing dates for `Delivered` orders.
- **Outlier & Anomaly Quarantine:** Quarantined 6 negative quantity entries (`-2.0`) and 6 extreme 25x unit price spikes (up to ₹162,500) into a separate audit exception log rather than silently overwriting financial metrics.
- **Date Standardization:** Parsed mixed date formats into `datetime64` and verified 0 logical date anomalies (`delivery_date < order_date`).

## Repository Structure
- `Data_Cleaning_2.ipynb` — Complete Python/Pandas audit and cleaning notebook
- `ecommerce_orders_1000_raw.xlsx` — Raw input dataset (1,000 records)
- `ecommerce_orders_cleaned.xlsx` — Final validated dataset (924 records)

## Tools Used
- Python 3, Pandas, NumPy, Google Colab, Microsoft Excel
