# End-to-End SQL Data Warehouse & Business Analytics

## Project Overview

This project demonstrates the development of an end-to-end SQL Server data warehouse and business analytics solution, transforming raw CRM and ERP data into structured, analytics-ready datasets.

The project implements a three-layer Medallion Architecture, incorporating ETL pipelines, data cleansing, dimensional modelling, exploratory data analysis, advanced analytics and business reporting.

The objective is to establish a reliable analytical foundation that supports data-driven decision-making across sales, customer management and product performance.

## Business Objectives

- Integrate data from multiple source systems into a centralised data warehouse.
- Improve data quality through cleansing, standardisation and transformation.
- Develop a dimensional data model for efficient business reporting.
- Evaluate sales performance and historical revenue trends.
- Understand customer purchasing behaviour through segmentation.
- Identify high-performing and low-performing products.
- Develop reusable SQL reporting views for business decision-making.

## Tools and Technologies

| Technology | Application |
|---|---|
| Microsoft SQL Server | Database management and data warehousing |
| SQL Server Management Studio (SSMS) | SQL development and execution |
| Transact-SQL (T-SQL) | Data transformation and analytics |
| CSV | Source data format |
| Mermaid | Architecture and data model visualisation |
| GitHub | Version control and project documentation |

## Data Sources

The project integrates six CSV datasets from two source systems.

### CRM Source System

- Customer information
- Product information
- Sales transactions

### ERP Source System

- Customer demographic information
- Customer geographical information
- Product category and subcategory information

The source datasets are integrated to provide a consolidated view of customers, products and sales transactions.

## Data Warehouse Architecture

The project follows a three-layer Medallion Architecture.

```mermaid
flowchart TD
    A[CRM Source Data] --> C[Bronze Layer]
    B[ERP Source Data] --> C
    C --> D[Silver Layer]
    D --> E[Gold Layer]
    E --> F[Exploratory Data Analysis]
    E --> G[Advanced Business Analytics]
    G --> H[Customer and Product Reports]

    style C fill:#CD7F32,color:#fff
    style D fill:#C0C0C0,color:#000
    style E fill:#FFD700,color:#000
```

### Bronze Layer — Raw Data

- Ingests raw CSV files using BULK INSERT.
- Preserves original source data.
- Implements full-load ingestion using stored procedures.
- Records execution duration and loading messages.

### Silver Layer — Cleaned and Transformed Data

- Removes duplicate customer records.
- Standardises categorical and demographic values.
- Handles missing and inconsistent data.
- Transforms customer and product identifiers.
- Corrects inconsistent sales values.
- Standardises date formats.
- Prepares datasets for dimensional modelling.

### Gold Layer — Business-Ready Data

- Integrates transformed CRM and ERP data.
- Implements a star schema.
- Generates surrogate customer and product keys.
- Creates reusable fact and dimension views.
- Provides structured datasets for analytical reporting.

[View detailed architecture documentation](docs/data_architecture.md)

## Dimensional Data Model

The Gold layer consists of one central sales fact view and two dimension views.

```mermaid
erDiagram
    DIM_CUSTOMERS ||--o{ FACT_SALES : customer_key
    DIM_PRODUCTS ||--o{ FACT_SALES : product_key

    DIM_CUSTOMERS {
        bigint customer_key PK
        int customer_id
        string customer_number
        string country
        string gender
        date birthdate
    }

    DIM_PRODUCTS {
        bigint product_key PK
        int product_id
        string product_name
        string category
        string subcategory
        int cost
    }

    FACT_SALES {
        string order_number
        bigint customer_key FK
        bigint product_key FK
        date order_date
        int sales_amount
        int quantity
        int price
    }
```

| Gold View | Description |
|---|---|
| gold.dim_customers | Consolidated customer information |
| gold.dim_products | Integrated product and category information |
| gold.fact_sales | Sales transactions and associated business measures |

[View detailed data model](docs/data_model.md)

