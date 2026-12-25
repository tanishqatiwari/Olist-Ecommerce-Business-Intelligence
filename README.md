# Olist E-Commerce Business Intelligence Dashboard

An end-to-end Business Intelligence project analysing Brazilian e-commerce data using **Microsoft Power BI, Power Query and DAX**. The project explores sales performance, product categories, customer satisfaction, payment behaviour, geographic distribution and delivery efficiency.

## Project Overview

The objective of this project was to transform raw e-commerce data into an interactive dashboard that helps understand business performance and identify actionable insights.

Using the Olist Brazilian E-Commerce dataset, I integrated multiple datasets, developed data models, created DAX measures and designed a five-page Power BI dashboard.

## Business KPIs

| KPI | Result |
|---|---:|
| Product Revenue | R$13.59M |
| Total Orders | ~99K |
| Total Items Sold | ~113K |
| Average Order Value | R$136.68 |
| Average Review Score | 4.09 / 5 |
| On-Time Delivery Rate | 91.89% |
| Average Delivery Time | 12.5 days |
| Top 10 Categories Revenue Contribution | 62.36% |

*Note: Revenue is calculated using product item prices and excludes freight charges. The dataset currency is Brazilian Real (BRL).*

## Dashboard Preview

### 1. Business Overview
![Business Overview](Screenshots/Business_Overview.png)

### 2. Geographic & Product Analysis
![Geographic and Product Analysis](Screenshots/Geographic_Product_Analysis.png)

### 3. Product Performance
![Product Performance](Screenshots/Product_Performance.png)

### 4. Customer & Payment Insights
![Customer and Payment Insights](Screenshots/Customer_Payment_Insights.png)

### 5. Delivery Performance
![Delivery Performance](Screenshots/Delivery_Performance.png)

## Key Business Insights

- **Product concentration:** The top 10 product categories contribute 62.36% of total product revenue.
- **Category performance:** Health & Beauty leads in product revenue, while Bed, Bath & Table records the highest number of items sold among the categories compared.
- **Customer satisfaction:** 77.14% of reviews are positive (scores of 4 or 5), while 14.63% are negative (scores of 1 or 2).
- **Delivery performance:** 91.89% of delivered orders arrive on or before the estimated delivery date. Average delivery time is 12.5 days.
- **Delivery and customer experience:** On-time deliveries have an average review score of 4.29, compared with 2.57 for late deliveries.
- **Geographic performance:** São Paulo (SP) is the leading state in the geographic sales analysis.

## Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Data Cleaning and Transformation
- Data Modelling and Relationships
- Data Visualisation
- Business Intelligence and Exploratory Data Analysis

## Project Workflow

1. Imported and explored the Olist e-commerce datasets.
2. Cleaned and transformed data using Power Query.
3. Created relationships between orders, customers, products, payments, reviews and sellers.
4. Developed calculated columns, a date table and DAX measures.
5. Built interactive dashboards to analyse business KPIs and performance trends.
6. Interpreted dashboard results to identify business insights.

## Dataset

**Olist Brazilian E-Commerce Public Dataset**

The dataset contains anonymised Brazilian e-commerce transactions, including orders, customers, products, payments, reviews and sellers.

**Source:** [Olist Brazilian E-Commerce Public Dataset – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

## Repository Structure

```text
Olist-Ecommerce-Business-Intelligence/
│
├── Dashboard/
│   └── commerce_Business_Intelligence.pbix
│
├── Screenshots/
│   ├── Business_Overview.png
│   ├── Geographic_Product_Analysis.png
│   ├── Product_Performance.png
│   ├── Customer_Payment_Insights.png
│   └── Delivery_Performance.png
│
└── README.md
```

## Project Outcome

This project demonstrates the application of data preparation, data modelling, DAX calculations and interactive visualisation to convert raw transactional data into meaningful business intelligence.

It strengthened my practical understanding of Power BI and analytical problem-solving, particularly in identifying trends, evaluating business performance and communicating data-driven insights.

---

**Created as part of my MBA in Business Analytics portfolio.**
