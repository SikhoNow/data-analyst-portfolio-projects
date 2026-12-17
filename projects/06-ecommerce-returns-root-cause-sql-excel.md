# SQL + Excel Project: E-commerce Returns Root-Cause Analysis

**Level:** Intermediate | **Tools:** SQL, Excel | **Time:** 8 to 10 hours

Find why an online store's returns are high: SQL joins and window functions on orders and returns, then an Excel Pareto and root-cause memo. Free datasets.

Returns are one of the most expensive problems in Indian e-commerce: the store pays for shipping twice, refunds the customer, and often cannot resell the item at full price. A common analyst task is the “why are returns so high?” investigation, which is a perfect portfolio project because it has a clear question, a measurable answer, and a recommendation at the end.

## Dataset (free, synthetic)
- [`ecommerce-orders.csv`](https://github.com/SikhoNow/datasets/blob/main/data/ecommerce-orders.csv): 3,000 single-item orders from a fictional Indian online store across 16 cities (Tier 1 to 3), with category, seller, size, price, payment mode, courier and delivery days. (3,000 rows)
- [`ecommerce-returns.csv`](https://github.com/SikhoNow/datasets/blob/main/data/ecommerce-returns.csv): 396 return requests raised against the e-commerce orders file, with the customer’s stated reason, refund amount and status. At most one return per order. (396 rows)

## Business questions to answer
1. What is the overall return rate and how much was refunded?
2. Which categories have the highest return rates?
3. What reasons drive returns in each category?
4. Are any sellers returned far more often than others, and why?
5. Which individual products have unusually high return rates, and what is their main reason?
6. Does one courier cause more “damaged in transit” returns on fragile categories?
7. Do cash-on-delivery orders get returned more, especially for “changed mind”?
8. How do slow deliveries and city tier relate to returns?
9. If we fixed the top two or three causes, roughly how much refund value would we save?

## What you will deliver
- SQL file with table setup, join validation and at least eight analysis queries
- Flat analysis CSV exported from SQL
- Excel workbook with a cause column, Pareto chart and root-cause table
- What-if savings sheet with adjustable assumptions
- One-page memo with top causes, owners, actions and limitations
- README linking the SQL, workbook and memo

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/ecommerce-returns-root-cause-sql-excel](https://sikhonow.in/projects/ecommerce-returns-root-cause-sql-excel)

## Resume bullets (adapt them to what you actually did)
- Investigated a [13]% e-commerce return rate across 3,000 orders using SQL (LEFT JOINs, conditional aggregation, HAVING, ROW_NUMBER) and Excel Pareto analysis.
- Isolated [N] root causes including a product with a [X]% return rate from sizing and a courier with [Y]× the damage rate of peers; assigned each to an owning team with a proposed fix.
- Built a what-if model estimating ₹[X] to ₹[Y] in refund savings under stated assumptions, and wrote a one-page decision memo (personal project, synthetic data).
- Validated join integrity (no orphan or duplicate returns) before analysis to keep rates accurate.

## Interview questions to prepare
- Why LEFT JOIN orders to returns rather than an INNER JOIN?
- How did you make sure the join did not double-count?
- Why did you use HAVING COUNT(*) >= 50 for sellers?
- What is a Pareto analysis and why did you use it?
- COD orders have more “changed mind” returns. Should the store stop offering COD?

Answers are on the [project page](https://sikhonow.in/projects/ecommerce-returns-root-cause-sql-excel).

[Back to all projects](../README.md)
