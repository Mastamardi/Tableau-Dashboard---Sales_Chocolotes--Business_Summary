# Product Sales & Business Insights Dashboards (Tableau)

## Overview / Introduction
This repository contains interactive Tableau dashboards designed to analyze product sales performance and provide actionable business insights. The dashboards help stakeholders quickly understand revenue trends, category performance, top/bottom products, and key KPIs over time. The primary goals are to:
- Monitor sales and profitability across products, categories, and time periods
- Identify growth opportunities and underperforming segments
- Enable data‑driven decisions through intuitive visual exploration

## Features
- **Sales Performance KPIs**: Track total sales, profit, quantity, and margins at a glance
- **Time Series Analysis**: View trends by day/week/month to spot seasonality and momentum
- **Category & Product Breakdown**: Drill into categories, subcategories, and individual products to compare performance
- **Geographic/Segment Views (if applicable)**: Explore performance by region, customer segment, or channel
- **Top/Bottom Analysis**: Identify best and worst performers using ranked views
- **Interactive Filters**: Slice by date range, product category, region, and more to answer specific questions quickly
- **Clear Visual Design**: Consistent color scales, labels, and tooltips for easy interpretation

## Technologies Used
- **Tableau Desktop / Tableau Public** (dashboard authoring and interactive visuals)
- **Excel (XLSX)** as the data source (e.g., `sample-data-10mins.xlsx`)
- **Tableau Workbook** (`.twb`) files for the dashboard definitions

## Setup Instructions
Follow these steps to run or replicate the dashboards locally:
1. **Install Tableau**
   - Tableau Desktop (licensed) or Tableau Public (free). Ensure you have a compatible version.
2. **Clone or Download this Repository**
   - Clone: `git clone <your-repo-url>`
   - Or download the ZIP and extract it.
3. **Open the Workbook**
   - Launch Tableau and open `Product Sales Analysis.twb` (or `Sales_Chocolates.twb` as applicable).
4. **Connect the Data Source**
   - If prompted, update the data connection to point to `sample-data-10mins.xlsx` in this project folder.
   - Verify field mappings and data types are correctly recognized.
5. **Refresh & Validate**
   - Click Refresh to load data.
   - Confirm that the dashboards render without data source errors.

Optional for sharing:
- Publish to **Tableau Public** or a **Tableau Server/Cloud** instance for web access.

## Usage
- Use the filter controls (date, category, region, etc.) to focus on specific subsets.
- Hover over marks to see detailed tooltips with exact figures.
- Use legends to highlight or isolate specific series/categories.
- Navigate between views/sheets using the dashboard tabs or navigation buttons (if provided).

## Screenshots
Below are static previews of the dashboards. Open the Tableau workbooks for full interactivity.

![Product Business Insights Dashboard](./Product%20Business%20Insights_Dashboard.png)

![Sales Dashboard](./Sales_Dashboard.png)

## Future Enhancements
- Add forecasting models (e.g., trend lines, exponential smoothing) for sales projections
- Incorporate additional datasets (marketing spend, inventory, returns) for enriched insights
- Create parameterized scenarios (pricing, discounts) to simulate impact on revenue and margin
- Build role-based views (Executive, Sales Manager, Analyst) with tailored KPIs
- Automate data refresh via Tableau Prep/Flows or scheduled connectors

## License
This project is licensed under the **MIT License**. You are free to use, modify, and distribute this project with attribution and without warranty.
