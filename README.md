# Supermart Grocery Sales Analysis & Dashboard (Excel)

## Author
**Nalinaksha Sarma**

Data Analyst | Excel | SQL | Python | Power BI

## Project Overview
This project focuses on analysing supermarket retail sales data using Microsoft Excel. An interactive dashboard was developed to evaluate sales performance, profitability, product category contributions, discount impact, and geographic performance.

The analysis provides business insights to support data-driven decision-making and identify opportunities for improving sales and profitability.

## Dataset Overview
- **Records:** 9,994
- **Data Type:** Supermarket Retail Sales
- **Date Range:** 2015-2018
- **Key Fields:** Order ID, Customer Name, Order Date, City, State, Category, Sub-Category, Region, Sales Value, Discount Percent, and Profit Value.

## Tools & Techniques Used
- Microsoft Excel 2019
- Data Cleaning and Preparation
- Excel Tables
- PivotTables and PivotCharts
- Calculated Fields and Formulas
- Slicers and Interactive Filters
- KPI Cards
- Dashboard Design and Data Visualization

## Business Objectives

### Objective 1: Overall Sales Performance
- Analyse total sales, total profit, and total orders.
- Identify the highest-performing product categories.
- Examine sales trends over time.
- Compare sales performance across regions.

### Objective 2: Product Performance Analysis
- Identify categories and sub-categories generating the highest sales.
- Examine the relationship between sales and profitability.
- Identify products with high sales but comparatively low profit.

### Objective 3: Profit and Discount Analysis
- Analyse profit contributions across categories and regions.
- Examine how different discount levels relate to profitability.

### Objective 4: Geographic Performance
- Identify states and cities generating the highest sales.
- Compare sales and profitability across geographic locations.
- Identify locations with high sales but comparatively low profit.

## Key Performance Indicators (KPIs)
| KPI | Result | Formula |
|---|---:|---:|
| Total Orders | 9,994 | =counta[order_ID column] |
| Total Sales | ₹1.49 Crore | =sum[Sales column] |
| Total Profit | ₹37.47 Lakh | =sum[profit column] |
| Top-Selling Category | Eggs, Meat & Fish ₹22.67 Lakh | Pivot Table Filter of Category & Sales |
| Top-Performing Region | West ₹47.98 Lakh | Pivot Table Filter of Region & Sales |

## Dashboard Preview

![Supermart Grocery Sales Dashboard](screenshots/Supermart-Dashboard.png)

## Dashboard Features
- Interactive dashboard with KPI cards.
- Sales performance by product category.
- Year-wise sales trend analysis.
- Regional sales performance comparison.
- Discount and profit comparison.
- Top 10 cities by sales.
- Sales and profit margin comparison across sub-categories.
- Profit distribution by category and region.
- Interactive year filters.

## Key Business Insights
- Eggs, Meat & Fish is the leading sales category with total sales of ₹22.67 Lakh.
- Sales increased consistently from 2015 (₹29.75 Lakh) to 2018 (₹49.77 Lakh).
- West is the highest-performing region in terms of sales with ₹47.98 Lakh.
- Profitability varies across product sub-categories.
- Regional performance differs considerably across categories.

## Business Recommendations
- Strengthen sales strategies in underperforming regions.
- Optimize discount strategies to maintain healthy profit margins.
- Prioritize high-performing categories while improving the profitability of other product categories.

## Project Outcome
Developed an interactive Excel dashboard that transforms raw supermarket sales data into meaningful business insights through data analysis, visualization, and KPI reporting.
