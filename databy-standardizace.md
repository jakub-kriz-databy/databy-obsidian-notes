# Naming conventions

## Notes

- nazvy vrstev dwh, stg, int, mart

- git monorepo vs separation

- git conventional commits

- SQL Brooklyn



## DWH layers

### **Raw Layer (Bronze)**

- **Purpose:** The landing zone for "as-is" data from source systems.

- **Format:** Tables should be partitioned by ingestion time. No transformations allowed.

- **Naming:** `src_[source_name]_[entity]` (e.g., `src_salesforce_opportunities`).

### **Staging Layer (Silver - Part A)**

- **Purpose:** Initial cleanup. This is where you cast data types, rename columns to a standard format, and handle deduplication.

- **Naming:** `stg_[source_name]_[entity]` (e.g., `stg_sf_accounts`).

### **Integration Layer (Silver - Part B)**

- **Purpose:** The "Single Source of Truth." This layer joins disparate sources into unified entities (e.g., combining Shopify and POS data into one `dim_customers` table). Usually follows Third Normal Form (3NF) or Data Vault.

- **Naming:** `int_[domain]_[entity]` (e.g., `int_crm_customer_unified`).

### **Reporting Layer (Gold)**

- **Purpose:** Business-ready data optimized for BI tools (Looker, Tableau). Use a Star Schema (Dimensions and Facts).

- **Naming:** `fct_[entity]` (Facts) or `dim_[entity]` (Dimensions).

## Naming Conventions

Consistency is the enemy of technical debt. Use **snake_case** for everything.

| **Object Type**  | **Convention**            | **Example**                     |
| ---------------- | ------------------------- | ------------------------------- |
| **Project**      | `[org]-[environment]`     | `acme-prod`, `acme-dev`         |
| **Dataset**      | `[layer]_[business_unit]` | `gold_marketing`, `stg_erp`     |
| **Table (Fact)** | `fct_[process]`           | `fct_orders`, `fct_web_traffic` |
| **Table (Dim)**  | `dim_[noun]`              | `dim_products`, `dim_users`     |
| **View**         | `vw_[description]`        | `vw_monthly_active_users`       |
| **Temp Table**   | `tmp_[description]`       | `tmp_recalculation_01`          |







SQL Brooklyn
