# 🛒 Zepto Sales Analytics Dashboard

An interactive **Power BI Sales Analytics Dashboard** developed to analyze Zepto's retail sales performance across product categories, cities, discounts, and revenue. This project transforms raw sales data into actionable business insights using **Power BI, DAX, and Excel**.

---

## 📑 Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset Information](#dataset-information)
- [Dashboard Features](#dashboard-features)
- [Dashboard Preview](#dashboard-preview)
- [Data Cleaning](#data-cleaning)
- [Analysis Performed](#analysis-performed)
- [Key Insights](#key-insights)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

# Project Overview

The **Zepto Sales Analytics Dashboard** provides a comprehensive view of retail sales performance through interactive visualizations. The dashboard enables business stakeholders to monitor revenue, analyze customer purchasing patterns, evaluate discount strategies, and compare sales performance across multiple cities.

The dashboard is designed to support data-driven decision-making by presenting key business metrics in an intuitive format.

---

# Business Problem

Retail businesses generate large volumes of transactional data. Without proper visualization and analysis, it becomes difficult to identify:

- High-performing product categories
- Revenue-driving cities
- Impact of discounts on sales
- Customer purchasing trends
- Opportunities to improve profitability

This dashboard addresses these challenges by providing a centralized business intelligence solution.

---

# Dataset Information

The dataset contains sales transaction details including:

- Product Category
- City
- Revenue
- Orders
- Original Price
- Discount
- Sales Metrics

The data was processed in Excel before being imported into Power BI for analysis.

---

# Dashboard Features

The dashboard includes:

- KPI Cards
  - Total Revenue
  - Total Orders
  - Total Discount
  - Original Price

- Category-wise Discount Analysis

- Orders by Category

- Orders by Discount and City

- Category Order Matrix

- Revenue Distribution by City

- Interactive Category Filters

- Cross Filtering

---

# Dashboard Preview

## Dashboard Overview
![Dashboard Overview](dashboard-preview/Power Bi project.png)

---

# Data Cleaning

The following preprocessing steps were performed:

- Removed duplicate records
- Checked missing values
- Corrected data types
- Standardized category names
- Created calculated measures using DAX
- Validated business metrics

---

# Analysis Performed

Business analysis includes:

- Revenue Analysis
- Order Analysis
- Discount Analysis
- Category Performance
- City-wise Revenue Comparison
- Product Performance Evaluation

---

# Key Insights

- Snacks generated the highest number of orders.
- Beverage sales remained consistently strong.
- Revenue contribution varies significantly across cities.
- Discounts have a measurable impact on customer purchasing behavior.
- Certain categories contribute more consistently to total sales.
- Regional insights support better inventory planning.
- Promotional strategies can be optimized using category-level analysis.

---

# Technologies Used

| Tool | Purpose |
|------|----------|
| Power BI | Dashboard Development |
| DAX | Calculated Measures |
| Excel | Data Preparation |
| Power Query | Data Transformation |

---

# Project Structure

```text
zepto-sales-analytics-dashboard/

│
├── README.md
├── LICENSE
├── .gitignore
│
├── data/
│   └── Zepto_Dataset.xlsx
│
├── powerbi/
│   └── Zepto_Sales_Dashboard.pbix
│
├── dashboard-preview/
│   └── overview.png
│
└── docs/
    └── Business_Insights.pdf
```

---

# How to Use

1. Clone this repository.

```bash
git clone https://github.com/yourusername/zepto-sales-analytics-dashboard.git
```

2. Open the `.pbix` file using **Microsoft Power BI Desktop**.

3. Explore the interactive dashboard using filters and visualizations.

---

# Future Improvements

- Sales Forecasting
- Customer Segmentation
- Profitability Analysis
- Time Series Dashboard
- Real-time Data Integration
- SQL Database Integration

---

# Author

**Kanaga Lakshmi**

Aspiring Data Analyst passionate about transforming raw data into meaningful business insights using Power BI, SQL, Excel, Tableau, and Python.

---

## ⭐ If you found this project helpful, consider giving it a star!
