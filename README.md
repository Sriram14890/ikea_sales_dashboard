# ikea_sales_dashboard

# E-commerce Customer Analytics Dashboard (Power BI)

An interactive Power BI dashboard that analyzes e-commerce sales and segments customers using **RFM analysis** (Recency, Frequency, Monetary) to understand revenue, retention, and churn.

## Project Overview

This project answers questions such as:
- How does revenue change over time (month, quarter, year)?
- Which customer segments drive the most revenue and customer value?
- How many customers churn, and how does churn vary across segments and time?
- Which countries perform best in terms of revenue and retention?

## Dashboard Pages

| Page | What it shows |
|------|---------------|
| **Home** | Navigation page linking to the report sections |
| **Business Overview** | KPI cards (total revenue, total customers, avg. customer value, churned %), revenue and customers by month/quarter/year, revenue by segment, customer retention by segment |
| **RFM Analysis** | R, F, and M scores, segment performance summary, avg. customer value by segment, churned % by month/quarter/year, country-level retention and performance summary |

Interactive features: slicers (country, segment, date), a "Clear all slicers" button, and bookmark navigation.

## Key Metrics

- **Total Revenue**
- **Total Customers**
- **Avg. Customer Value**
- **Churned %**
- **R / F / M Scores** and customer **Segments**

## Tools Used

- **Power BI Desktop**: data modeling, DAX measures, and visualization
- **Excel**: source data

## Repository Structure

```
├── EcommerceDashboard.pbix   # Power BI report file
├── data/                     # Source Excel datasets
├── visuals/                  # Dashboard screenshots
└── README.md
```

## How to Open

1. Download `EcommerceDashboard.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).

## Author

**B. Sriram**
[GitHub](https://github.com/Sriram14890)
