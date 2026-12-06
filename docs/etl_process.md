# ETL Process Documentation

## 1. Overview

The ETL pipeline integrates data from CRM and ERP source systems into a centralised SQL Server data warehouse.

The pipeline follows a three-layer Medallion Architecture, separating raw data ingestion, data transformation and business-ready data modelling.

## 2. Extract — Bronze Layer

### Data Sources

CRM:
- Customer information
- Product information
- Sales transactions

ERP:
- Customer demographics
- Customer geographical information
- Product classifications

### Extraction Method

- CSV file ingestion using BULK INSERT.
- Raw data stored in six Bronze tables.
- Full-load approach using table truncation and reloading.
- Stored procedures used to manage data ingestion.

## 3. Transform — Silver Layer

The Silver layer applies data cleaning, standardisation and business rules to improve data quality and consistency.

### CRM Customer Information

Table: silver.crm_cust_info

| Data Quality Issue | Transformation |
|---|---|
| Duplicate customer records | Retain the latest record per customer ID using ROW_NUMBER() |
| Unwanted spaces | Apply TRIM() to first and last names |
| Inconsistent marital status | Convert S and M to Single and Married |
| Inconsistent gender values | Convert F and M to Female and Male |
| Unknown demographic values | Replace unrecognised values with n/a |

### CRM Product Information

Table: silver.crm_prd_info

| Data Quality Issue | Transformation |
|---|---|
| Combined product and category identifiers | Extract category ID and product key using SUBSTRING() |
| Inconsistent category identifiers | Replace hyphens with underscores |
| Missing product costs | Replace NULL costs with zero |
| Abbreviated product lines | Map codes to Mountain, Road, Other Sales and Touring |
| Product validity periods | Recalculate end dates using LEAD() |
| Inconsistent date types | Convert product dates to DATE |

### CRM Sales Transactions

Table: silver.crm_sales_details

| Data Quality Issue | Transformation |
|---|---|
| Zero or incorrectly formatted dates | Replace zero or non-eight-digit dates with NULL |
| Numeric date values | Convert to SQL DATE format |
| Missing or inconsistent sales amounts | Recalculate using quantity multiplied by absolute selling price |
| Missing or non-positive selling prices | Derive price from sales amount divided by quantity |
| Division by zero | Apply NULLIF() to the quantity denominator |

### ERP Customer Demographics

Table: silver.erp_cust_az12

| Data Quality Issue | Transformation |
|---|---|
| Inconsistent customer identifiers | Remove NAS prefix where present |
| Future birthdates | Replace with NULL |
| Inconsistent gender descriptions | Standardise to Male, Female or n/a |

### ERP Customer Locations

Table: silver.erp_loc_a101

| Data Quality Issue | Transformation |
|---|---|
| Inconsistent customer identifiers | Remove hyphens |
| Abbreviated country names | Convert DE to Germany |
| Multiple country codes | Convert US and USA to United States |
| Missing country information | Replace NULL and blank values with n/a |
| Unwanted spaces | Apply TRIM() |

### ERP Product Categories

Table: silver.erp_px_cat_g1v2

- Preserve product category identifiers.
- Retain category and subcategory descriptions.
- Retain maintenance information.
- Prepare product classification data for Gold layer integration.

## 4. Load — Gold Layer

The Gold layer integrates transformed datasets into a dimensional model using SQL views.

### Customer Dimension

View: gold.dim_customers

- Integrate CRM customer records with ERP demographic and location information.
- Generate surrogate customer keys using ROW_NUMBER().
- Prioritise CRM gender information.
- Use ERP gender information when CRM gender is unavailable.

### Product Dimension

View: gold.dim_products

- Integrate CRM product records with ERP product classifications.
- Generate surrogate product keys using ROW_NUMBER().
- Retain active product records where the end date is NULL.

### Sales Fact

View: gold.fact_sales

- Integrate sales transactions with customer and product dimensions.
- Replace source identifiers with dimensional surrogate keys.
- Expose order dates, shipping dates, due dates and sales measures.

## 5. Data Quality Checks

The SQL scripts include exploratory and validation queries covering:

- Duplicate and missing customer identifiers.
- Duplicate and missing product identifiers.
- Unwanted whitespace.
- Missing and negative product costs.
- Inconsistent categorical values.
- Invalid product validity periods.
- Invalid sales date formats.
- Incorrect order, shipping and due date sequences.
- Sales, quantity and price inconsistencies.
- Out-of-range customer birthdates.
- Missing customer dimension references.

These checks are used to investigate data quality issues. Not every identified issue is automatically corrected by the ETL pipeline.

## 6. ETL Execution and Monitoring

The stored procedures incorporate:

- Full-load processing.
- Table truncation before reloading.
- Table-level execution messages.
- Individual table load duration.
- Total batch execution duration.
- TRY-CATCH error handling.

The Silver tables also contain a dwh_create_date column to record warehouse insertion timestamps.

## 7. SQL Techniques

- BULK INSERT
- Stored procedures
- SQL views
- CASE expressions
- ROW_NUMBER()
- LEAD()
- LEFT JOIN
- TRIM()
- SUBSTRING()
- REPLACE()
- CAST()
- ISNULL()
- COALESCE()
- NULLIF()
- TRY-CATCH
- DATEDIFF()

## 8. Current Limitations and Future Improvements

- The pipeline uses full loads rather than incremental loading.
- Local source file paths require configuration before execution.
- Surrogate keys are generated dynamically through views.
- Historical product versions are excluded from the Gold product dimension.
- Additional validation is required for malformed calendar dates.
- Sales and price corrections require further consistency checks.
- Persistent ETL audit tables could improve monitoring.
- Automated scheduling and comprehensive referential integrity testing could improve production readiness.