[View data dictionary](docs/data_dictionary.md)

## ETL Pipeline

The ETL pipeline extracts raw source data, applies transformation rules and prepares business-ready datasets.

Key transformations include:

- Customer record deduplication.
- Customer identifier standardisation.
- Gender and marital status standardisation.
- Country name standardisation.
- Product category extraction.
- Product validity date recalculation.
- Sales amount and selling price corrections.
- CRM and ERP data integration.

The pipeline incorporates stored procedures, execution monitoring, error handling and data quality investigation queries.

[View detailed ETL documentation](docs/etl_process.md)

## Exploratory Data Analysis

The exploratory analysis evaluates the structure, distribution and overall performance of the business data.

### Business KPIs

- Total sales
- Total quantity sold
- Average selling price
- Total orders
- Total products
- Total customers

![Business KPI Summary](results/Overall_kpi.png)

### Magnitude Analysis

- Customer distribution by country and gender.
- Product distribution by category.
- Average product cost by category.
- Revenue contribution by category and customer.
- Quantity sold by country.

### Ranking Analysis

- Top five products by revenue.
- Bottom five products by revenue.
- Top ten customers by revenue.
- Customers with the lowest order frequency.

![Top Performing Products](results/top_products.png)

## Advanced Business Analytics

### 1. Sales Trend Analysis

Evaluates monthly sales, purchasing customers and quantity sold to understand changes in business performance over time.

![Monthly Sales](results/monthly_sales.png)

### 2. Cumulative Sales Analysis

Uses SQL window functions to calculate running sales totals and expanding average prices across annual reporting periods.

![Cumulative Sales](results/Cummulative_Analysis.png)

### 3. Product Performance Analysis

Compares annual product sales against historical average sales and the previous available year's sales to identify improving and declining product performance.

### 4. Part-to-Whole Analysis

Calculates the percentage contribution of each product category to overall sales, supporting revenue concentration analysis.

![Category Contribution](results/category_contribution.png)

### 5. Customer Segmentation

Classifies customers into VIP, Regular and New segments based on purchasing lifespan and total spending.

The segmentation framework supports targeted marketing, customer retention and repeat purchase strategies.

![Customer Segmentation](results/customer_segmentation.png)

### 6. Product Cost Segmentation

Groups products into cost-based segments to evaluate product portfolio composition and cost distribution.

![Product Segmentation](results/product_Segmentation.png)

## Business Reporting Views

### Customer Performance Report

SQL View: gold.report_customers

Consolidates customer-level purchasing behaviour and performance metrics, including:

- Total sales and orders
- Total quantity purchased
- Distinct products purchased
- Customer lifespan and recency
- Average order value
- Average monthly spending
- Customer segmentation

![Customer Report](results/customer_report.png)

### Product Performance Report

SQL View: gold.report_products

Consolidates product-level sales performance metrics, including:

- Total sales and orders
- Total quantity sold
- Distinct purchasing customers
- Product lifespan and recency
- Average selling price
- Average order revenue
- Average monthly revenue
- Product performance segmentation

![Product Report](results/product_report.png)

## Business Value

The analytical framework supports business decision-making in the following areas:

| Business Area | Analytical Value |
|---|---|
| Sales Management | Monitor revenue trends and sales performance |
| Customer Management | Identify customer segments and retention opportunities |
| Product Strategy | Evaluate product performance and portfolio composition |
| Marketing | Support targeted customer engagement strategies |
| Business Planning | Understand historical demand and purchasing patterns |
| Management Reporting | Provide reusable and consistent business metrics |

[View detailed business analytics documentation](results/business_insights.md)

## SQL Skills Demonstrated

- Database and schema creation
- ETL pipeline development
- Stored procedures
- Data cleansing and transformation
- Dimensional modelling
- Fact and dimension views
- Common Table Expressions (CTEs)
- Window functions
- Aggregate functions
- Joins and subqueries
- CASE expressions
- Date and time functions
- Customer and product segmentation
- Business KPI development
- Error handling and execution monitoring

