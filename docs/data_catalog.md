# Gold Layer Data Catalog

## Overview

The Gold layer is the business-facing representation of the warehouse. It exposes dimension and fact views for analytical and reporting use cases.

## `gold.dim_customers`

**Purpose:** Customer details enriched with demographic and geographic attributes from CRM and ERP sources.

| Column | Data type | Description |
|---|---|---|
| `customer_key` | INT | Query-generated surrogate key for the customer dimension view. |
| `customer_id` | INT | Customer identifier from CRM. |
| `customer_number` | NVARCHAR(50) | Customer business key from CRM. |
| `first_name` | NVARCHAR(50) | Customer first name. |
| `last_name` | NVARCHAR(50) | Customer last name. |
| `country` | NVARCHAR(50) | Customer country from ERP location data. |
| `marital_status` | NVARCHAR(50) | Standardized marital status from CRM. |
| `gender` | NVARCHAR(50) | CRM gender, falling back to ERP gender when CRM is unavailable. |
| `birthdate` | DATE | Customer birthdate from ERP. |
| `create_date` | DATE | CRM customer record creation date. |

## `gold.dim_products`

**Purpose:** Product details enriched with ERP product category information. The view filters to current product records where the Silver end date is NULL.

| Column | Data type | Description |
|---|---|---|
| `product_key` | INT | Query-generated surrogate key for the product dimension view. |
| `product_id` | INT | Product identifier from CRM. |
| `product_number` | NVARCHAR(50) | Product business key from CRM. |
| `product_name` | NVARCHAR(50) | Product name. |
| `category_id` | NVARCHAR(50) | Product category identifier derived in Silver. |
| `category` | NVARCHAR(50) | Product category from ERP. |
| `subcategory` | NVARCHAR(50) | Product subcategory from ERP. |
| `maintenance` | NVARCHAR(50) | Product maintenance indicator from ERP. |
| `cost` | INT | Product cost from CRM. |
| `product_line` | NVARCHAR(50) | Standardized product line from CRM. |
| `start_date` | DATE | Product start date from CRM. |

## `gold.fact_sales`

**Purpose:** Sales transactions with references to the customer and product dimension views.

| Column | Data type | Description |
|---|---|---|
| `order_number` | NVARCHAR(50) | Sales order identifier. |
| `product_key` | INT | Product dimension surrogate key. |
| `customer_key` | INT | Customer dimension surrogate key. |
| `order_date` | DATE | Date the order was placed. |
| `shipping_date` | DATE | Date the order was shipped. |
| `due_date` | DATE | Order payment due date. |
| `sales_amount` | INT | Sales amount for the line item. |
| `quantity` | INT | Number of units in the line item. |
| `price` | INT | Unit price for the line item. |

## Relationships

- `fact_sales.product_key` joins to `dim_products.product_key`.
- `fact_sales.customer_key` joins to `dim_customers.customer_key`.
- The sales view starts from Silver CRM sales details and left joins to both Gold dimensions.

## Implementation detail

The Gold objects are SQL views. Dimension keys are generated with `ROW_NUMBER()` at query time; they are not persisted surrogate keys. Treat them as view-level identifiers rather than durable keys across changes to the underlying data.
