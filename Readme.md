# Food Delivery Analytics Dashboard — Power BI

![Executive Overview](images/executive_overview.png)

## Overview

This project presents a multi-page business analytics dashboard built on a Zomato/Swiggy-style food delivery dataset containing **~200K order records** and **~56K restaurant registries**. The goal was to transform a highly unstructured raw dataset into a clean, interactive reporting solution that answers real operational and strategic questions across revenue, customer behavior, delivery performance, and restaurant analytics.

The dashboard is designed to serve multiple stakeholders — from executives needing high-level KPIs to operations teams drilling into city-level delivery issues.

---

## Business Questions Answered

- Which areas and restaurants are driving the most revenue?
- What is the split between new and repeat customers, and how loyal is the customer base?
- How is delivery performance trending — and which cities have the highest cancellation and late delivery rates?
- Which cuisines dominate order volumes, and do premium-cost restaurants outperform budget ones?
- How does revenue vary across quarters, and what are the YoY growth trends?

---

## Dataset

| Property | Detail |
|----------|--------|
| Source | Kaggle — Zomato/Swiggy Food Delivery Dataset |
| Orders | ~200,000 records |
| Restaurants | ~56,000 registries |
| Key Columns | `Order ID`, `Restaurant ID`, `Customer ID`, `Order Date`, `City`, `Order Online`, `Book Table`, `Rate`, `Votes`, `Cost for Two`, `Primary Cuisine` |

The raw data was heavily inconsistent — mixed data types, irregular text formatting, missing values, and malformed ratings — requiring significant transformation before modeling.

---

## Data Model

Star Schema with one fact table and three dimension tables:

```
Customers ──┐
            ├──► Orders (Fact) ◄──── Date Table
Restaurants─┘
```

**Key Power Query Transformations:**
- Trimmed and standardized all text columns
- Built conditional columns to normalize `Order Online` and `Book Table` into clean Yes/No flags
- Extracted ratings from messy delimited strings
- Corrected data types across all tables and replaced error values with Nulls/Zeros

---

## DAX Measures

Measures are organized into logical folders:

| Category | Measures |
|----------|----------|
| **KPI** | Total Revenue, Total Orders, Average Order Value, Avg Delivery Time, Total Customers, Total Restaurants |
| **Delivery & Status** | Delivered Orders, Cancelled Orders, Cancel %, Late Orders, Late Delivery % |
| **Customer** | Repeat Customers, Repeat Customer %, Orders per Customer |
| **Restaurant** | Revenue per Restaurant, Average Rating, Average Votes |
| **Time Intelligence** | Revenue YTD, Orders YTD, Revenue Previous Month, Revenue Growth % |

---

## Dashboard Pages

### 1. Executive Overview
**KPIs:** Total Revenue `165M` · Total Orders `200K` · Avg Order Value `824.57` · Avg Delivery Time `44.55 mins`

Revenue and order trends over time, revenue breakdown by area (BTM and Koramangala 5th Block lead), order status distribution (80.11% delivered), and a Top 10 Restaurant matrix with revenue and ratings.

![Executive Overview](images/executive_overview.png)

---

### 2. Customer Analytics
**KPIs:** Total Customers `20K` · Repeat Customers `10K` · Repeat Customer % `50.28%` · Orders per Customer `10`

Customer signup trend from Jan 2023–Jul 2025, New vs. Repeat breakdown (50.3% repeat / 49.7% new), order segmentation by customer type (New, Returning, Premium), and a Top 10 Customers table filtered by city, revenue, and rating.

![Customer Analytics](images/customer_analytics.png)

---

### 3. Restaurant Performance
**KPIs:** Total Restaurants `56K` · Avg Rating `3.70` · Avg Votes `261` · Revenue per Restaurant `2.93K`

Quarterly revenue trend, cost bucket breakdown (Budget 59.1% dominates), scatter plot of Revenue vs. Rating, top 10 restaurants by revenue, orders by cuisine (North Indian leads), and average rating by cuisine — all filterable by online delivery availability.

![Restaurant Performance](images/restaurant_performance.png)

---

### 4. Delivery & Operations
**KPIs:** Avg Delivery Time `44.55 mins` · Late Orders `96K` · Late Delivery % `48.12%` · Cancelled Orders `20K`

Delivery time trend across 2023–2025, cancellations by area, area-wise average delivery time, delivery status donut (51.88% on time / 48.12% late), and a city-level matrix showing Cancelled, Delayed, and Delivered counts — filterable by year.

![Delivery & Operations](images/delivery_operations.png)

---

### 5. Advanced Insights
Dynamic KPI slicer allowing metric swapping (Avg Delivery Time, Orders, Avg Order Value, Revenue) on a time-series chart. Revenue vs. Rating vs. Cost scatter (segmented by Budget, Mid Range, Premium cost buckets), natural language Q&A visual (e.g. *"top locations by total revenue"* → BTM leads at ~15M), and granular drill-down to Quarter and Month level.

![Advanced Insights](images/advanced_insights.png)

---

### 6. Restaurant Details — Drill-through
Accessible via right-click drill-through on any restaurant in the report. Shows restaurant-level KPIs (Revenue `277K`, Avg Rating `3.26`, Avg Delivery Time `43.69`, Total Orders `325`), order breakdown by customer type, cuisine mix, delivery status donut, and monthly revenue and order trend lines.

![Restaurant Details](images/restaurant_details.png)

---

## Key Findings

- **Customer retention is strong** — repeat customers account for 50.3% of all orders, nearly a perfect 50/50 split with new customers
- **Delivery reliability is a major gap** — 48.12% of all orders are delivered late, representing a significant operational risk
- **North Indian cuisine dominates** — it leads in total order volume across all cost segments and remains the top choice even within the Premium bucket
- **BTM is the top revenue area** — significantly outperforming other localities including Koramangala 5th Block and HSR
- **Budget segment drives volume** — 59.1% of orders fall in the Budget cost bucket, while Premium accounts for only 12.39%

---

## Tools Used

- **Power BI Desktop** — Data modeling, DAX, Power Query, Visualization
- **Power Query (M)** — ETL and data transformation
- **DAX** — Business measures and time intelligence

---

## Repository Structure

```
food-delivery-powerbi-dashboard/
├── images/
│   ├── executive_overview.png
│   ├── customer_analytics.png
│   ├── restaurant_performance.png
│   ├── delivery_operations.png
│   ├── advanced_insights.png
│   └── restaurant_details.png
├── FoodDeliveryDashboard.pbix
└── README.md
```

---

*Built by [Rishit Kumar](https://github.com/Rishitkr)*  
*Reference: ["Build an End-to-End Business Analytics Dashboard in Power BI"](https://youtu.be/xj-ByfvYtuQ?si=5eAzNCCBV0wZzpYj) — Sheryians AI School*
