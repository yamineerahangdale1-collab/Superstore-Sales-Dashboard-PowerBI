# SuperStore Sales Dashboard

A Power BI dashboard built on the SuperStore sales dataset. It covers sales, profit, and quantity across regions, categories, ship modes, and payment methods, with a geographic view of sales and profit across the United States.

## Dashboard Preview

![SuperStore Sales Dashboard](superstore_sales_overview.png)

## Overview

This dashboard gives a full picture of SuperStore's performance in one view. It combines KPI cards, trend lines, category breakdowns, and a state-level map, filtered by region using slicers for Central, East, South, and West.

## Problem Statement

SuperStore's sales data was scattered across raw transactional records with no easy way to track performance by region, category, or time period. Management needed a single view to answer basic but important questions: which regions and categories drive the most sales, how profit trends move month over month, which shipping method customers rely on most, and where sales are concentrated geographically. This dashboard was built to consolidate that data into one interactive report, so decisions on inventory, shipping, and regional focus can be made faster and with real numbers instead of guesswork.

## Key Metrics

The dashboard tracks four core KPIs at the top: average delivery time (3.93 days), total sales (1.57M), total quantity sold (22K), and total profit (175.26K).

## Features

**Sales by Segment**
A donut chart breaking down sales share across Consumer (48%), Corporate (33%), and Home Office (19%) segments.

**Sales by Payment Mode**
A donut chart showing the split between COD (43%), Online (35%), and Cards (22%).

**Monthly Sales by YoY**
A line chart comparing monthly sales trends across 2019 and 2020, showing seasonal growth patterns through the year.

**Monthly Profit by YoY**
A line chart tracking profit fluctuations month over month across the same two years.

**Sales by Category**
A bar chart comparing Office Supplies (0.64M), Technology (0.47M), and Furniture (0.45M).

**Sales by Ship Mode**
A bar chart comparing Standard Class, Second Class, First Class, and Same Day shipping volumes.

**Sales by Sub-Category**
A bar chart highlighting the top-performing sub-categories: Phones (0.20M), Chairs (0.18M), and Binders (0.17M).

**Total Sales and Profit by State**
A bubble map plotting sales and profit concentration across US states, with bubble size representing scale.

## Tools Used

Power BI Desktop, DAX for measures and calculations, and Power Query for data transformation.

## Dataset

The dashboard is built on the SuperStore sales dataset, covering order details, shipping information, customer segments, product categories, and regional sales figures for 2019 and 2020.

## Insights

Sales show a clear upward trend from mid-year onward, with November and December marking the strongest months. Office Supplies leads category sales, while Standard Class remains the dominant shipping method. Consumer segment and COD payments account for the largest share of transactions, and sales activity is heavily concentrated in the eastern and central United States.

## Author

Yaminee Rahangdale
[LinkedIn](https://linkedin.com/in/yaminee-rahangdale-96b754397) | [GitHub](https://github.com/yamineerahangdale1-collab)
