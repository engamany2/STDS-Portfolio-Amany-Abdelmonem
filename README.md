# Data Analytics Portfolio | Amany Abdelmonem

Data analytics projects built with Excel, SQL Server, Power BI and Tableau. Each project covers cleaning, modeling and an interactive dashboard. A final project documents the design of a smart-meter ETL pipeline.

| # | Project | Tools | Folder |
|---|---------|-------|--------|
| 1 | Data Science Jobs Analysis | Excel | [STDS/Task01_Excel](STDS/Task01_Excel) |
| 2 | AdventureWorks Sales Analysis | SQL Server, Excel | [STDS/Task01_SQL](STDS/Task01_SQL) |
| 3 | Pizza Sales Analysis | Power BI | [STDS/Task03_Power_BI](STDS/Task03_Power_BI) |
| 4 | Brazilian E-Commerce (Olist) Analysis | Tableau | [STDS/Task04_Tableau](STDS/Task04_Tableau) |
| 5 | Smart Energy Meter ETL (design) | Architecture and business rules | [Lec_Task](Lec_Task) |

---

## Project 1: Data Science Jobs Analysis

**Dataset:** Global data science job postings (944 rows): salary, company revenue, industry.
**Tools:** Microsoft Excel

- **Data cleaning:** removed nulls and split the unstructured `revenue` and `salary` columns into standard numeric and categorical fields.
- **Feature engineering:** turned the messy `revenue` column into `Revenue_numeric` and `Revenue Status`.
- **Dashboard:** compares average salary by industry, job status and company ownership.

![Data Science Jobs dashboard 1](STDS/Task01_Excel/Dashboard1.PNG)
![Data Science Jobs dashboard 2](STDS/Task01_Excel/Dashboard2.PNG)

---

## Project 2: AdventureWorks Sales Analysis

**Dataset:** AdventureWorks sales and finance data: performance, profitability, product trends.
**Tools:** SQL Server, Excel

- **SQL cleaning:** handled nulls and duplicates and checked consistency across related tables (Products, Resellers, Targets). Script: [SQLQuery2.sql](STDS/Task01_SQL/SQLQuery2.sql).
- **Data model:** connected the related tables in an Excel data model.
- **KPIs:** built measures for target achievement %, total profit and average profit, shown as cards in an interactive dashboard.

![AdventureWorks dashboard 1](STDS/Task01_SQL/dashboard1.PNG)

## Project 3: Pizza Sales Analysis

**Dataset:** Pizza sales (48,620 rows) used to find KPIs, customer behavior and daily and hourly peaks.
**Tools:** Power BI. File: [Pizaa.pbix](STDS/Task03_Power_BI/Pizaa.pbix)

- **Preparation:** extracted day and month names and fixed data types.
- **Dashboard:** 5 KPIs (for example total revenue) plus charts such as revenue by category and size.
- **Findings:**
  - Large and Classic pizzas bring in the most revenue.
  - The Thai Chicken Pizza is the top-earning pizza.
  - Orders peak between 5 and 6 PM, Thursday to Saturday, so weekend dinner time needs the most readiness.

![Pizza Sales dashboard 1](STDS/Task03_Power_BI/dashboard1.PNG)
![Pizza Sales dashboard 2](STDS/Task03_Power_BI/dashboard2.PNG)

---

## Project 4: Brazilian E-Commerce Analysis (Olist)

**Dataset:** 100k+ orders from Brazilian marketplaces: delivery efficiency, sales trends, customer reviews.
**Tools:** Tableau. File: [Book1.twbx](STDS/Task04_Tableau/Book1.twbx)

- **Data model:** relationships across 5+ tables (Orders, Customers, Payments, Geolocation).
- **Logistics KPI:** calculated fields that separate "On Time" from "Late" orders using the estimated delivery date.
- **Three dashboards:**
  1. Sales and revenue: growth, seasonality (Black Friday spikes), payment methods.
  2. Logistics: shipping cost, average delivery time, delay heatmap by state.
  3. Customer reviews: link between delivery delays and 1-5 star ratings.

![Olist dashboard 1](STDS/Task04_Tableau/dashboard1.jpeg)
![Olist dashboard 2](STDS/Task04_Tableau/dashboard2.jpeg)
![Olist dashboard 3](STDS/Task04_Tableau/dashboard3.jpeg)

---

## Project 5: Smart Energy Meter ETL Pipeline (design)

A design for an ETL (Extract, Transform, Load) pipeline for smart-meter electricity data. It covers the architecture, six data-quality business rules, and the lifecycle of a single record. It ingests raw readings, cleans and validates them, standardizes energy units, flags faulty or invalid records, stores clean data in a database and archives analytics-ready data as Parquet.

This is a system-design document. Implementation is not in this repository yet.

![ETL architecture](Lec_Task/ETL.png)

Full write-up: [Lec_Task/ETL.pdf](Lec_Task/ETL.pdf)

---

## About

Amany Abdelmonem, AI graduate, focused on data analytics and data engineering.
![AdventureWorks dashboard 2](STDS/Task01_SQL/dashboard2.PNG)

---
