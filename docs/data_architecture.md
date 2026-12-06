# Data Warehouse Architecture

## Overview

This project implements a three-layer Medallion Architecture using Microsoft SQL Server to transform raw CRM and ERP data into structured, analytics-ready datasets.

## Architecture Diagram

```mermaid
flowchart TD
    A[CRM Source System] --> C[Bronze Layer]
    B[ERP Source System] --> C
    C --> D[Silver Layer]
    D --> E[Gold Layer]
    E --> F[Exploratory Data Analysis]
    E --> G[Advanced Business Analytics]
    G --> H[Customer and Product Reports]

    style C fill:#CD7F32,color:#fff
    style D fill:#C0C0C0,color:#000
    style E fill:#FFD700,color:#000
```

## Source Systems

- CRM: Customer information, product information and sales transactions.
- ERP: Customer demographics, geographical information and product classifications.
- Source format: CSV files.

## Bronze Layer

- Raw data ingestion using BULK INSERT.
- Preservation of original source data.
- Creation of six source tables.
- Full-load ETL approach.

## Silver Layer

- Data cleansing and standardisation.
- Handling missing and inconsistent values.
- Data type conversions.
- Data enrichment and transformation.
- Preparation of reliable datasets for dimensional modelling.

## Gold Layer

- Integration of CRM and ERP datasets.
- Star schema implementation.
- Creation of customer and product dimensions.
- Creation of a sales fact view.
- Preparation of business-ready datasets.

## Analytics Layer

- Exploratory data analysis.
- Sales performance analysis.
- Customer segmentation.
- Product performance analysis.
- Business KPI reporting.

## Technology Stack

- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- Transact-SQL (T-SQL)
- CSV source files

