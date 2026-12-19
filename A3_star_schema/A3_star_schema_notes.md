# A3 Star Schema: working notes (SegarMart)

Draft answers for A3 items 8–13. Rewrite in your own words before using them in the report.

## 8. Grain

One row per product per POS receipt line (one product, bought by one customer, at one outlet, on one day).

## 9. Fact table: `fact_sales`

| Measure | Type | Reason |
|---|---|---|
| `quantity_sold` | Additive | Units can be summed across date, product, customer and store. |
| `sales_amount` | Additive | Revenue (RM) can be summed across every dimension. |
| `cogs_amount` | Additive | Cost (RM) can be summed across every dimension. |
| `unit_price` | Non-additive | A price per unit; adding prices is meaningless. Use a weighted average (`sales_amount ÷ quantity_sold`). |
| `discount_amount` | Additive | Discount given (RM) can be summed across every dimension. |
| `stock_on_hand_qty` | Semi-additive | A stock level: it can be summed across products and stores, but not across time. Use average or latest value over time. |

`transaction_id` is a degenerate dimension (the receipt number). It has no dimension table.
`unit_price` is the regular selling price at the time of sale, and `sales_amount = quantity_sold × unit_price − discount_amount`.

## 10. Dimensions (all use surrogate PKs)

| Table | Surrogate PK | Attributes |
|---|---|---|
| `dim_date` | `date_key` | year → quarter → month (`month_number`, `month_name`) → day (`day_number`, `day_name`) |
| `dim_product` | `product_key` | `product_id`, `product_name`, `category`, `brand` |
| `dim_promotion` | `promotion_key` | `promotion_id`, `promotion_name`, `promotion_type` |
| `dim_customer` | `customer_key` | `customer_id`, `gender`, `age`, `membership_type`, `customer_district`, `effective_date`, `end_date`, `is_current`, `churn_flag` |
| `dim_store` | `store_key` | `store_id`, `store_name`, `store_district`, `state` |

`*_id` columns are the natural keys from the source systems (POS, CRM). The ETL looks them up to assign the surrogate keys.
`churn_flag` (Yes/No) is the Part C5 target. Storing it on the customer means the flat dataset for Part B is just `fact_sales` joined to the five dimensions.
Sales with no promotion point to a 'No Promotion' row in `dim_promotion`, so `promotion_key` is never NULL. This is what lets you compare campaign periods with normal periods (BG1).
Customer name and street address are left out on purpose (data minimisation under PDPA). Only district is kept.

## 12. Slowly changing dimension

**Attribute:** customer address, held at district level (`customer_district`).
**Choice:** SCD Type 2.
When a customer moves, the ETL sets `end_date` and `is_current = FALSE` on the old row. It then inserts a new row with a new `customer_key`, a new `effective_date` and `is_current = TRUE`.

**Why:**
- Old sales rows keep pointing at the old customer row, so purchases stay linked to where the customer lived at the time. That keeps Marketing's behaviour analysis and the churn model historically correct.
- Type 1 would overwrite history, and Type 3 keeps only one previous value.
- The cost is small: the customer dimension only holds thousands of rows.

`churn_flag` is a label refreshed by the ETL (Type 1 overwrite). It is not tracked historically.

## How it ties to your Part A1 answers

| KPI (A1) | Computed from |
|---|---|
| Gross Profit Margin | `(SUM(sales_amount) − SUM(cogs_amount)) ÷ SUM(sales_amount) × 100` |
| Inventory Turnover | `SUM(quantity_sold) ÷ AVG(stock_on_hand_qty)`. This is the unit-based version of COGS ÷ Average Inventory. |
| Stock Availability Rate | Proxy only: share of sale lines with `stock_on_hand_qty > 0`. A POS records sales, not unmet demand. |

## Flat dataset for Part B (≥ 8 attributes)

Numeric: `quantity_sold`, `unit_price`, `discount_amount`, `sales_amount`, `stock_on_hand_qty`, `age`.
Categorical: `category`, `brand`, `promotion_type`, `gender`, `membership_type`, `customer_district`, `store_district`, `state`, `month_name`, `day_name`.
Target: `churn_flag`.
