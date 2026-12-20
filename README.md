# E-Commerce Retail Sales & Customer Retention Analysis (2026)

End-to-end data analysis project built with **Python (Pandas, NumPy, Matplotlib)** and **SQL (sqlite3)** analyzing 5,060 raw e-commerce orders and 1,800 customer records.

## Key Highlights
- **Data Cleaning (Pandas):** Deduplicated 60 repeat orders, standardized mixed date formats and category labels, imputed missing unit prices and discounts, and flagged 300 bulk outliers using the IQR rule.
- **SQL Business Analysis:** Used CTEs, INNER/LEFT JOINs, HAVING, and window functions (LAG, DENSE_RANK) to analyze MoM revenue growth, category share, top cities, inactive 0-order signups, and #1 products per category.
- **Key Insights:** Electronics & Home & Kitchen drive **67.0%** of net revenue; August saw a **-17.8% MoM** dip driven by order volume; **19.2%** of registered signups have 0 completed orders.
