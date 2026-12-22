# Adidas Sales Analysis Dashboard

**[Open the live dashboard](https://syed-abdullah-hassan-zaidi0.github.io/Adidas-Sales/)** (no sign-in needed)

[![Adidas US Sales dashboard](docs/dashboard.jpg)](https://syed-abdullah-hassan-zaidi0.github.io/Adidas-Sales/)

| File | What it is |
|---|---|
| `Adidas Sales Dashboard.pbix` | Current Power BI dashboard |
| `docs/index.html` | Live web version of the dashboard |
| `Adidas US Sales Datasets.xlsx` | Source data |
| `ADIDAS SALES.pbix`, `Dashboard.PNG` | First version of the dashboard |

This project is a comprehensive sales analysis of Adidas, created using Power BI. The dashboard provides an in-depth look at key sales metrics over a two-year period (January 2020 - December 2021), offering insights into various business aspects.

# Key Features:

- Total Sales: Displays overall sales, operating profit, price per unit, operating margin, and units sold.
- Sales Trends: Visualizes total sales month by month, allowing users to observe sales performance fluctuations.
- Geographical Analysis: Maps total sales by state, giving a regional perspective on where the brand performs best across the US.
- Sales by Region: A bar chart breaks down sales by major US regions (West, Northeast, Southeast, South, Midwest).
- Sales by Product: Bar chart showing sales performance of different product categories such as Men's and Women's apparel, footwear, and athletic gear.
- Retailer Insights: Highlights the top retailers contributing to Adidas' sales, including West Gear, Foot Locker, and Sports Direct.

# Tools & Technologies:
- Power BI: Used for data visualization, interactive filtering, and analysis.
- Data Sources: Sales data from 2020 to 2021.
Interactive Filtering: Users can filter data by year, region, retailer and sales method. The live version also filters by state.

# Insights:
- A strong sales performance in the West Region ($270M) and highest monthly sales in July 2021 ($78.3M).
- Total sales are $900M with $332M operating profit, a 36.9% profit margin. Online has the highest margin (39.0%), in-store the lowest (35.8%).
- Men's Street Footwear and Women's Apparel are the top-selling product categories.
- West Gear leads the sales by retailers, followed by Foot Locker and Sports Direct.

# Data notes:
- Profit margin is total operating profit divided by total sales. A simple average of the margin column gives 42%, because it counts small and large orders equally.
- In 3,886 of the 9,648 rows, Total Sales is ten times price × units sold. The dashboard uses the column as given in the dataset.
- 2020 has 1,302 rows and 2021 has 8,346, so the two years are not directly comparable.

This dashboard allows stakeholders to track Adidas' sales performance, identify top-selling products and regions, and understand the contribution of major retailers.
