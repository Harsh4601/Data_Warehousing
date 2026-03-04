# SQL Data Warehouse Project

A full end-to-end **Data Warehousing** solution built on **Microsoft SQL Server**, implementing a classic **Medallion Architecture** (Bronze → Silver → Gold) to ingest, clean, transform, and expose data from CRM and ERP source systems for advanced business analytics.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Data Sources](#data-sources)
- [ETL Pipeline](#etl-pipeline)
  - [Bronze Layer — Raw Ingestion](#bronze-layer--raw-ingestion)
  - [Silver Layer — Cleansing & Transformation](#silver-layer--cleansing--transformation)
  - [Gold Layer — Analytics-Ready Views](#gold-layer--analytics-ready-views)
- [Data Model](#data-model)
- [Advanced Analytics](#advanced-analytics)
- [Data Quality Checks](#data-quality-checks)
- [Getting Started](#getting-started)
- [Future Improvements](#future-improvements)
- [License](#license)

---

## Project Overview

This project demonstrates a production-style data warehouse built entirely in SQL. Raw data from two source systems — a **CRM** (Customer Relationship Management) and an **ERP** (Enterprise Resource Planning) — is ingested, standardised, and transformed into a clean **Star Schema** that supports a wide range of analytical queries.

Key goals:
- Centralise disparate source data into a single warehouse database.
- Apply consistent data quality rules across all ingestion layers.
- Expose business-ready dimension and fact views for reporting and analytics.
- Demonstrate advanced SQL analytical patterns (window functions, CTEs, segmentation, time-series analysis).

---

## Architecture

The warehouse follows the **Medallion Architecture** pattern with three distinct layers:

```
  CSV Files (CRM & ERP)
         │
         ▼
  ┌─────────────┐
  │   BRONZE    │  ← Raw data loaded via BULK INSERT (no transformation)
  └─────────────┘
         │
         ▼
  ┌─────────────┐
  │   SILVER    │  ← Cleansed, deduplicated, type-corrected, normalised
  └─────────────┘
         │
         ▼
  ┌─────────────┐
  │    GOLD     │  ← Star Schema views (dim_customers, dim_products, fact_sales)
  └─────────────┘
         │
         ▼
  Analytics / BI Tools
```

All three layers live as schemas inside a single `DataWarehouse` SQL Server database.

---

## Project Structure

```
SQL-Data-Warehouse_Project/
│
├── scripts/
│   ├── init_database.sql                  # Creates the DataWarehouse DB and schemas
│   └── advance_data_analytics/
│       ├── 01_database_exploration.sql    # Explore tables and columns via INFORMATION_SCHEMA
│       ├── change_over_time_analysis.sql  # Trend & time-series analysis
│       ├── cumulative_analysis.sql        # Running totals and cumulative metrics
│       ├── performance_analysis.sql       # YoY product performance with window functions
│       ├── part_to_whole_analysis.sql     # Category contribution as % of total
│       ├── data segmentation 1.sql        # Customer / product segmentation
│       ├── datsegmentation_based_on-spending_behaviour.sql  # Spend-based segmentation
│       └── build customer_report&_creating_view.sql         # Customer report view
│
├── bronze/
│   ├── ddl_bronze.sql    # DDL: creates all 6 raw Bronze tables
│   └── proc_bronze.sql   # Stored procedure: BULK INSERTs CSV data into Bronze
│
├── silver/
│   ├── ddl_silver.sql    # DDL: creates all 6 cleansed Silver tables (+ dwh_create_date audit column)
│   └── proc_silver.sql   # Stored procedure: transforms & loads Bronze → Silver
│
├── gold/
│   └── ddl_gold.sql      # Creates 3 Gold views: dim_customers, dim_products, fact_sales
│
├── test/
│   ├── quality_check_silver.sql   # Data quality assertions for Silver tables
│   └── quality_checks_gold.sql    # Data quality assertions for Gold views
│
├── datasets/             # Source CSV files (not committed — add your own)
├── docs/                 # Documentation assets
├── integartion model.png # Entity integration diagram
└── README.md
```

---

## Data Sources

Two source systems feed the warehouse, each provided as CSV files:

### CRM (Customer Relationship Management)
| File | Description |
|---|---|
| `cust_info.csv` | Customer master — ID, name, gender, marital status, create date |
| `prd_info.csv` | Product catalogue — ID, key, name, cost, product line, effective dates |
| `sales_details.csv` | Sales transactions — order number, product key, customer ID, dates, sales, quantity, price |

### ERP (Enterprise Resource Planning)
| File | Description |
|---|---|
| `cust_az12.csv` | Customer demographics — customer ID, birth date, gender |
| `loc_a101.csv` | Customer location — customer ID, country |
| `px_cat_g1v2.csv` | Product categories — category ID, category, subcategory, maintenance flag |

---

## ETL Pipeline

### Bronze Layer — Raw Ingestion

**Script:** `bronze/proc_bronze.sql`  
**Invoke:** `EXEC bronze.load_bronze;`

The Bronze stored procedure:
- **Truncates** each Bronze table before loading (full refresh).
- Uses `BULK INSERT` to load CSV files directly into SQL Server with no transformation.
- Tracks per-table and total batch load durations using `DATEDIFF`.
- Wraps execution in `TRY/CATCH` with descriptive error logging.

Six tables are loaded:

| Table | Source |
|---|---|
| `bronze.crm_cust_info` | CRM customer master |
| `bronze.crm_prd_info` | CRM product catalogue |
| `bronze.crm_sales_details` | CRM sales transactions |
| `bronze.erp_cust_az12` | ERP customer demographics |
| `bronze.erp_loc_a101` | ERP customer locations |
| `bronze.erp_px_cat_g1v2` | ERP product categories |

---

### Silver Layer — Cleansing & Transformation

**Script:** `silver/proc_silver.sql`  
**Invoke:** `EXEC silver.load_silver;`

The Silver stored procedure reads from Bronze and applies the following transformations before inserting into Silver:

| Transformation | Details |
|---|---|
| **Deduplication** | `ROW_NUMBER() OVER (PARTITION BY cst_id ORDER BY cst_create_date DESC)` keeps only the most recent customer record |
| **String trimming** | `TRIM()` applied to all string fields to remove leading/trailing whitespace |
| **Gender normalisation** | Codes `'F'`/`'FEMALE'` → `'Female'`, `'M'`/`'MALE'` → `'Male'`, else `'n/a'` |
| **Marital status normalisation** | `'S'` → `'Single'`, `'M'` → `'Married'`, else `'n/a'` |
| **Product line mapping** | Single-letter codes expanded: `'M'` → `'Mountain'`, `'R'` → `'Road'`, `'T'` → `'Touring'`, `'S'` → `'Other Sales'` |
| **Product key parsing** | Category ID extracted from prefix; product number extracted from remainder |
| **Derived product end date** | Calculated as one day before the next product version's start date using `LEAD()` |
| **Date validation** | Integer date values validated for length and range; `0` and malformed dates replaced with `NULL` |
| **Sales recalculation** | If `sls_sales` is NULL, zero, or inconsistent with `quantity × price`, it is recalculated |
| **Price derivation** | Invalid prices derived as `sls_sales / sls_quantity` |
| **Country code mapping** | `'DE'` → `'Germany'`, `'US'`/`'USA'` → `'United States'`; blanks set to `'n/a'` |
| **ERP ID prefix removal** | `'NAS'` prefix stripped from ERP customer IDs before joining |
| **Audit column** | `dwh_create_date DATETIME2 DEFAULT GETDATE()` added to every Silver table |

---

### Gold Layer — Analytics-Ready Views

**Script:** `gold/ddl_gold.sql`

The Gold layer implements a **Star Schema** using SQL views. No data is stored — views query Silver on the fly, ensuring results are always current.

#### `gold.dim_customers`
Combines CRM customer master with ERP demographics and location data.

| Column | Description |
|---|---|
| `customer_key` | Surrogate key (ROW_NUMBER) |
| `customer_id` | Original CRM customer ID |
| `customer_number` | Customer business key |
| `first_name`, `last_name` | Customer name |
| `country` | From ERP location |
| `marital_status` | Normalised marital status |
| `gender` | CRM gender preferred; fallback to ERP |
| `birthdate` | From ERP demographics |
| `create_date` | Original CRM record creation date |

#### `gold.dim_products`
Current product catalogue only — historical versions filtered out via `WHERE prd_end_dt IS NULL`.

| Column | Description |
|---|---|
| `product_key` | Surrogate key |
| `product_id`, `product_number` | Product identifiers |
| `product_name` | Full product name |
| `category`, `subcategory` | From ERP category master |
| `maintenance` | Maintenance classification |
| `cost`, `product_line` | Pricing and line info |
| `start_date` | Product effective start date |

#### `gold.fact_sales`
Central fact table joining sales transactions to dimension surrogate keys.

| Column | Description |
|---|---|
| `order_number` | Sales order ID |
| `product_key` | FK to `dim_products` |
| `customer_key` | FK to `dim_customers` |
| `order_date`, `shipping_date`, `due_date` | Order lifecycle dates |
| `sales_amount`, `quantity`, `price` | Transactional metrics |

---

## Data Model

The Gold layer implements a standard **Star Schema**:

```
                ┌──────────────────┐
                │  dim_customers   │
                │  (customer_key)  │
                └────────┬─────────┘
                         │
┌──────────────────┐     │     ┌──────────────────┐
│  dim_products    │     │     │    fact_sales     │
│  (product_key)   ├─────┼─────│  order_number     │
└──────────────────┘     │     │  product_key  (FK)│
                         └─────│  customer_key (FK)│
                               │  order_date        │
                               │  sales_amount      │
                               │  quantity / price  │
                               └──────────────────┘
```

---

## Advanced Analytics

The `scripts/advance_data_analytics/` folder contains ready-to-run analytical queries that demonstrate the value of the Gold layer:

| Script | Technique | Business Question |
|---|---|---|
| `01_database_exploration.sql` | `INFORMATION_SCHEMA` | What tables and columns exist in the warehouse? |
| `change_over_time_analysis.sql` | `DATE_TRUNC`, aggregation | How do sales trend month-over-month and year-over-year? |
| `cumulative_analysis.sql` | `SUM() OVER (ORDER BY ...)` | What are the running totals of revenue over time? |
| `performance_analysis.sql` | `LAG()`, `AVG() OVER()` | Is each product selling above/below its historical average? How does this year compare to last year? |
| `part_to_whole_analysis.sql` | Ratio aggregation | What percentage of total revenue does each category contribute? |
| `data segmentation 1.sql` | `CASE` / range bucketing | How do customers or products segment by cost/volume tiers? |
| `datsegmentation_based_on-spending_behaviour.sql` | Spend bucketing | Which customers are high-value, mid-tier, or low-spend? |
| `build customer_report&_creating_view.sql` | Joined aggregation + `CREATE VIEW` | Consolidated customer report with lifetime value metrics |

---

## Data Quality Checks

Run after each Silver load to verify data integrity:

**`test/quality_check_silver.sql`** checks:
- No NULL or duplicate primary keys (`cst_id`, `prd_id`)
- No leading/trailing whitespace in key string fields
- No negative or NULL product costs
- No invalid date ranges (start date > end date, order date > ship/due date)
- Sales consistency: `sls_sales = sls_quantity × sls_price`
- Birthdate range: between `1924-01-01` and today
- Distinct value inspection for categorical fields (gender, marital status, product line, country)

**`test/quality_checks_gold.sql`** checks the Gold views for referential integrity and completeness.

---

## Getting Started

### Prerequisites
- Microsoft SQL Server (2016 or later recommended)
- SQL Server Management Studio (SSMS) or Azure Data Studio
- Source CSV files placed in the paths referenced by `proc_bronze.sql`

### Setup Steps

1. **Create the database and schemas:**
   ```sql
   -- Run: scripts/init_database.sql
   USE master;
   CREATE DATABASE DataWarehouse;
   USE DataWarehouse;
   CREATE SCHEMA bronze;
   CREATE SCHEMA silver;
   CREATE SCHEMA gold;
   ```

2. **Create Bronze tables:**
   ```sql
   -- Run: bronze/ddl_bronze.sql
   ```

3. **Create Silver tables:**
   ```sql
   -- Run: silver/ddl_silver.sql
   ```

4. **Create Gold views:**
   ```sql
   -- Run: gold/ddl_gold.sql
   ```

5. **Update CSV file paths** in `bronze/proc_bronze.sql` to match your local dataset paths.

6. **Load Bronze layer:**
   ```sql
   EXEC bronze.load_bronze;
   ```

7. **Load Silver layer:**
   ```sql
   EXEC silver.load_silver;
   ```

8. **Run quality checks:**
   ```sql
   -- Run: test/quality_check_silver.sql
   -- Run: test/quality_checks_gold.sql
   ```

9. **Query the Gold layer:**
   ```sql
   SELECT * FROM gold.dim_customers;
   SELECT * FROM gold.dim_products;
   SELECT * FROM gold.fact_sales;
   ```

---

## Future Improvements

- **Automate ETL** using SQL Server Agent jobs, Apache Airflow, or Azure Data Factory pipelines.
- **Incremental loading** with Change Data Capture (CDC) to avoid full truncate-reload on large datasets.
- **BI integration** — connect Power BI or Tableau directly to the Gold views for interactive dashboards.
- **SCD Type 2** on `dim_customers` and `dim_products` to track historical attribute changes over time.
- **Data lineage** documentation and automated data catalogue metadata.

---

## License

This project is released under the [MIT License](SQL-Data-Warehouse_Project/LICENSE).
