# Data Model

## Overview

The Gold layer implements a dimensional data model using a star schema. It consists of one central fact view and two dimension views.

## Star Schema Diagram

```mermaid
erDiagram
    DIM_CUSTOMERS ||--o{ FACT_SALES : customer_key
    DIM_PRODUCTS ||--o{ FACT_SALES : product_key

    DIM_CUSTOMERS {
        bigint customer_key PK
        int customer_id
        string customer_number
        string first_name
        string last_name
        string country
        string marital_status
        date create_date
        date birthdate
        string gender
    }

    DIM_PRODUCTS {
        bigint product_key PK
        int product_id
        string product_number
        string product_name
        string category_id
        string category
        string subcategory
        string maintenance
        int cost
        string product_line
        date start_date
    }

    FACT_SALES {
        string order_number
        bigint product_key FK
        bigint customer_key FK
        date order_date
        date shipping_date
        date due_date
        int sales_amount
        int quantity
        int price
    }
```

## Dimension Views

### gold.dim_customers

Integrates customer information from CRM and ERP source systems to provide a consolidated customer profile.

- Customer identification
- Demographic information
- Geographical information
- Customer registration details

### gold.dim_products

Integrates CRM product information with ERP product classifications.

- Product identification
- Product categories and subcategories
- Product costs
- Product lines
- Active product records

## Fact View

### gold.fact_sales

Contains sales transaction records enriched with customer and product surrogate keys.

The intended granularity is an individual sales order line.

Key measures:

- Sales amount
- Quantity sold
- Selling price

## Relationships

| Dimension | Fact View | Joining Key | Intended Relationship |
|---|---|---|---|
| dim_customers | fact_sales | customer_key | One-to-many |
| dim_products | fact_sales | product_key | One-to-many |

## Design Considerations

- Surrogate keys generated using ROW_NUMBER().
- LEFT JOIN operations used to integrate source systems.
- Active products selected using the product end-date condition.
- Dimensional structure supports customer and product analysis.
- Fact-to-dimension integrity checks support data quality validation.

The primary and foreign keys shown in the diagram represent logical relationships. Physical key constraints are not enforced because the Gold layer objects are implemented as SQL views.

