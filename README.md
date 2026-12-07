# Supermarket Sales Analysis

## Project Overview

The **Supermarket Sales Analysis** project focuses on analyzing supermarket sales data using Python, SQL, and Power BI.

The main objective is to understand sales performance, customer purchasing behavior, product category performance, branch-wise sales, and payment methods.

This project helps identify business insights and supports data-driven decision-making.

## Project Objectives

- Analyze overall supermarket sales performance.
- Identify top-performing product categories.
- Analyze branch-wise and city-wise sales.
- Understand customer purchasing behavior.
- Analyze payment method preferences.
- Identify sales trends based on dates and time.
- Create an interactive Power BI dashboard.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL | Database management and queries |
| Power BI | Interactive dashboard |
| Jupyter Notebook | Python development |

## Project Structure

text
Supermarket-Sales-Analysis/
│
├── data/
│   └── supermarket_sales.csv
│
├── python/
│   └── supermarket_analysis.ipynb
│
├── sql/
│   ├── create_database.sql
│   ├── create_table_insert.sql
│   └── analysis_queries.sql
│
├── powerbi/
│   ├── Supermarket_Sales_Dashboard.pbix
│   └── dashboard_screenshot.png
│
├── README.md
│
└── .gitignore


## Dataset Description

The dataset contains supermarket sales transaction information.

Important columns may include:

- Invoice ID
- Branch
- City
- Customer Type
- Gender
- Product Line
- Unit Price
- Quantity
- Tax
- Total
- Date
- Time
- Payment
- COGS
- Gross Income
- Rating

## Python Analysis

Python is used for data cleaning, preprocessing, exploratory data analysis (EDA), and visualization.

### Python Tasks

1. Import required libraries.
2. Load CSV dataset using Pandas.
3. Check dataset shape and information.
4. Check missing and duplicate values.
5. Perform data cleaning.
6. Analyze sales by product category.
7. Analyze sales by branch and city.
8. Analyze customer types.
9. Visualize sales trends using Matplotlib and Seaborn.

## 🗄️ SQL Analysis

SQL is used to store, manage, and analyze supermarket sales data.

### SQL Tasks

1. Create database.
2. Create supermarket sales table.
3. Insert CSV dataset records.
4. Retrieve sales records.
5. Calculate total sales.
6. Analyze branch-wise sales.
7. Analyze product category performance.
8. Analyze payment methods.
9. Identify top-performing products.

### Example SQL Query


SELECT
    Product_line,
    SUM(Total) AS Total_Sales
FROM supermarket_sales
GROUP BY Product_line
ORDER BY Total_Sales DESC;

The project aims to identify:

- Which product categories generate the highest sales.
- Which branches perform better.
- Which payment methods are preferred by customers.
- Which customer types contribute more to revenue.
- How sales change over time.
- Which business areas need improvement.

*Actual findings will be documented after completing the analysis.*

## How to Run This Project

### Step 1: Clone the Repository


### Step 2: Install Python Libraries

### Step 3: Open Jupyter Notebook

## Project Outcomes

- Improved understanding of supermarket sales data.
- Practical experience in Python data analysis.
- Hands-on experience with SQL queries.
- Experience in developing Power BI dashboards.
- Improved business analysis and visualization skills.

## Author
Vijay Sonpure

Data Analytics | Python | SQL | Power BI
