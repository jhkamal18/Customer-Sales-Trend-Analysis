# Customer Sales Trend Analysis

## Project 03 – Data Science & AI | InternCircle

### Project Overview
This project analyses e-commerce sales data to identify monthly revenue trends, top-performing product categories, and high-value customers.

The goal is to extract meaningful business insights and provide data-driven recommendations to improve sales performance.

## Objectives
- Analyse overall sales and revenue performance.
- Identify monthly revenue trends.
- Find the best and lowest-performing product categories.
- Analyse customer spending behaviour.
- Perform Pareto analysis to understand customer revenue contribution.
- Provide actionable business recommendations.

## Tools & Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Dataset Information
- Dataset type: Synthetically generated
- Total Orders: 2,000
- Unique Customers: 300
- Product Categories: 4
- Time Period: January–December 2025
- Random Seed: 42

**Note:** This project uses synthetic data, not real customer records.

## Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | ₹24,04,233.29 |
| Total Orders | 2,000 |
| Total Customers | 300 |
| Average Order Value | ₹1,202.12 |
| Best Revenue Month | February 2025 |
| Lowest Revenue Month | August 2025 |
| Best Category | Fashion |
| Lowest Category | Books |
| Top 10% Customer Revenue Contribution | 18.94% |

## Analysis Performed

### 1. Data Cleaning
- Checked missing values.
- Checked duplicate records.
- Reviewed data types and descriptive statistics.

### 2. Feature Engineering
Created additional date-related features:
- Month
- Weekday
- Quarter
- Year

### 3. Monthly Sales Analysis
- Calculated monthly revenue.
- Analysed month-over-month revenue growth.
- Identified the highest and lowest revenue months.
- Visualised monthly revenue trends.

### 4. Category-Wise Analysis
Compared:
- Total revenue
- Average order value
- Total orders

Fashion generated the highest revenue, while Books generated the lowest.

### 5. Customer Analysis
- Calculated customer-wise spending.
- Identified the top 10% customers.
- Calculated cumulative revenue contribution.
- Performed Pareto analysis.

The top 10% of customers contributed 18.94% of total revenue.

## Business Recommendations

1. **Fashion:** Maintain inventory availability and introduce loyalty offers for repeat customers.
2. **Electronics:** Explore product bundles and cross-selling opportunities.
3. **Books:** Introduce combo deals and targeted promotional campaigns.
4. **Monthly Sales:** Investigate the revenue decline observed in August.
5. **Customer Retention:** Test personalised rewards for high-spending customers.

## Project Limitation

The dataset does not contain customer churn labels or activity history. Therefore, actual churn rate calculation and churn prediction were not performed.

This project focuses on sales trends, category performance, and customer spending analysis.

## Project Files

- `Customer_Churn_Sales_Trend_Analysis.ipynb` – Google Colab analysis notebook
- `Customer_Sales_Analysis_Report.pdf` – Business analysis report
- `README.md` – Project documentation

## Conclusion

This project demonstrates how Python-based data analysis can help identify revenue trends, understand category performance, and evaluate customer spending behaviour.

It also demonstrates practical use of data cleaning, feature engineering, aggregation, visualisation, and business insight generation.

---

**Created as part of the InternCircle Data Science & AI Project Series.**
