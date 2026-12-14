# Maven Toys – Data Cleaning & Visualization

## Project Overview
This project focuses on cleaning, analyzing, and visualizing retail sales data from Maven Toys using Python. The objective is to transform raw datasets into meaningful business insights through data preprocessing, exploratory data analysis (EDA), and visualization.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Dataset
The project uses six datasets:
- Sales
- Products
- Stores
- Inventory
- Calendar
- Data Dictionary

The sales dataset contains **829,262 transactions** covering January 2022 to September 2023.

## Project Workflow

### 1. Data Cleaning
- Checked for missing values and duplicate records.
- Converted date columns into datetime format.
- Cleaned product cost and price columns.
- Validated Store IDs and Product IDs.
- Checked inventory values and unusual sales quantities.
- Preserved valid transactions instead of automatically removing statistical outliers.

### 2. Data Analysis
- Merged sales, product, and store datasets.
- Calculated revenue, total cost, and profit.
- Analyzed sales by month, product category, city, and store.
- Identified top-performing products and locations.

### 3. Data Visualization
Created visual reports to understand:
- Monthly revenue trends
- Revenue by product category
- Top 10 products by revenue
- Revenue by city
- Overall business performance

## Key Business Insights

| KPI | Result |
|---|---:|
| Total Revenue | $14,444,572.35 |
| Total Cost | $10,430,543.35 |
| Total Profit | $4,014,029.00 |
| Profit Margin | 27.79% |
| Total Units Sold | 1,090,565 |
| Total Transactions | 829,262 |

**Key Findings**
- Toys generated the highest revenue among product categories.
- Ciudad de Mexico was the top-performing city in revenue.
- Maven Toys Ciudad de Mexico 2 was the highest-revenue store.

## Project Files
- `Maven_Toys_Analysis.ipynb` – Complete Python analysis.
- `maven_toys_kpi_report.csv` – Key performance indicators.
- `data/` – Cleaned supporting datasets.

## Outcome
This project demonstrates practical skills in data cleaning, exploratory data analysis, data transformation, KPI calculation, and business-focused data visualization using Python.

---

**Project Type:** Data Analytics Internship Project  
**Domain:** Retail Sales Analysis
