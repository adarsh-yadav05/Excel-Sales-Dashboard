# Excel Sales Dashboard

A simple, clean **Microsoft Excel Sales Dashboard** for **E-Commerce Items Sale Analysis**, covering **120 retail orders** across **Jan 2026 – Dec 2026** with all values formatted in **Indian Rupees (₹)**.

## Overview

| Metric | Value |
| :--- | :--- |
| Total Sales | ₹501,181 |
| Total Profit | ₹193,323 (38.6% margin) |
| Total Orders | 120 |
| Total Units Sold | 219 |
| Average Order Value | ₹4,177 |

## Files in This Repository

- **`Basic_Sales_Dashboard.xlsx`** — Main Excel workbook (3 sheets: `Dashboard`, `Summary`, `Sales_Data`).
- **`Basic_Dashboard_Preview.pdf`** — One-page landscape PDF export of the dashboard.
- **`basic_sales.csv`** — Source dataset (120 retail orders).

## Workbook Structure

1. **`Dashboard`** — Single-page summary featuring:
   - **4 KPI Cards** (`Total Sales`, `Total Profit`, `Total Orders`, `Avg Order Value`) powered by `SUM`, `COUNTA`, and `AVERAGE`.
   - **Monthly Sales (₹) — 2026** line chart.
   - **Sales Share by Region** pie chart (`North`, `South`, `East`, `West`).
   - **Sales by Category (₹)** horizontal bar chart (`Electronics`, `Clothing`, `Home & Kitchen`, `Beauty`).
   - **Payment Mode Summary** table (`UPI`, `Card`, `Cash on Delivery`).
2. **`Summary`** — Calculation tables built with basic `SUMIF`, `COUNTIF`, and `SUM` formulas that drive every chart automatically.
3. **`Sales_Data`** — 120 retail orders across major Indian cities (Delhi, Jaipur, Lucknow, Bengaluru, Hyderabad, Chennai, Mumbai, Pune, Ahmedabad, Kolkata, Bhubaneswar, Patna) with `Sales = Qty × Unit Price` and `Profit = Sales − Cost`.

## Key Highlights

- **Electronics** leads revenue with **₹261,642**, followed by **Clothing** (₹104,643), **Home & Kitchen** (₹83,657), and **Beauty** (₹51,239).
- **UPI** is the most popular payment mode with **55 orders (45.7% of sales)**, ahead of **Card** (27.5%) and **Cash on Delivery** (26.8%).
- **West** and **South** contribute the largest share of regional sales (**57%** combined).

## How to Use

1. Download and open `Basic_Sales_Dashboard.xlsx` in Microsoft Excel.
2. Browse the `Dashboard` tab for the visual overview.
3. To update the dashboard, edit or add rows in `Sales_Data` (extend the ranges in `Summary` if adding past row 121) and all KPIs and charts update automatically.
