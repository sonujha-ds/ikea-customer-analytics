# 🛋️ IKEA Customer Analytics Dashboard

> **Understand customers. Drive revenue.**

An interactive Power BI dashboard that tracks customer and revenue performance and segments customers using **RFM (Recency, Frequency, Monetary) analysis**. It helps identify high-value customers, spot churn risk, and compare performance across countries and time periods.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Dashboard Pages](#-dashboard-pages)
- [Key Metrics Glossary](#-key-metrics-glossary)
- [Key Insights](#-key-insights)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [How to Use](#-how-to-use)
- [Recommendations](#-recommendations)
- [Author](#-author)

---

## 🔍 Overview

This project turns transactional customer data into actionable business insights. It answers questions such as:

- How much revenue are we generating, and from which customer segments?
- How many customers have stopped purchasing (churned)?
- Which countries have the most engaged and valuable customers?
- How do revenue and churn change by month, quarter, and year?

---

## 📊 Dashboard Pages

### 1. Landing Page
Navigation hub with links to the two analysis pages and a glossary of key metrics.

![Landing Page](Screenshot/01_landing.png)

### 2. Business Overview — *Tracking Customers and Revenue*
- **KPI cards:** Total Revenue, Total Customers, Churned %, Avg Customer Value
- **Total Revenue by Segment** (bar chart)
- **Revenue Retention by Segment** (pie chart)
- **Revenue trends** by Month, Quarter, and Year
- Toggle between **Revenue** and **Customer** views

![Business Overview](Screenshot/02_overview.png)

### 3. RFM Analysis — *Recency, Frequency, Monetary*
- **Country Performance Summary** table with Total Customers, Total Revenue, and average R, F, and M scores (heat-map formatted)
- **Top 5 Countries by Avg Customer Value**
- **Churned %** trends by Month, Quarter, and Year
- Toggle between **Segment** and **Country** views

![RFM Analysis](Screenshot/03_rfm.png)

---

## 📖 Key Metrics Glossary

| Metric | Definition |
|---|---|
| **Churned %** | Percentage of customers who have stopped purchasing |
| **Recency (R)** | How recently a customer made a purchase |
| **Frequency (F)** | How often a customer makes purchases |
| **Monetary (M)** | How much value a customer generates |
| **Customer Value** | Average revenue generated per customer |

---

## 💡 Key Insights

**Headline numbers**

| Total Revenue | Total Customers | Churned % | Avg Customer Value |
|:---:|:---:|:---:|:---:|
| ~$17M | ~6K | 50.9% | ~$2.95K |

**Segments**
- **Champions** drive the business: about **$11.8M (68.1%)** of total revenue.
- Loyal customers add about **$2.7M**, At Risk about **$1.6M**, Lost about **$0.7M**, New about **$0.4M**, and Needs Attention about **$0.2M**.

**Time trends**
- Revenue grows through the year, peaking in **Q4 (~$6.2M)** versus ~$3.4M in Q1. November is the strongest month (~$2.32M).
- Yearly revenue rose from ~$0.7M (2009) to ~$8.4M (2010) and held steady at ~$8.3M (2011).
- Churn peaked in **2010 (56.3%)** and fell to **31.5% in 2011**. By quarter, churn declines from 48.0% (Q1) to 34.1% (Q4).

**Countries**
- The **United Kingdom** has the largest base (5,353 customers) and ~$14.4M revenue.
- The **Netherlands** has the highest average R (4.49), F (4.60), and M (4.70) scores, though with a small base of 22 customers.
- **EIRE** leads in average customer value (~$123K), followed by Singapore and the Netherlands (~$25K each).

> Figures are read from the dashboard visuals and may be rounded.

---

## ✨ Features

- Interactive slicers: **Month, Quarter, Year, Country, Segment, IsChurned**
- **Clear all slicers** button for quick reset
- Page navigation with a back button
- Toggle buttons to switch between visual views
- Conditional formatting (heat-map) on RFM scores
- Branded design in IKEA blue and yellow

---

## 🛠️ Tech Stack

- **Power BI Desktop**: data modeling, visuals, and interactivity
- **DAX**: measures such as Total Revenue, Churned %, and Avg Customer Value
- **Power Query**: data cleaning and transformation
- **RFM segmentation**: Champions, Loyal, At Risk, Lost, New, Needs Attention

---

## 📁 Project Structure

```
├── IKEA_Customer_Analytics.pbix   # Power BI report file
├── data/                          # Source dataset(s)
├── Screenshot/                    # Dashboard images used in this README
│   ├── 01_landing.png
│   ├── 02_overview.png
│   └── 03_rfm.png
└── README.md
```

---

## 🚀 How to Use

1. Clone or download this repository.
2. Open `IKEA_Customer_Analytics.pbix` in **Power BI Desktop**.
3. If prompted, update the data source path under **Transform data → Data source settings**.
4. Click **Refresh** to load the data.
5. Use the landing page to open **Business Overview** or **RFM Analysis**, and use the slicers to filter.

---

## 🎯 Recommendations

- **Protect Champions:** they generate over two-thirds of revenue, so loyalty rewards and early access to promotions are worthwhile.
- **Win back At Risk customers:** run targeted re-engagement campaigns before they move into Lost.
- **Prepare for Q4:** plan inventory and marketing around the seasonal peak.
- **Grow high-value markets:** explore expansion in countries with strong RFM scores and high customer value but small customer bases.
- **Keep churn falling:** the drop from 56.3% to 31.5% is encouraging, so identify which actions drove it and repeat them.

---

## 👤 Author

**Sonu Kumar Jha**
Designed the dashboard in Power BI.

Connect:

- 🔗 [LinkedIn](https://www.linkedin.com/in/sonu-jha-b69b4b299)
- 💻 [GitHub](https://github.com/sonujha-ds)
- 📧 [sonuk020658@gmail.com](mailto:sonuk020658@gmail.com)

---

⭐ If you found this project useful, consider giving it a star!
