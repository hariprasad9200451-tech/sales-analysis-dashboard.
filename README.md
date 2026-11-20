# 📊 Sales Analysis Dashboard | Power BI

**An Interactive Business Intelligence Project for Sales Performance Analysis**

## 📌 Project Overview

The Sales Analysis Dashboard is an interactive Power BI project developed to analyse sales data and understand overall business performance.

This dashboard transforms raw sales data into meaningful visual insights, helping users explore sales trends, product performance, regional contributions, salesperson performance, and payment methods.

The main objective is to make sales data easier to understand through interactive visualizations and key performance indicators (KPIs).

## 🎯 Business Problem

Businesses generate large amounts of sales data, but identifying performance patterns and understanding business metrics can be challenging.

This project focuses on answering the following business questions:

- Which products contribute the most to overall sales?
- Which regions generate higher sales?
- How does sales performance change over time?
- Which salespersons contribute the most to sales?
- Which payment methods account for higher sales?
- How can business performance be monitored using KPIs?

## 📁 Dataset Information

The project uses a Superstore sales dataset containing information related to sales transactions and business performance.

- **Dataset File:** `Product-Sales-Region.xlsx`
- **Data Format:** Microsoft Excel
- **Key Fields:** Product, Region, Sales, Profit, Order Date, Salesperson, Payment Method

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data cleaning and transformation |
| DAX | KPI calculations and measures |
| Microsoft Excel | Dataset preparation and handling |

## 🔄 Project Workflow

The project follows a structured data analysis process:

1. **Data Import:** Imported the sales dataset into Power BI.
2. **Data Cleaning:** Prepared and checked the dataset using Power Query.
3. **Data Transformation:** Organized the data into a suitable format for analysis.
4. **Data Modelling:** Created the required data relationships and calendar table.
5. **DAX Calculations:** Developed measures for important business KPIs.
6. **Data Visualization:** Created charts, tables, and interactive visual elements.
7. **Dashboard Development:** Combined the visualizations into an interactive dashboard.

## 📏 Key Performance Indicators (KPIs)

The dashboard focuses on the following business metrics:

| KPI | Description |
|---|---|
| Total Sales | Overall sales revenue |
| Total Profit | Overall profit generated |
| Profit Margin % | Profit as a percentage of sales |
| Total Orders | Number of distinct orders |
| Average Order Value (AOV) | Average sales value per order |

### DAX Measures

Example calculations used for KPI analysis:

```DAX
Total Sales =
SUM(Orders[Sales])

Total Profit =
SUM(Orders[Profit])

Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

Total Orders =
DISTINCTCOUNT(Orders[Order ID])

Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

*Note: Adjust table and column names to match your actual Power BI data model.*

## 📈 Dashboard Features

### 1. Sales Performance Analysis
- Monitor overall sales performance.
- Explore sales trends over time.
- Understand changes in sales performance.

### 2. Product Analysis
- Compare sales across different products.
- Identify products with higher sales contributions.
- Explore product-level performance.

### 3. Regional Analysis
- Compare sales performance across regions.
- Understand regional sales contributions.
- Identify differences between regions.

### 4. Salesperson Performance
- Analyse individual salesperson contributions.
- Compare sales performance across salespersons.

### 5. Payment Method Analysis
- Explore sales distribution across payment methods.
- Compare sales contributions by payment method.

## 🎛️ Interactive Dashboard Filters

The dashboard includes interactive slicers to explore data dynamically:

- Product
- Region
- Salesperson
- Payment Method
- Date

These filters allow users to analyse specific business dimensions and compare performance based on selected criteria.

## 💡 Business Insights

The dashboard helps explore sales performance and identify patterns across different business dimensions.

Key areas of analysis include:

- Identifying products with higher sales contributions.
- Comparing regional sales performance.
- Understanding salesperson-wise sales distribution.
- Analysing payment method preferences.
- Exploring sales trends across different periods.

## 🎯 Business Recommendations

The analysis can help businesses:

- Focus on products that contribute strongly to sales.
- Investigate regions with lower sales performance.
- Evaluate salesperson performance.
- Monitor changes in sales trends.
- Use business KPIs to support performance monitoring.

## 🖥️ Dashboard Preview

![Sales Analysis Dashboard](Final%20sales%20project.jpeg)

## 📂 Repository Structure

```text
sales-analysis-dashboard/
│
├── Product-Sales-Region.xlsx
├── Final sales project.jpeg
├── Sales Analysis Dashboard.pbix
└── README.md
```

*Update the filenames and folder structure to match the actual files uploaded to your GitHub repository.*

## 🌟 Project Highlights

- Developed an interactive sales dashboard using Power BI.
- Applied Power Query for data preparation and transformation.
- Created DAX measures for business KPI calculations.
- Analysed sales performance across multiple business dimensions.
- Used interactive filters for dynamic data exploration.
- Presented business information through clear visualizations.

## 📌 Project Outcome

Successfully developed an interactive Power BI dashboard that brings important sales metrics and business performance information together in a single report.

This project demonstrates practical knowledge of data preparation, data modelling, DAX calculations, KPI analysis, and Business Intelligence reporting.

---

## 🙌 Thank You!

Thank you for exploring my Sales Analysis Dashboard.

Your time and interest in my work are truly appreciated.

**Keep Exploring. Keep Learning. Keep Growing.** 🚀
