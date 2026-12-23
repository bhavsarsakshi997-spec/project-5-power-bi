#Projact Dashboard link
https://drive.google.com/file/d/1uZSpu6KQiMaEOUDIwW0jTJpHzlwm25Mr/view?usp=sharing

<div align="center">

# 🎨 Asian Paints Sales & Performance Dashboard

### An interactive 5-page Power BI report on revenue, profit, regions, products, dealers and trends

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Pages](https://img.shields.io/badge/Dashboards-5-E4002B?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-CSV-0B1F4D?style=for-the-badge)
![Period](https://img.shields.io/badge/Period-FY%202023--24-1A47D6?style=for-the-badge)

**[Overview](#-project-overview)** • **[Dashboards](#-dashboard-pages)** • **[Data Model](#-data-model)** • **[Dataset](#-dataset)** • **[How to Use](#-how-to-use)**


</div>

---

## 📌 Project Overview

This project turns sales data into a clear, interactive story of business performance. It is designed so that a manager can understand **what happened, where it happened and what to do next** without reading raw tables.

> **Note:** This is a portfolio / learning project. It is not an official Asian Paints report and is not affiliated with the company.

### 🤔 The problem
A paint business sells many products through thousands of dealers in many states. In large data files it is hard to see what is working and what is not.

### ✅ The solution
This report brings everything into **5 connected pages**. Start with the big picture, then go deeper into regions, products, dealers and trends.

### 👥 Who can use it

| User | How it helps |
|---|---|
| Senior management | Checks overall health and target progress |
| Regional managers | Compare their area with others |
| Product team | Decides which products to push or improve |
| Dealer team | Finds top dealers and those who need support |

## 📖 Simple Words Guide

| Word | Easy meaning | Example |
|---|---|---|
| **Revenue** | Total money earned from sales | ₹12,842 Cr |
| **Profit** | Money left after costs | ₹2,742 Cr |
| **Profit Margin** | Profit earned from every ₹100 of sales | About ₹21 |
| **Target** | The goal set for a period | 100% means the goal is met |
| **PY** | Previous year | Used for comparison |
| **YoY** | Year over year growth | 18.6% revenue growth |
| **YTD** | Total from the start of the year until now | April onwards |
| **Cr / Lakh** | 1 Cr = 10 million, 1 Lakh = 100 thousand | ₹1 Cr = ₹100 Lakh |

## 🎯 Business Questions Answered

| # | Question | Where to look |
|:-:|---|---|
| 1 | Are we meeting our targets? | 🔵 Executive Overview |
| 2 | Which regions and states lead or lag? | 🟢 Regional Performance |
| 3 | Which products make the most money? | 🟣 Product Analytics |
| 4 | Which dealers drive revenue? | 🟠 Dealer Performance |
| 5 | Where is the business heading? | 🔴 Trends & Forecasting |

## 🏆 Headline KPIs

<div align="center">

| 💰 Revenue | 📈 Profit | 📊 Margin | 🛒 Orders | 🎯 Target Achievement |
|:-:|:-:|:-:|:-:|:-:|
| **₹12,842 Cr** | **₹2,742 Cr** | **21.35%** | **3,25,981** | **108.62%** |
| ▲ 18.6% | ▲ 20.3% | ▲ 1.2% | ▲ 15.7% | ▲ 8.62% |

</div>

## 🧭 Report Flow

```mermaid
flowchart LR
    A[Executive Overview] --> B[Regional Performance]
    B --> C[Product Analytics]
    C --> D[Dealer Performance]
    D --> E[Trends and Forecasting]
    style A fill:#1A47D6,color:#fff
    style B fill:#1E8E3E,color:#fff
    style C fill:#6B2FB3,color:#fff
    style D fill:#F57C00,color:#fff
    style E fill:#E4002B,color:#fff
```

---

## 🖼️ Dashboard Pages

### 🔵 1. Executive Overview

<img width="1361" height="701" alt="Screenshot 2026-12-23 100409" src="https://github.com/user-attachments/assets/0a2a710c-403a-4e04-ad8c-68e54056d390" />


**Purpose:** A one-screen health check for leadership.

| Visual | What it tells you |
|---|---|
| KPI cards | Revenue, profit, margin, orders and target achievement against previous year |
| Revenue Trend | Month-by-month movement of revenue |
| Revenue vs Target | Monthly actuals, targets and achievement % |
| Category Treemap | Share of revenue by product category |
| Region Map | Where revenue is concentrated |
| Executive Scorecard | Target achievement, margin and growth by category |

**💡 Key insights**
- Interior Emulsion (32.1%) and Exterior Emulsion (25.2%) together bring **57.3%** of revenue.
- Primers is the weakest category: 98% revenue and 96% profit achievement.

**Filters:** Product Category, Dealer Type, State, Zone, Date Range, Region

---

#### 📋 Category scorecard explained

| Category | Revenue Target | Profit Target | Margin | Growth | Status |
|---|:-:|:-:|:-:|:-:|:-:|
| Interior Emulsion | 110% | 113% | 23.6% | 19.8% | 🟢 Strong |
| Exterior Emulsion | 107% | 109% | 21.1% | 17.2% | 🟢 Strong |
| Wood Finishes | 106% | 111% | 22.4% | 21.6% | 🟢 Fastest growth |
| Waterproofing | 104% | 103% | 20.9% | 16.3% | 🟢 On track |
| Metal Paints | 101% | 98% | 18.7% | 12.4% | 🟡 Watch profit |
| Primers | 98% | 96% | 17.2% | 9.8% | 🔴 Needs action |
| Others | 108% | 110% | 19.3% | 18.7% | 🟢 Strong |

**How to read this page:** First look at the cards, then the trend, then the scorecard to find the weak category. In the monthly target chart, **September (98%)** is the only month below target.

---

### 🟢 2. Regional Performance

<img width="1307" height="713" alt="Screenshot 2026-12-23 100424" src="https://github.com/user-attachments/assets/171bdadb-0153-4d22-bab7-3b90a8a8d8ef" />


**Purpose:** Compare performance from Region → Zone → State → City.

| Visual | What it tells you |
|---|---|
| Filled Map | Geographic spread of revenue |
| Region Ranking | Revenue and contribution by region |
| Top 10 States | Highest revenue states |
| Revenue vs Target | Which regions beat or miss targets |
| Margin Heatmap | Profit margin by state and region (green = strong, red = weak) |

**💡 Key insights**
- **West** is the top region (₹2,149 Cr, 112% of target).
- **Maharashtra** is the top state (₹1,245 Cr).
- **Islands** is the only region below target (98%).

---

#### 📋 Region-wise result

| Region | Revenue (₹ Cr) | Target (₹ Cr) | Achievement |
|---|:-:|:-:|:-:|
| West | 2,149 | 1,915 | 🟢 112% |
| North | 1,987 | 1,821 | 🟢 109% |
| South | 1,876 | 1,738 | 🟢 108% |
| East | 1,642 | 1,531 | 🟢 107% |
| Central | 1,598 | 1,504 | 🟢 106% |
| North East | 921 | 886 | 🟢 104% |
| South East | 542 | 523 | 🟢 103% |
| Islands | 127 | 130 | 🔴 98% |

**How to read the heatmap:** Each box shows the profit margin of one state in one region. Green means a higher margin and red means a lower margin. **South** has the best average (21.9%) and **Islands** the lowest (14.6%).

**Why it matters:** High revenue does not always mean high profit, so check both.

---

### 🟣 3. Product Analytics

<img width="1313" height="711" alt="Screenshot 2026-12-23 100438" src="https://github.com/user-attachments/assets/ea7fde86-0bcf-40cf-a014-2379327ef9fc" />


**Purpose:** Find the products that grow revenue and protect margin, using the Category → Sub Category → Product hierarchy.

| Visual | What it tells you |
|---|---|
| Top 10 Revenue and Profit | Best sellers and best earners |
| Category Donut | Contribution of each category |
| Inventory Turnover | How quickly stock moves (average 5.42x) |
| Product Table | Rank, category, revenue and margin |
| Scatter Plot | Relationship between revenue and profit (R² = 0.74) |

**💡 Key insights**
- **Royale Asian Paints** leads in revenue (₹1,245 Cr) and profit (₹312 Cr).
- **Wood Finishes** has the fastest stock movement (6.72x).

---

#### 📋 Stock movement by category

| Category | Turnover | Meaning |
|---|:-:|---|
| Wood Finishes | 6.72x | 🟢 Sells very fast |
| Exterior Emulsion | 6.18x | 🟢 Fast |
| Interior Emulsion | 5.42x | 🟡 Same as average |
| Primers | 4.98x | 🟡 Below average |
| Waterproofing | 4.21x | 🔴 Slow |
| Metal Paints | 3.76x | 🔴 Slow |
| Others | 3.12x | 🔴 Slowest |

**Easy example:** A turnover of 6x means the average stock is sold and refilled about six times in a year.

**How to read the scatter plot:** Each dot is a product. Moving right means more revenue, moving up means more profit. Dots at the top right are the star products.

---

### 🟠 4. Dealer Performance

<img width="1307" height="697" alt="Screenshot 2026-12-23 100456" src="https://github.com/user-attachments/assets/f44fb078-a3d8-4ae2-bd8b-463bf545874e" />


**Purpose:** Track dealer revenue, activity and satisfaction across India.

| Visual | What it tells you |
|---|---|
| Top 10 Dealers | Highest revenue partners |
| Revenue Distribution | How many dealers fall in each revenue band |
| Visits Trend | Dealer visits compared with orders booked |
| Satisfaction Donut | Average rating of 4.32 / 5 |
| Dealer Type Combo Chart | Revenue, profit and margin by dealer type |
| Location Map and Top Cities | Where the strongest dealers are |

**💡 Key insights**
- 5,000 dealers average **₹25.68 Lakh** revenue each.
- **Premium** dealers bring the most revenue with the highest margin (23.2%).
- **Mumbai** leads the city ranking, followed by Delhi and Bengaluru.

---

#### 📋 Dealer type comparison

| Dealer Type | Revenue (₹ Cr) | Margin | Suggested action |
|---|:-:|:-:|---|
| Premium | 4,852 | 23.2% | Keep and reward |
| Gold | 3,645 | 22.9% | Help move to Premium |
| Silver | 2,742 | 20.0% | Offer growth plans |
| Retail | 1,125 | 14.8% | Improve margin |
| Distributor | 478 | 13.4% | Review costs and pricing |

**Satisfaction:** About **80%** of dealers rate 4 or 5 out of 5. Only 5% rate 1 or 2.

**Activity:** Visits rose from 12.1K in April to a peak of 17.4K in January. Orders booked also peaked at that time. This shows they moved together, but does not prove that visits caused the orders.

---

### 🔴 5. Trends & Forecasting

<img width="1303" height="753" alt="Screenshot 2026-12-23 100511" src="https://github.com/user-attachments/assets/1dbe6aff-e326-4446-b755-d816afa19a7d" />


**Purpose:** Study growth over time and look six months ahead.

| Visual | What it tells you |
|---|---|
| Revenue and Profit Trends | FY 2023-24 compared with FY 2022-23 |
| YTD Revenue | Running total through the year |
| Forecast | Expected revenue range for the next 6 months |
| YoY Growth Trend | Revenue and profit growth % |
| Scorecard | Actual vs target for key metrics |

**💡 Key insights**
- Revenue grew **18.6%** and profit grew **20.3%** year on year.
- The forecast points to continued growth over the next six months. A forecast is an estimate, not a guarantee.

---

#### 📋 How to read the forecast

| Part of the chart | Meaning |
|---|---|
| Solid line | Actual revenue |
| Dashed line | Expected revenue |
| Shaded area | Possible range around the estimate |

The forecast line rises from about ₹1,750 Cr in April to ₹2,400 Cr in September. Use it for planning stock and targets, and compare it with actual sales every month.

---

## 🧑‍💼 Example: Using the Report

A manager wants to know why Primers is behind target:

1. **Executive Overview:** finds Primers at 98% of revenue target.
2. **Product Analytics:** selects Primers to check its products and stock movement.
3. **Regional Performance:** compares regions to see where the business is weak.
4. **Dealer Performance:** checks which dealer types need support.
5. **Trends:** follows the results over the coming months.

## 🗂️ Data Model

<img width="1352" height="677" alt="image" src="https://github.com/user-attachments/assets/f173e1a0-be1b-485a-b2eb-ca9fc154bf62" />


The data model connects the tables so that one filter updates every related visual.

## 📄 Dataset

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4a5e374f-0d73-4b5f-ae10-8e54886f8d74" />


The source data is in CSV format and is loaded into Power BI for cleaning and analysis.


## 📐 KPI Definitions

| KPI | Meaning |
|---|---|
| **Profit Margin %** | Profit ÷ Revenue × 100 |
| **Target Achievement %** | Actual ÷ Target × 100 |
| **YoY Growth %** | (This year − Last year) ÷ Last year × 100 |
| **Revenue per Dealer** | Total revenue ÷ Number of dealers |
| **Inventory Turnover** | Cost of goods sold ÷ Average inventory |

## 🛠️ Tools & Skills

`Power BI Desktop` `Data Modeling` `Data Visualization` `KPI Reporting` `Dashboard Design` `CSV`

## 🚀 How to Use

1. Download or clone this repository.
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/).
3. Open `project_1_power_Bi.pbix`.
4. If asked, update the CSV path under **Transform data → Data source settings**.
5. Use the left menu to switch pages and the filters to explore.

## 📁 Project Structure

```text
├── README.md
├── project_1_power_Bi.pbix
├── data/            # CSV files
└── images/          # Screenshots
```

## ✅ Recommendations

- Review the Primers category to close its target gap.
- Study what works in the West region and test it in weaker regions.
- Support Retail and Distributor dealers to improve their margins.
- Keep enough stock of fast-moving categories.

---

<div align="center">

### ⭐ If you like this project, give it a star!

**Made by:** *Bhavsar Sakshi*

</div>
