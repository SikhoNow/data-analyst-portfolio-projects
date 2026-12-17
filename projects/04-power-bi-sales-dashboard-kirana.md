# Power BI Project for Beginners: Sales Dashboard with Dataset

**Level:** Beginner | **Tools:** Power BI | **Time:** 6 to 8 hours

A beginner Power BI project: model a year of kirana store sales, write 12 DAX measures (with code), and design a one-page sales dashboard. Free CSV dataset.

This is the Power BI project to do first. It uses one clean table, 2,500 bill lines from six fictional kirana stores across a full financial year, so you can concentrate on the three things every Power BI job uses daily: a date table, a small set of well-named DAX measures, and a report page that answers questions instead of decorating them.

## Dataset (free, synthetic)
- [`kirana-store-sales.csv`](https://github.com/SikhoNow/datasets/blob/main/data/kirana-store-sales.csv): 2,500 bill lines from six fictional kirana stores in five Indian cities across FY 2025-26 (April to March). Already cleaned: ISO dates, consistent text, no duplicates. (2,500 rows)

## Business questions to answer
1. What were net sales, discounts and units for FY 2025-26?
2. How did net sales move month by month, and what was the month-on-month change?
3. How are we tracking financial-year-to-date at any point in the year?
4. Which store ranks first and last, and how big is the gap?
5. Which categories and products contribute most in each city?
6. What share of sales is paid by UPI, and is it rising?
7. What is the average bill value by store and by day of week?

## What you will deliver
- Power BI .pbix with Sales, a marked Date table and a _Measures table
- 12 DAX measures, including SUMX-based net sales, MoM growth and FYTD
- A one-page sales dashboard plus a product and weekday detail page
- Cards matching the reference totals (₹5,28,951 net sales, 2,500 bills)
- PDF export, screenshots and a short walkthrough recording
- README with model screenshot, key DAX, findings and limitations

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/power-bi-sales-dashboard-kirana](https://sikhonow.in/projects/power-bi-sales-dashboard-kirana)

## Resume bullets (adapt them to what you actually did)
- Built a Power BI sales dashboard for 6 stores (2,500 transactions, FY 2025-26) with a marked date table and 12 DAX measures including SUMX revenue, month-on-month growth and FYTD.
- Reconciled dashboard totals to source data (₹[X] net sales) and documented measure definitions for non-technical users.
- Surfaced [finding, e.g. festive months contributing X% of annual sales] and [second finding] to support [stocking / staffing] decisions (personal project, synthetic data).
- Designed cross-filtering, tooltips and a Top-N product view so store owners can answer their own follow-up questions.

## Interview questions to prepare
- Why use SUMX for Net Sales instead of SUM?
- Why do you need a separate date table?
- What is the difference between filter context and row context?
- How does your FYTD measure handle the Indian financial year?
- A stakeholder says your total does not match their Excel. What do you do?

Answers are on the [project page](https://sikhonow.in/projects/power-bi-sales-dashboard-kirana).

[Back to all projects](../README.md)
