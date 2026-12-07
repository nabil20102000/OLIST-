# Olist E-commerce Analytics | PostgreSQL & Excel

An end-to-end e-commerce analytics portfolio project using PostgreSQL 18 and Microsoft Excel to analyse sales performance, customer behaviour, product categories, payment methods, seller performance, delivery efficiency, and customer satisfaction using the Brazilian Olist public dataset.

> **Status:** SQL data preparation and core business analysis completed. Excel reporting views, dashboard development, final QA, and documentation are in progress.

## Project Overview

The goal is to transform raw, multi-table e-commerce data into a structured analytical dataset and actionable business insights.

Workflow:
1. Import and inspect the source data in PostgreSQL.
2. Validate row counts, identifiers, missing values, and data quality.
3. Build clean and aggregated SQL views.
4. Analyse business performance using SQL.
5. Prepare reporting datasets for Excel.
6. Build an interactive Excel dashboard.
7. Document findings and present the project as a portfolio case study.

## Tools & Technologies

- **PostgreSQL 18** — querying, cleaning, transformation, aggregation, and analysis
- **pgAdmin** — database management and SQL development
- **Microsoft Excel** — reporting, visualisation, and dashboard development
- **CSV** — data import and export

## Dataset

This project uses the [Brazilian E-Commerce Public Dataset by Olist on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

The source data covers customers, orders, order items, payments, reviews, products, sellers, geolocation, and product category translations.

Raw tables used:
- `customers_raw`
- `orders_raw`
- `order_items_raw`
- `order_payments_raw`
- `order_reviews_raw`
- `products_raw`
- `sellers_raw`
- `geolocation_raw`
- `category_translation_raw`

Raw tables are preserved. Cleaning and transformations are performed through SQL views.

## SQL Workflow & Views

| View | Purpose |
|---|---|
| `vw_clean_orders` | Order data with delivery duration, delivery classification, and data-quality flags |
| `vw_clean_products` | Product data with English category translations |
| `vw_clean_customers` | Customer identifiers and location attributes |
| `vw_clean_sellers` | Seller identifiers and location attributes |
| `vw_clean_order_items` | Order-item data enriched with product and seller details |
| `vw_clean_payments` | Clean payment records |
| `vw_order_payments_agg` | Payment metrics aggregated to one row per order |
| `vw_order_items_agg` | Item, revenue, freight, and seller metrics aggregated to one row per order |
| `vw_master_sales` | Order-level dataset combining orders, customers, items, and payments |
| `vw_order_reviews_agg` | Review metrics aggregated to one row per order |
| `vw_final_analytics` | Final order-level analytical dataset enriched with review metrics |

### Important data modelling decision

Order items and payment records have different levels of detail. Joining both raw tables directly can multiply rows when an order contains multiple items and multiple payment records.

To prevent inflated totals, item and payment data are aggregated separately by `order_id` before being joined into the master order-level dataset.

## Business Analysis Completed

### 1. Overall Sales Performance
- Total orders and unique customers
- Product revenue and freight
- Recorded payment value
- Average product revenue per order
- Average payment value per order

### 2. Monthly Sales Trends
- Monthly order volume and product revenue
- Average order value
- Identification of high-performing months

### 3. Product & Category Performance
- Category revenue and item volume
- Revenue contribution by category
- Average product prices

### 4. Customer Behaviour
- Unique customer count
- One-time versus repeat customers
- Average orders per customer
- High-revenue customer records

### 5. Payment Analysis
- Payment method distribution and value
- Payment method contribution
- Credit-card instalment analysis

### 6. Seller Performance
- Seller revenue and item volume
- Seller-state revenue contribution
- High-performing seller locations

### 7. Delivery Performance
- On-time versus late delivery classification
- Average delivery duration
- Delivery performance by customer state
- Delivery timestamp anomalies

### 8. Customer Satisfaction
- Review score distribution
- Average review score
- Review performance by customer state
- Relationship between delivery performance and review ratings

## Selected Findings

The following results are based on the SQL query outputs generated during the project. Monetary amounts are in Brazilian real (BRL).

| Metric | Result |
|---|---:|
| Total orders | 99,441 |
| Unique customers | 96,096 |
| Product revenue | 13,591,643.70 |
| Freight total | 2,251,909.54 |
| Recorded payment value | 16,008,872.12 |
| Average product revenue per order | 136.68 |
| Average payment per order | 160.99 |
| Average review score | 4.09 |

Additional observations:
- Credit cards represented approximately **78.34%** of recorded payment value.
- Health & Beauty was the highest-revenue category in the category analysis, with **1,258,681.34** in product revenue.
- Approximately **96.88%** of unique customers were one-time customers in the customer analysis.
- The delivery classification output showed **91.88% On Time** and **8.11% Late**.
- Late deliveries had an average review rating of **2.57**, compared with **4.29** for on-time deliveries in the reviewed-order comparison.

These are descriptive findings. The relationship between late delivery and lower review scores is an association, not proof of causation.

## Data Quality & Analytical Notes

- Raw source tables are retained; cleaning and transformations are performed through views.
- Missing product category translations are retained under an `Unknown` category.
- Unusual delivery timestamp sequences are flagged for investigation rather than silently deleted.
- Orders, order items, payment records, and review records are treated as different data grains.
- September and October 2018 appear as incomplete tail periods in the monthly results and should not be compared with complete months without qualification.
- Product revenue, freight, and recorded payment value are reported as separate measures.

**Financial reconciliation note:** Product revenue plus freight totals **15,843,553.24**, while recorded payment value totals **16,008,872.12**. These figures do not currently reconcile. This difference remains an open validation item; the project does not assume that the measures should be identical.

## Planned Excel Dashboard

The next phase is to prepare Excel-ready reporting views, export them, and build an interactive dashboard.

Planned dashboard sections:
- KPI summary
- Monthly sales trend
- Product category performance
- Customer behaviour
- Payment method analysis
- Delivery performance
- Customer review analysis
- State-level comparisons

Planned visuals include monthly revenue trends, category rankings, payment method share, delivery status comparisons, review score distribution, and one-time versus repeat customer analysis.

## Suggested Repository Structure

```text
olist-ecommerce-analytics/
├── README.md
├── sql/
│   ├── 01_data_validation.sql
│   ├── 02_cleaning_views.sql
│   ├── 03_aggregation_views.sql
│   ├── 04_master_analytics_view.sql
│   ├── 05_business_analysis.sql
│   └── 06_excel_reporting_views.sql
├── data/
│   └── (dataset files or download instructions)
├── excel/
│   └── (final dashboard workbook)
└── images/
    └── (dashboard screenshots)
```

This is a suggested structure. Adjust folder and script names to match the files actually committed to the repository.

## How to Reproduce

1. Download the public Olist dataset from the Kaggle source linked above.
2. Create a PostgreSQL database named `olist_ecommerce`.
3. Import the CSV files using the raw table names documented in the SQL scripts.
4. Run the SQL scripts in sequence, beginning with data validation and cleaning.
5. Create the analytical views.
6. Run the business analysis queries.
7. Create and export the Excel reporting views.
8. Import the reporting data into Excel and build/refresh the dashboard.

Document the exact import settings and script execution order as the repository is finalised.

## Current Progress

- [x] Dataset imported into PostgreSQL
- [x] Initial table and duplicate checks
- [x] Clean data views
- [x] Order-level aggregation views
- [x] Master sales and final analytics views
- [x] Core SQL business analysis
- [ ] Final Excel reporting views
- [ ] Export reporting data to Excel
- [ ] Interactive Excel dashboard
- [ ] SQL-to-Excel reconciliation and final QA
- [ ] Final project screenshots and documentation

## Author

Created as a hands-on SQL and Excel portfolio project to develop practical skills in data cleaning, relational data analysis, business intelligence, and dashboard reporting.

---

**Note:** This repository is a work in progress. The README will be updated as the Excel reporting layer, dashboard, and final quality checks are completed.