## Repository Structure

```text
sql-data-warehouse-and-analytics/
|
|-- datasets/
|   |-- source_crm/
|   |-- source_erp/
|
|-- scripts/
|   |-- 01_bronze.sql
|   |-- 02_silver.sql
|   |-- 03_gold.sql
|
|-- analytics/
|   |-- 01_exploratory_data_analysis.sql
|   |-- 02_advanced_analytics.sql
|
|-- docs/
|   |-- data_architecture.md
|   |-- data_model.md
|   |-- etl_process.md
|   |-- data_dictionary.md
|
|-- results/
|   |-- query_outputs/
|   |-- business_insights.md
|   |-- Overall_kpi.png
|   |-- Cummulative_Analysis.png
|   |-- category_contribution.png
|   |-- customer_report.png
|   |-- customer_segmentation.png
|   |-- monthly_sales.png
|   |-- product_Segmentation.png
|   |-- product_report.png
|   |-- top_products.png
|
|-- README.md
```

## How to Run the Project

### Prerequisites

- Microsoft SQL Server 2022 or later
- SQL Server Management Studio
- Access to the source CSV datasets
- Appropriate database and file access permissions

### Execution Steps

1. Clone or download this repository.
2. Configure the CSV file paths in the Bronze SQL script.
3. Execute the database and schema creation statements.
4. Create the Bronze tables and execute the Bronze loading procedure.
5. Create the Silver tables and execute the Silver transformation procedure.
6. Create the Gold dimension and fact views.
7. Execute the exploratory data analysis queries.
8. Execute the advanced analytics queries.
9. Create and query the customer and product reporting views.

Ensure that the scripts reference the correct database and that view and procedure definitions are executed in separate SQL batches where required.

## Project Limitations

- The ETL pipeline uses full loads rather than incremental loading.
- Source file paths require local configuration.
- Surrogate keys are generated dynamically through SQL views.
- Customer and product segmentation relies on predefined thresholds.
- Historical sales analysis does not provide predictive forecasts.
- Revenue analysis does not directly measure profitability.
- Additional automated data quality testing is required for production deployment.

## Future Enhancements

- Incremental ETL processing.
- Automated pipeline scheduling.
- Persistent ETL audit and monitoring tables.
- Interactive Power BI dashboards.
- RFM customer segmentation.
- Customer lifetime value analysis.
- Sales and demand forecasting.
- Profitability and margin analysis.

## Project Status

Core data warehouse and analytical SQL scripts developed.

Further code validation, portability improvements and automated data quality testing are planned.

## Data Source

The datasets used in this project were obtained from the Data with Baraa SQL Data Warehouse project.

The data represents CRM and ERP systems and is used for educational and portfolio development purposes.

### CRM Data

- Customer information
- Product information
- Sales transactions

### ERP Data

- Customer demographic information
- Customer geographical information
- Product category information

The source files are retained in their original format to demonstrate the complete ETL process, from raw data ingestion to business-ready analytical datasets.

All original dataset credits belong to their respective creators.

## Acknowledgements

This project was developed as part of my independent learning and professional portfolio in data analytics and data engineering.

- **Original Project and Dataset:** Data with Baraa
- **Source Repository:** https://github.com/DataWithBaraa/sql-data-warehouse-project
- **Learning Resource:** Data with Baraa – SQL Data Warehouse and Analytics tutorials

The original learning resources provided the foundation for implementing the Medallion Architecture, ETL processes, dimensional modelling and SQL-based business analytics.

Through this project, I developed practical experience in SQL Server, data transformation, data quality validation, analytical querying, business reporting and technical documentation.

## Author

Sreeja Alaparthy

MSc Business Analytics & AI
Warwick Business School, University of Warwick

Interests: Business Analytics, Data Analytics, Data Engineering and Business Intelligence.

