# Data Dictionary

## Overview

This document describes the analytical data model implemented in the Gold layer of the SQL Server data warehouse.

The model consists of two dimension views and one fact view, integrating customer, product and sales information from CRM and ERP source systems.

## 1. Customer Dimension

View: gold.dim_customers

Purpose: Provides consolidated customer information for demographic analysis, geographical analysis, customer segmentation and sales reporting.

| Column | Data Type | Description |
|---|---|---|
| customer_key | BIGINT | Generated surrogate customer key |
| customer_id | INT | Original CRM customer identifier |
| customer_number | NVARCHAR(50) | Business identifier used to integrate customer records |
| first_name | NVARCHAR(50) | Customer first name |
| last_name | NVARCHAR(50) | Customer last name |
| country | NVARCHAR(50) | Customer country |
| marital_status | NVARCHAR(50) | Standardised marital status |
| create_date | DATE | Customer record creation date |
| birthdate | DATE | Customer date of birth |
| gender | NVARCHAR(50) | Consolidated customer gender |

### Source Tables

- silver.crm_cust_info
- silver.erp_cust_az12
- silver.erp_loc_a101

### Business Applications

- Customer demographic analysis
- Geographical sales analysis
- Customer spending analysis
- Customer segmentation
- Customer purchasing behaviour

## 2. Product Dimension

View: gold.dim_products

Purpose: Provides consolidated product information for product performance, category analysis and sales reporting.

| Column | Data Type | Description |
|---|---|---|
| product_key | BIGINT | Generated surrogate product key |
| product_id | INT | Original CRM product identifier |
| product_number | NVARCHAR(50) | Product business identifier |
| product_name | NVARCHAR(50) | Product name |
| category_id | NVARCHAR(50) | Product category identifier |
| category | NVARCHAR(50) | Main product category |
| subcategory | NVARCHAR(50) | Product subcategory |
| maintenance | NVARCHAR(50) | Product maintenance information |
| cost | INT | Product cost |
| product_line | NVARCHAR(50) | Standardised product line |
| start_date | DATE | Product validity start date |

### Source Tables

- silver.crm_prd_info
- silver.erp_px_cat_g1v2

### Business Applications

- Product performance analysis
- Category and subcategory analysis
- Product ranking
- Product portfolio analysis
- Revenue contribution analysis

## 3. Sales Fact

View: gold.fact_sales

Purpose: Stores sales transaction information and connects sales records with customer and product dimensions.

Intended granularity: Individual sales order line.

| Column | Data Type | Description |
|---|---|---|
| order_number | NVARCHAR(50) | Sales order identifier |
| product_key | BIGINT | Logical foreign key to the product dimension |
| customer_key | BIGINT | Logical foreign key to the customer dimension |
| order_date | DATE | Date the order was placed |
| shipping_date | DATE | Date the order was shipped |
| due_date | DATE | Order due date |
| sales_amount | INT | Sales amount associated with the order line |
| quantity | INT | Number of units sold |
| price | INT | Selling price per unit |

### Source Objects

- silver.crm_sales_details
- gold.dim_customers
- gold.dim_products

### Business Applications

- Revenue analysis
- Sales trend analysis
- Customer purchasing analysis
- Product demand analysis
- Order performance analysis
- Cumulative sales analysis

## 4. Key Business Metrics

| Metric | Calculation | Business Purpose |
|---|---|---|
| Total Sales | SUM(sales_amount) | Measure overall sales performance |
| Total Quantity | SUM(quantity) | Measure sales volume |
| Total Orders | COUNT(DISTINCT order_number) | Measure order activity |
| Total Customers | COUNT(DISTINCT customer_key) | Measure purchasing customer base |
| Distinct Products Sold | COUNT(DISTINCT product_key) | Measure product diversity |
| Average Price | AVG(price) | Measure average recorded unit price |
| Customer Lifespan | Months between first and last order | Measure customer purchasing history |
| Customer Recency | Months since last order | Measure recent customer activity |
| Product Lifespan | Months between first and last recorded sale | Measure observed product sales history |
| Product Recency | Months since latest recorded sale | Measure recent product sales activity |
| Average Selling Price | Average of sales amount divided by quantity | Measure average realised unit selling price across order lines |

## 5. Data Conventions

- Unknown categorical values are generally represented as n/a.
- Dates are standardised to SQL DATE format.
- Customer and product surrogate keys are generated using ROW_NUMBER().
- Sales and product cost fields use integer data types.
- The source currency is not explicitly specified in the SQL schema.
- Gold layer relationships are logical rather than physically enforced constraints.
- Unmatched dimension records may produce NULL values because LEFT JOIN operations are used.
- Data types are inferred from the source table definitions and Gold view expressions.

## 6. Data Lineage

| Gold View | Silver Sources |
|---|---|
| dim_customers | crm_cust_info, erp_cust_az12, erp_loc_a101 |
| dim_products | crm_prd_info, erp_px_cat_g1v2 |
| fact_sales | crm_sales_details, with Gold customer and product dimensions |

## 7. Reporting Views

The advanced analytics scripts also define two business reporting views:

### gold.report_customers

Consolidates customer-level purchasing metrics, order activity, sales contribution and customer segmentation.

### gold.report_products

Consolidates product-level sales metrics, customer reach, sales activity and product performance segmentation.

These views support business reporting and decision-making without requiring users to repeatedly construct complex analytical queries.

