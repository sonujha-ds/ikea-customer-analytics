# IKEA Customer Analytics Dashboard (Power BI)

A 3-page interactive Power BI dashboard that tracks customer and revenue performance and segments customers using **RFM analysis** (Recency, Frequency, Monetary).

> Understand customers. Drive revenue.

## Dashboard Preview

### Landing Page

![IKEA Customer Analytics — Landing Page](https://github.com/sonujha-ds/ikea-customer-analytics/blob/main/Screenshot/01_landing.png)

### Business Overview

![IKEA Customer Analytics — Business Overview](https://github.com/sonujha-ds/ikea-customer-analytics/blob/main/Screenshot/02_overview.png)

### RFM Analysis

![IKEA Customer Analytics — RFM Analysis](https://github.com/sonujha-ds/ikea-customer-analytics/blob/main/Screenshot/03_rfm.png)

## Problem Statement

The business needs to know who its best customers are, where revenue comes from, and how many customers are being lost, so that it can focus retention and marketing efforts where they matter most.

## Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | $17M |
| Total Customers | ~6K |
| Churned % | 50.9% |
| Avg Customer Value | $2.95K |

## Dashboard Pages

1. **Landing page:** clickable navigation cards and a key metrics glossary.
2. **Business Overview:** revenue and customer KPIs, revenue by segment, revenue by month / quarter / year, and revenue retention by segment.
3. **RFM Analysis:** country performance summary (customers, revenue, average R / F / M scores), top 5 countries by average customer value, and churn % by month / quarter / year.

Slicers: Month, Quarter, Year, Country, Segment, IsChurned, plus a "Clear all slicers" button.

## Key Insights

- The **Champions** segment generates about **68%** of total revenue (~$11.8M of $17M), so revenue is highly concentrated.
- **Churn is high at 50.9%**, which makes retention a top priority.
- The **United Kingdom** has by far the most customers (5,353), while countries like **EIRE, Singapore and Netherlands** have the highest average customer value.
- Revenue is **seasonal** and climbs strongly in the last months of the year.

## Recommendations

- Run retention campaigns for **At Risk** and **Loyal** customers before they churn.
- Reward and protect **Champions** with loyalty programs and early access.
- Explore growth in high-value, low-volume markets such as EIRE and Singapore.
- Plan inventory and marketing around the year-end seasonal peak.

## Approach

1. Cleaned and combined the transaction data (multiple source sheets).
2. Calculated **Recency, Frequency and Monetary** values per customer.
3. Scored each on a 1-5 scale (R_Score, F_Score, M_Score) and assigned segments: Champions, Loyal, At Risk, Lost, New, Needs Attention.
4. Flagged churned customers (`IsChurned`).
5. Built DAX measures: Total Revenue, Total Customers, Churned %, Avg Customer Value.
6. Designed the dashboard with page navigation, slicers and cross-filtering.

## Tools Used

- Power BI Desktop (data modeling, DAX, visuals, navigation)
- DAX
- Power Query

## Repository Structure

```
ikea-customer-analytics/
├── README.md
├── ikea_customer_analytics.pbix
├── data/                 # dataset or link to the source
└── Screenshot/
    ├── 01_landing.png
    ├── 02_overview.png
    └── 03_rfm.png
```

## How to Use

1. Download `ikea_customer_analytics.pbix`.
2. Open it in **Power BI Desktop**.
3. Use **Ctrl + Click** on the landing page cards to navigate (or just click in Reading view).

## Author

**Sonu Kumar Jha**
GitHub: [sonujha-ds](https://github.com/sonujha-ds)
