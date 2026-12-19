# A4 ETL/ELT pipeline and architecture: working notes (SegarMart)

Draft answers for A4 items 14–17. Rewrite in your own words before using them in the report.
Check the PDPA wording against your lecture slides and the Act itself. I name the principles but cite no section numbers.

## 14. Data flow

Diagram: `pipeline.drawio` (export the PNG from draw.io).

| Layer | What it holds | Tables |
|---|---|---|
| **Source** | Outlet spreadsheets (weekly / monthly), POS (real-time), CRM (daily). These are the three sources from your A2 table. | n/a |
| **Staging** | Raw copies of each source, loaded as-is and not yet cleaned. | `stg_outlet_sheets`, `stg_pos_sales`, `stg_crm_customers` |
| **Warehouse (storage)** | The star schema from A3. | `fact_sales` and 5 dimensions |
| **Presentation / access** | Where users read the data. | Dashboards and KPI reports (Marketing, CFO, CTO), ad-hoc SQL, Python notebooks |

The three steps between layers:
1. **Extract + Load:** copy the raw data into staging. POS and CRM load as a nightly batch, and spreadsheets load weekly or monthly.
2. **Transform:** SQL inside the warehouse cleans, de-duplicates and standardises the data. It also merges repeat product lines on a receipt (the A3 grain), assigns surrogate keys and applies SCD Type 2 to the customer dimension.
3. **Serve:** BI tools and queries read the star schema.

## 15. ETL or ELT: ELT

| Factor | Reasoning |
|---|---|
| **Volume** | The volume is modest: thousands of sales a day across 40 outlets, which is roughly a few million fact rows a year. A cloud warehouse handles this easily, so a separate ETL server just to transform the data isn't needed. |
| **Latency** | Management reports (margin, stock cover, churn) are daily or weekly. A nightly batch is enough, and nothing in A1 asks for real-time data. For a big promotion you could move to hourly loads without changing the design. |
| **Cost** | There's no transformation server to buy or run. Raw data is cheap to keep in staging, so when a cleaning rule changes, for example for the messy spreadsheets, you re-run the SQL and don't need to re-extract from 40 outlets. |

Two more reasons:
- The spreadsheets have inconsistent columns and formats. Keeping the raw copy makes the cleaning auditable and repeatable.
- The transformations (surrogate keys, SCD Type 2, merging repeat lines) are plain SQL, which is easy for a small team to maintain.

**Trade-off to mention:** with ELT, raw CRM data (including personal data) lands in staging before it is masked.
- Mitigation: staging is accessible only to the ETL service account, and PII columns such as name and address are not copied into the warehouse.
- Mitigation: staging is purged after a set period (see measure 2 below).

## 16. Platform: Google BigQuery

1. **Serverless and pay-per-use.** There are no clusters to size or manage, and you pay for storage and queries actually used. That suits SegarMart's modest data volume and a small team, and it scales if the chain grows past 40 outlets. It also fits BG2 (modernise legacy systems with less manual effort).
2. **Built-in security and BI integration.** Data is encrypted at rest and in transit by default, and access can be controlled by role and by column. It connects directly to dashboard tools such as Looker Studio, which covers the presentation layer. Both support the PDPA measures below.

Snowflake or Redshift would also work. If you want a different pick, only the reasons change.

## 17. Security and compliance measures (PDPA 2010)

1. **Role-based access control plus masking of personal data.**
   - Least privilege: Marketing sees customer-level data with a pseudonymised `customer_id` and no name or address, and the CFO sees aggregated figures.
   - Raw staging data is limited to the ETL service account.
   - Links to the PDPA Security Principle: take practical steps to protect personal data from unauthorised access, misuse or loss.
2. **Encryption plus a retention policy.**
   - Data is encrypted in transit and at rest.
   - Raw staging data containing personal data is purged after a fixed period (for example 30 days) once it has been transformed. Customer records are archived or anonymised when no longer needed.
   - Links to the PDPA Security Principle (encryption) and the Retention Principle (do not keep personal data longer than necessary).
   - Choose the data region deliberately. If it is outside Malaysia, check the PDPA rules on transferring personal data abroad.
