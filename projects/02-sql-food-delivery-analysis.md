# SQL Project for Resume: Food Delivery Analysis (8 Questions)

**Level:** Beginner | **Tools:** SQL | **Time:** 6 to 8 hours

Answer 8 business questions on 3,000 food delivery orders with SQL joins, CASE, CTEs and window functions. Free two-table dataset and tested solution queries.

A SQL project on your resume is only convincing if it looks like real work: more than one table, a question someone in a business would actually ask, and a query whose result you can explain. This project gives you exactly that. You get two related tables from a fictional food delivery app, 60 restaurants across Bengaluru, Hyderabad, Pune and Delhi and 3,000 orders from January to June 2026, and eight questions an operations or growth team would ask.

## Dataset (free, synthetic)
- [`food-delivery-orders.csv`](https://github.com/SikhoNow/datasets/blob/main/data/food-delivery-orders.csv): 3,000 orders from 836 customers between January and June 2026, with order value, coupon discount, delivery fee, status, delivery time and rating. (3,000 rows)
- [`food-delivery-restaurants.csv`](https://github.com/SikhoNow/datasets/blob/main/data/food-delivery-restaurants.csv): 60 fictional restaurants on a food delivery app, 15 in each of Bengaluru, Hyderabad, Pune and Delhi, with cuisine, price band and average preparation time. (60 rows)

## Business questions to answer
1. How many orders and how much net food value did we do each month, and what was the month-on-month growth?
2. Who are the top three restaurants by delivered net food value in each city?
3. Which city and price band combinations have the highest cancellation rates?
4. What are the peak ordering hours, and what share of orders do they carry?
5. What share of customers ordered more than once, and how much of our volume do they bring?
6. How does delivery time relate to the rating customers give?
7. What share of each city’s revenue comes from each cuisine?
8. Of the customers who first ordered in a given month, how many came back in a later month?

## What you will deliver
- schema.sql with typed CREATE TABLE statements, import steps and NULL fixes
- Data-check queries with expected results noted in comments
- analysis.sql with eight commented queries using joins, CASE, CTEs and window functions
- README with each business question, a result table and a one-line insight
- Three recommendations and a limitations section
- Optional: one chart per key finding (delivery time vs rating, peak hours)

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/sql-food-delivery-analysis](https://sikhonow.in/projects/sql-food-delivery-analysis)

## Resume bullets (adapt them to what you actually did)
- Analysed 3,000 food delivery orders across 2 related tables in SQL (joins, CTEs, CASE, LAG, DENSE_RANK, windowed shares) to answer 8 operations and growth questions.
- Found that orders delivered in over [50] minutes averaged [X] stars versus [Y] for orders under 30 minutes, and recommended [your recommendation].
- Built a monthly cohort query showing [X]% of [month] first-time customers ordered again, and documented the data-window bias in later cohorts.
- Wrote data-quality checks (orphan keys, NULL handling, row counts) before analysis; published queries and results in a GitHub README (personal project, synthetic data).

## Interview questions to prepare
- What is the difference between WHERE and HAVING?
- Why did you use a CTE for the top-three-per-city query instead of filtering on DENSE_RANK directly?
- Explain RANK, DENSE_RANK and ROW_NUMBER.
- Your average rating could be wrong in SQLite. Why, and how did you fix it?
- The June cohort shows 0% returning customers. Is retention collapsing?

Answers are on the [project page](https://sikhonow.in/projects/sql-food-delivery-analysis).

[Back to all projects](../README.md)
