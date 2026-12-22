# E-Commerce Revenue Leakage & Funnel Audit

## Business Problem
This marketplace loses **1.24% of its orders** (1,234 of 99,441) to cancellation or
unavailability. Those orders carry **R$269,735.11** Brazilian reais  in recorded payment value (including
shipping). The data does not show whether that money was refunded or never collected,
so this figure is the *value of the orders that did not complete*, not confirmed lost
profit. Separately, **6.77% of delivered orders arrive a full day or more after the
estimated date**, and those orders receive much lower review scores.

## Key Findings

- **Canceled and unavailable orders are 1.24% of orders.** That is 1,234 orders
  (625 canceled, 609 unavailable), worth 269,735.11 in recorded payments.
- **The average lost order is larger than the average order, but the typical one is not.**
  The average canceled/unavailable order is **R$218.59** Brazilian reais , against **R$160.99** Brazilian reais  for all orders
  (36% higher). The medians are almost the same (**R$107.86** vs **R$105.29** in Brazilian reais), so the gap comes
  from a small number of very large orders. Without the 10 largest lost orders, the
  average falls to R$196.28 Brazilian reais  (22% above the overall average).
- **Late delivery goes with much lower review scores.** Orders delivered a full day or
  more after the estimated date average **2.27 stars**, against **4.29 stars** for
  on-time or early orders. This shows an association; it does not prove that lateness
  caused the low scores.
- **Delivery estimates include a large buffer.** On average, orders arrive about
  **11.9 days earlier** than the estimated date (measured in whole days).
- **97% of orders (96,478) are delivered.** The cancellation and lateness problems
  affect a small share of orders.

## Dashboard

![Funnel Audit Dashboard](images/dashboard_screenshot.png)

The dashboard shows four headline figures (order count, lost order rate, total value of
canceled/unavailable orders, late delivery rate), average review score by delivery
status, and order counts by status. The card named "Total Lost Revenue" is the total
payment value of canceled and unavailable orders (269.74K).

## Tools & Methods

| Tool | Purpose |
|---|---|
| **Python (pandas)** | Data cleaning on 3 of the 9 tables (orders, payments, reviews), datetime conversion, delay calculation, table merging |
| **SQL (SQLite)** | Business-question queries across Orders, Payments and Reviews |
| **Power BI (DAX)** | Interactive dashboard with live-recalculating measures |

## Data Cleaning Notes

- Fixed a `UnicodeDecodeError` when reading the Olist CSVs by using
  `encoding='latin1'` (Portuguese-language source data).
- Converted 5 date columns from text to datetime to calculate delivery delay.
- Delivery delay is stored in **whole days** (actual delivery date minus estimated date,
  with the fractional day dropped). "Late" therefore means one full day or more after
  the estimate; orders delivered a few hours late count as on time. Counting any
  lateness at all would give 8.11% (7,827 orders) instead of 6.77% (6,535 orders).
- Multi-installment payments and multi-entry reviews were aggregated (`sum` for
  payments, `mean` for reviews) before merging on `order_id` in Python, to avoid
  duplicate rows. The SQL review comparison (Query 4) joins review rows directly, so it
  counts reviews, not orders; 547 orders have more than one review. Recomputing at
  order level gives the same averages (2.27 and 4.29).
- 8 orders have `order_status = 'delivered'` but no recorded delivery date. This is
  0.008% of delivered orders and was not investigated further.

## Limitations

- Only 3 of the 9 Olist tables are used. Products, sellers, customers, order items and
  geolocation were not analyzed.
- There is no refund or payment-outcome data, so the value of canceled orders is not
  confirmed lost revenue.
- Payment values include shipping.
- The review comparison shows association only. No analysis was done on whether late
  delivery leads to later cancellations.
- Amounts are in the dataset's recorded currency (a Brazilian marketplace, so most
  likely Brazilian reais) and were not converted.

## Project Structure
```
data/           Raw and merged datasets
notebooks/      Python analysis scripts
sql/            SQLite database and finalized queries
Powerbi/        Power BI dashboard file (.pbix)
images/         Dashboard screenshots
```

## Dataset
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
(Kaggle). 99,441 orders placed between September 2016 and October 2018, across 9
relational tables.
