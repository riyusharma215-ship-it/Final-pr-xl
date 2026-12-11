# 📊 Data Intelligence Dashboard

A dynamic, formula-driven Microsoft Excel analytics workbook (`PR_Final_Project_Data_Intelligence_Dashboard.xlsx`) transforming **250 retail transactions** across **50 customers** and **10 products** (April 11, 2024 – April 11, 2025) into interactive dashboards, statistical models, and executive insights.

---

## 🎯 Project Overview

* **Dataset Scope:** 250 orders | 753 units sold | $229,192.47 total revenue | $916.77 average order value (AOV)
* **Date Range:** April 11, 2024 – April 11, 2025 (12-month cycle)
* **Product Catalog:** 10 products across 3 categories (*Electronics*, *Furniture*, *Appliances*)
* **Regional Coverage:** 5 territories (*Central*, *East*, *North*, *South*, *West*)
* **Core Excel Techniques:** Dynamic arrays (`FILTER`), conditional aggregations (`SUMIF`, `COUNTIF`, `SUMIFS`), `RANK`, date/time & iterative timestamp formulas, What-If Scenario Manager, Goal Seek, and Data Analysis ToolPak-style Linear Regression.

---

## 🗂️ Workbook Architecture (10 Sheets)

| # | Sheet Name | Purpose & Key Features |
| :--- | :--- | :--- |
| **1** | **`Raw Data`** | Master transaction ledger (250 rows × 14 columns) recording `Transaction_ID`, `Date`, `Customer_ID`, `Product_ID`, `Category`, `Quantity`, `Unit_Price`, `Payment_Method`, `Region`, `Customer_Segment`, `Customer_Since`, and `Total_Amount`. |
| **2** | **`Analysis`** | Core KPI summary and multi-dimensional breakdowns by **Product**, **Category**, **Region**, and **Monthly Trend** (Apr 2024 – Apr 2025 with MoM % change). |
| **3** | **`Customers`** | Customer-level group-by table (50 unique customers) computing total orders, spend, AOV, units, recency, spend/order rankings, value tiers (`High-Value`, `Mid-Value`, `Low-Value`), and formatted text identifiers. |
| **4** | **`List Compare`** | Cross-comparison of the **Top 15 Spenders** vs. **Top 15 Most Frequent Buyers** (66.7% overlap / 10 shared customers) alongside repeat purchase rate metrics (94.0%). |
| **5** | **`Dates and Filter`** | Date/time calculations (`TODAY`, `NOW`, `EOMONTH`, `DATEDIF`), customer tenure tracking for top accounts, iterative calculation task timestamps, and a dynamic `FILTER` lookup for individual customer order histories. |
| **6** | **`What If`** | Sensitivity modeling with **Scenario Manager** inputs (volume, price, discount, cost % changes) and a **Goal Seek** model calculating the volume growth (+15.0%) needed to hit a $263,571.34 revenue target. |
| **7** | **`Regression`** | Ordinary Least Squares (OLS) linear regression modeling monthly revenue against month number across 11 complete months (May 2024 – Mar 2025) with full ANOVA and coefficient statistics. |
| **8** | **`Visualizations`** | Dedicated chart sheet linked dynamically to the `Analysis` and `Customers` tables. |
| **9** | **`Dashboard`** | Interactive executive dashboard featuring yellow input filter cells (**Region**, **Category**, **From Date**, **To Date**) that dynamically update KPI cards and underlying monthly, product, and payment summaries. |
| **10** | **`Final Report`** | Structured executive summary presenting key metrics, top performers, analytical takeaways, and actionable business recommendations. |

---

## 📈 Key Findings & Metrics

### 1. Product & Category Performance
* **Electronics Dominates:** Generates **$171,756.05** (**74.9%** of total revenue) across 131 orders, followed by **Furniture** ($49,097.68 / **21.4%**) and **Appliances** ($8,338.74 / **3.6%**).
* **Top Revenue Generators:**
  1. **Laptop (`P001`):** $67,499.25 (29.5% share | 75 units across 24 orders)
  2. **Smartphone (`P002`):** $67,199.04 (29.3% share | 96 units across 31 orders)
  3. **Desk (`P007`):** $23,399.22 (10.2% share | 78 units across 26 orders)
* **Highest Order Frequency & Volume:** **Bookshelf (`P008`)** leads in order count (**35 orders**) and total units sold (**102 units**).

### 2. Regional Breakdown
* **Top Region:** **East** leads in revenue with **$61,388.36** (26.8% share) and posts the highest AOV (**$1,252.82**).
* **Highest Order Volume:** **North** records the most orders (**59 orders**, $50,808.31 revenue).
* **Lowest Performing Region:** **South** trails at **$36,398.75** (15.9% share across 42 orders).

### 3. Customer Retention & Concentration
* **High Repeat Rate:** **94.0%** of customers (47 out of 50) placed 2 or more orders.
* **Revenue Concentration:** The **13 High-Value customers** account for **49.3%** of total revenue, while the top 10 customers alone generate **41.0%**.
* **Top Account:** **Mark Carter (`CUST025`)** ranks #1 in both spend (**$15,659.65**) and frequency (**12 orders**).

### 4. Trend & Statistical Modeling
* **Seasonality:** Monthly revenue peaked in **January 2025 ($25,799.15)** and **December 2024 ($23,039.30)**, while dipping in **November 2024 ($12,309.44)** and **September 2024 ($12,989.51)**.
* **Regression Fit:** Across complete months, revenue increases by **$338.35/month** on average, with $R^2 = 0.076$ ($p = 0.410$), indicating seasonal fluctuation rather than a strong linear trend.

---

## 🚀 How to Use the Workbook

1. **Interactive Filtering (`Dashboard`):** Modify the yellow filter cells (`C3`, `E3`, `G3`, `I3`) to slice KPIs and charts by **Region**, **Category**, or **Date Range** (use `*` or `All` to reset filters).
2. **Customer Lookup (`Dates and Filter`):** Select or type any customer name in cell `B40` to dynamically pull their complete transaction history via `FILTER`.
3. **Scenario Testing (`What If`):** Adjust volume, price, discount, or cost assumptions in `C5:C8`—or open **Data > What-If Analysis > Scenario Manager**—to evaluate profit margin impacts.
4. **Iterative Timestamps:** Ensure **File > Options > Formulas > Enable iterative calculation** is turned on so task completion timestamps on `Dates and Filter` remain static once logged.
