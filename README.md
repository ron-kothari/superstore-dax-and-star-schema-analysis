# 📊 Superstore Sales PowerBI Dashboard and Star Schema Analysis

An interactive Power BI dashboard analyzing 3 years of Superstore sales data, built to demonstrate proficiency in DAX, data modeling, and dashboard design for executive decision making.

📊 [**Download the PowerBI Dashboard**](https://github.com/ron-kothari/superstore-dax-and-star-schema-analysis/blob/main/Superstore_Sales_Dashboard.pbix)

## 🧭 Overview

This dashboard turns raw Superstore transactional data into business intelligence across two pages.

- **Executive Overview**: KPIs, year over year trends, and category performance
- **Geographic Insights**: State level performance, delivery metrics, and operational efficiency

Both pages share synchronized slicers, so users can drill into a specific year or state at once.

## 🛠️ Tech Stack

- **Power BI Desktop**: dashboard development
- **DAX**: custom measures for time intelligence and dynamic calculations
- **Star Schema Modeling**: fact table with 4 dimension tables
- **Power Query**: data transformation and date table creation

## 🗂️ Data Model

Built on a star schema with one fact table and four dimension tables.

![Star Schema](screenshots/star_schema.png)

- **Fact_Table**: order level transactions (Sales, Order Date, Ship Date, Delivery Time)
- **Dim_Customer**: customer attributes (Segment, City, State, Region)
- **Dim_Product**: product hierarchy (Category, Sub Category, Product Name)
- **Dim_Date**: date dimension for time intelligence
- **_Measures**: centralized table for all DAX measures

## 🎯 Key Features

**Executive Overview**
- Dynamic KPI cards for Current Year Sales, Previous Year Sales, and YoY Change %
- Monthly sales trend comparing selected year to previous year
- Customer segment breakdown across Consumer, Corporate, and Home Office
- Sub category treemap sized by sales volume, colored by YoY growth

**Geographic Insights**
- US filled map showing state level YoY growth
- Top 10 states table with sales, growth %, order count, and delivery time
- Ship mode analysis for sales distribution and average delivery days

**Cross Page**
- Synchronized year and state slicers on both pages
- Dynamic page titles that reflect the current filter
- 2019 data excluded due to incomplete records

## 💡 Key Insights

**High revenue states are losing momentum.** California is the largest market at $60M but only grew 15% YoY. Arizona (+269%) and Washington (+132%) grew far faster, suggesting resources may need to shift toward these emerging markets.

**Revenue size does not equal category health.** Bookcases generated $198M in total sales but showed negative YoY growth, a sign of pricing pressure or competition. The treemap makes this gap visible at a glance.

**Consumer segment dominates.** Consumer sales make up 54% ($72M), with Corporate at 29% and Home Office at 16%. This supports a consumer focused strategy while flagging Corporate as a growth opportunity.

## 📷 Screenshots

**Executive Overview**
![Executive Overview 2018](screenshots/2018_page_1.png)

**Geographic Insights**
![Geographic Insights 2018](screenshots/2018_page_2.png)

## 🚀 How to Use

1. Download the `.pbix` file
2. Open with Power BI Desktop (free from Microsoft)
3. Use the year and state slicers to filter the analysis
4. Hover over visuals for detailed tooltips

## 🎨 Design Decisions

- **Monochromatic palette** with red/green reserved for performance signals, to cut visual noise
- **Filled map over bubble map** for better readability on small states and a consistent grayscale look
- **Donut chart over pie chart** for a modern feel and open center space for a potential KPI overlay
- **Top 10 limit** on the states table to keep focus on key markets

## 📚 Skills Demonstrated

- DAX time intelligence and dynamic measures
- Star schema data modeling
- Power BI visualization best practices
- Conditional formatting for analytical depth
- Cross page slicer synchronization
- Dashboard design with consistent visual hierarchy

## 🧠 Things I Learned

- Building a star schema from scratch showed me why relationships and cardinality matter more than throwing everything into one flat table
- DAX time intelligence functions like CALCULATE and SAMEPERIODLASTYEAR took a few tries to get right, especially when the date table was not marked correctly
- A treemap with color encoding communicates a mismatch between revenue and growth much faster than a bar chart or table ever could
- Choosing what to exclude, like the incomplete 2019 data, is as much a part of analysis as choosing what to include
- Small design choices, like filled maps over bubble maps, actually change how easily someone can read the data at a glance
