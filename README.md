# Bike Sales Analysis (Tableau)

## Overview
This project is a Tableau workbook analyzing global bike sales data for a company operating in Germany and the US. It covers revenue trends, top-performing products and customers, seasonality in sales, and country-level comparisons using a combination of tables, line charts, a tag cloud, and captions.

## Dataset
The data (`GBI_E5_2.xlsx`) contains order-level sales records with fields including:

- **OrderNumber / OrderItem** — Order and line-item identifiers
- **YEAR / MONTH / Date** — Order date fields
- **Customer / CustDescr** — Customer ID and name
- **City / Country / SalesOrg** — Location fields (Germany and US)
- **Product / ProdDescr / ProdCat / CatDescr** — Product identifiers and categories (e.g., Touring Bike, Roadbike, Offroad Bike, Accessoire)
- **Division** — Bikes (BI) or Accessories (AS)
- **SalesQuantity** — Units sold
- **Currency** — EUR (Germany) or USD (US)
- **Revenue / Discount** — In local currency
- **Revenue USD / Discount USD / Costs in USD** — Normalized to USD for cross-country comparison

## Key Insights
- **Germany consistently outperforms the US** in total revenue every year, with the gap widening over time.
- **Professional Touring Bike-Silver** is the top-performing product by revenue, and also the top individual bike in Germany, contributing roughly 12% of Germany's total revenue.
- Revenue dipped in **2009**, likely tied to the broader financial downturn, before recovering strongly from 2011 onward.
- **Bavaria Bikes** is the top customer by total sales quantity, followed by Beantown Bikes and Silicon Valley Bikes.
- Sales show clear **seasonality**, peaking in **June** and dropping off sharply in the winter months.
- Revenue by day of the month is fairly evenly spread, with the **2nd** of the month bringing in the highest total.

## Skills Demonstrated
- Building analytical views in Tableau (tables, line charts, tag clouds, captions)
- Aggregating and comparing revenue and sales quantity across multiple dimensions (country, product, customer, time)
- Currency normalization for cross-country analysis
- Identifying trends and seasonality in time-series sales data
- Deriving and communicating data-driven business insights

## Files in this Repo
- `GBI_E5_2.xlsx` — Source dataset
- `bike_sales_analysis.twb` — Tableau workbook
- `README.md` — This file
