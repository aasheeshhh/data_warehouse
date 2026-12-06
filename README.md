# SQL Data Warehouse

An end-to-end SQL Server data warehouse built with a three-layer Medallion architecture. The pipeline ingests CRM and ERP CSV extracts, retains raw data in Bronze, cleans and standardizes it in Silver, and exposes integrated analytical views through a Gold-layer star schema.

## Architecture

![Warehouse architecture](docs/images/architecture.svg)

| Layer | Purpose | Implementation |
|---|---|---|
| Bronze | Raw source landing and traceability | SQL Server tables loaded from CSV using `BULK INSERT` |
| Silver | Cleansing, standardization and enrichment | SQL Server tables populated from Bronze |
| Gold | Business-ready analytics | Customer and product dimensions plus a sales fact view |

## Data lineage

![CRM and ERP data lineage](docs/images/data-flow.svg)

The warehouse combines:
- CRM: customer information, product information and sales details.
- ERP: customer demographics, customer location and product category attributes.

## Gold data model

![Gold star schema](docs/images/star-schema.svg)

| Gold view | Purpose |
|---|---|
| `gold.dim_customers` | Customer details enriched with ERP demographic and geographic data |
| `gold.dim_products` | Current product details enriched with ERP category information |
| `gold.fact_sales` | Sales transactions linked to customer and product dimension keys |

The fact view joins to the dimension views through `customer_key` and `product_key`.

## Engineering highlights

- Full-refresh ingestion of six CRM and ERP CSV extracts.
- SQL Server `BULK INSERT`, `TRUNCATE` and `INSERT` operations.
- Per-table and batch load-duration logging.
- `TRY...CATCH` error handling in the load procedures.
- Customer deduplication using `ROW_NUMBER()`, retaining the latest CRM record.
- Standardization of names, gender, marital status, country and product-line values.
- Date parsing and invalid-date handling.
- Sales amount correction and unit-price derivation.
- CRM/ERP integration with source-priority logic for customer gender.
- Gold analytical views following a star-schema structure.

## Technology

- Microsoft SQL Server
- T-SQL
- SQL Server Management Studio (SSMS)
- CSV source extracts
- Git and GitHub

## Repository structure

```text
data_warehouse/
├── docs/
│   ├── images/
│   │   ├── architecture.svg
│   │   ├── data-flow.svg
│   │   └── star-schema.svg
│   ├── data_catalog.md
│   └── naming_conventions.md
├── scripts/
│   ├── init_database.sql
│   ├── bronze_layer/
│   ├── silver_layer/
│   └── gold_layer/
├── tests/
└── README.md
```

## Setup and execution

### Prerequisites

1. Microsoft SQL Server.
2. SSMS or another SQL Server-compatible client.
3. The six source CSV files used by the load procedure.
4. Permission to create databases, schemas, tables and views, and execute `BULK INSERT`.

### 1. Clone the repository

```bash
git clone https://github.com/aasheeshhh/data_warehouse.git
cd data_warehouse
```

### 2. Prepare the source files

Place the extracts in this structure:

```text
datasets/
├── source_crm/
│   ├── cust_info.csv
│   ├── prd_info.csv
│   └── sales_details.csv
└── source_erp/
    ├── loc_a101.csv
    ├── cust_az12.csv
    └── px_cat_g1v2.csv
```

The files must have the column order and format expected by the Bronze table definitions.

### 3. Configure file paths

Edit the six `BULK INSERT` paths in `scripts/bronze_layer/prod_load_bronze.sql`. Replace the current machine-specific Windows paths with paths accessible to the SQL Server service account.

**Important:** `BULK INSERT` reads files from the SQL Server service's file-system context. A file being accessible to your Windows login does not automatically mean the SQL Server service can read it.

### 4. Create the database and schemas

Run these scripts in SSMS, in order:

1. `scripts/init_database.sql`
2. `scripts/bronze_layer/ddl_bronze.sql`
3. `scripts/silver_layer/ddl_silver.sql`
4. `scripts/gold_layer/ddl_gold.sql`

### 5. Create the loading procedures

Run:

1. `scripts/bronze_layer/prod_load_bronze.sql`
2. `scripts/silver_layer/proc_load_silver.sql`

### 6. Execute the ETL pipeline

```sql
USE DataWarehouse;
GO

EXEC bronze.load_bronze;
GO

EXEC silver.load_silver;
GO
```

The Gold views are available after the Bronze and Silver loads complete.

### 7. Query the Gold layer

```sql
USE DataWarehouse;
GO

SELECT TOP (100) * FROM gold.dim_customers;
SELECT TOP (100) * FROM gold.dim_products;
SELECT TOP (100) * FROM gold.fact_sales;
GO
```

Example: sales by product category.

```sql
SELECT
    p.category,
    SUM(f.sales_amount) AS total_sales,
    SUM(f.quantity) AS units_sold
FROM gold.fact_sales AS f
LEFT JOIN gold.dim_products AS p
    ON f.product_key = p.product_key
GROUP BY p.category
ORDER BY total_sales DESC;
```

## Project documentation

- [Gold Layer Data Catalog](docs/data_catalog.md)
- [Naming Conventions](docs/naming_conventions.md)

## Implementation notes and limitations

- Bronze and Silver use full-refresh loading (`TRUNCATE` followed by reload); incremental loading is not implemented in the current procedures.
- The Bronze procedure contains machine-specific file paths that must be configured before execution.
- Gold objects are views, not physically materialized fact and dimension tables.
- Surrogate keys are generated with `ROW_NUMBER()` inside views. They are query-time identifiers and are not persisted stable keys.
- The procedures print errors in their `CATCH` blocks. Review execution output carefully; a printed error must not be mistaken for a successful load.
- `init_database.sql` drops and recreates the `DataWarehouse` database when it already exists. This permanently deletes its contents. Do not run it against a database you need to preserve.
- The repository documents a SQL Server batch ETL workflow. It does not currently demonstrate an orchestrator, automated deployment, BI dashboard or formal automated test suite.

## Potential next steps

- Replace hard-coded file paths with configurable locations.
- Add row-count, null, duplicate, referential-integrity and reconciliation checks.
- Use `THROW` in error handlers so failures are visible to calling processes.
- Add incremental loading where source requirements justify it.
- Persist surrogate keys if stable dimension keys are required.
- Add automated SQL validation tests and a repeatable deployment workflow.
- Connect a BI tool to the Gold views and document analytical use cases.

## License

Distributed under the MIT License. See [LICENSE](LICENSE).
