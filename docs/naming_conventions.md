# Data Warehouse Naming Conventions

This document describes the naming rules used for schemas, tables, views, columns and stored procedures in this project.

## General principles

- Use `snake_case`: lowercase words separated by underscores.
- Use English names.
- Avoid SQL reserved words as object names.
- Prefer names that communicate the source system or business purpose.

## Table and view naming

### Bronze layer

Use the source system name followed by the original source entity:

```text
<sourcesystem>_<entity>
```

Examples: `crm_cust_info`, `crm_prd_info`, `crm_sales_details`, `erp_cust_az12`.

Bronze objects retain source-oriented names to support traceability.

### Silver layer

Keep the source-system prefix and source entity naming pattern:

```text
<sourcesystem>_<entity>
```

Examples: `crm_cust_info`, `crm_prd_info`, `erp_loc_a101`.

Silver objects preserve source lineage while containing cleaned and standardized data.

### Gold layer

Use a business-oriented category prefix:

```text
<category>_<entity>
```

| Prefix | Meaning | Examples |
|---|---|---|
| `dim_` | Dimension view | `dim_customers`, `dim_products` |
| `fact_` | Fact view | `fact_sales` |
| `report_` | Reporting object pattern | `report_customers`, `report_sales_monthly` |

## Column naming

### Surrogate keys

Use the suffix `_key` for dimension surrogate keys.

Examples: `customer_key`, `product_key`.

### Technical columns

Use the `dwh_` prefix for warehouse-generated metadata columns.

Pattern:

```text
dwh_<column_name>
```

Example: `dwh_create_date` — timestamp indicating when the record was loaded into the warehouse.

## Stored procedure naming

Use the pattern:

```text
load_<layer>
```

Examples: `load_bronze` and `load_silver`.
