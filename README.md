# Superstore Sales Performance Dashboard

An interactive Power BI dashboard analyzing sales, profit, and regional performance for a retail superstore, built to answer a core business question: **where should the business focus effort next quarter?**

![Dashboard Screenshot](dashboard-screenshot.png)

## Business Question

Which product categories, regions, and time periods drive the most revenue and profit — and where should the business focus attention to sustain growth?

## Dataset

- **Source:** [Sample Superstore Dataset (Kaggle)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- ~10,000 retail orders (2014–2017) with sales, profit, category, region, and customer data

## Tools

- **Power BI Desktop** — data modeling, visualization, dashboard design

## Approach

1. Imported and validated the raw CSV data (confirmed correct data types for dates and numeric fields)
2. Defined 3 core KPIs: Total Revenue, Total Profit, Total Orders
3. Built category and regional breakdown charts to identify performance gaps
4. Built a year-over-year monthly trend line to isolate seasonality from overall growth
5. Designed the layout and visuals for a non-technical business audience

## Key Findings

- **Technology** is the leading product category by revenue, followed by Furniture and Office Supplies
- **West** and **East** regions significantly outperform **Central** and **South** in total sales
- Overall profit margin sits at roughly **12.4%** (Total Profit ÷ Total Revenue)
- Sales show a consistent **year-end spike** across multiple years, pointing to a seasonal pattern (likely holiday-driven) rather than random growth

## Recommendation

Given the regional and seasonal patterns, marketing and inventory planning should prioritize the **West/East regions** and scale up ahead of the **Q4 seasonal peak**, while investigating why Central and South underperform relative to order volume.

## Files

- `superstore-dashboard.pbix` — the full interactive Power BI file (open in [Power BI Desktop](https://www.microsoft.com/en-us/power-platform/products/power-bi/downloads), free) to explore filters and drill-downs
- `dashboard-screenshot.png` — static preview of the dashboard

## Notes

This dashboard uses Power BI's default cross-filtering — clicking any bar or category filters the entire page live, letting a viewer explore how KPIs shift for a specific region or category.
