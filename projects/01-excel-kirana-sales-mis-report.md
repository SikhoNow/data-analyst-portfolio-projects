# Excel Project for Data Analysts: Kirana Sales MIS Report

**Level:** Beginner | **Tools:** Excel | **Time:** 8 to 10 hours

Clean a messy 2,540-row kirana sales export in Excel, then build a monthly MIS report with SUMIFS, pivot tables and a one-page dashboard. Free dataset.

Most analyst jobs in India still start in Excel. Before anyone trusts you with a database, they will hand you an export from a billing system and ask for “the monthly MIS”: a report that shows sales by store and month, what changed, and why. This project recreates that first assignment end to end, using a deliberately messy sales file from six fictional kirana stores across Pune, Nagpur, Indore, Lucknow and Jaipur.

## Dataset (free, synthetic)
- [`kirana-store-sales-raw.csv`](https://github.com/SikhoNow/datasets/blob/main/data/kirana-store-sales-raw.csv): The same 2,500 bill lines as an untidy export: 40 exact duplicate rows, three date formats in one column, inconsistent city casing and spaces, blank discounts and payment modes. (2,540 rows)
- [`kirana-store-sales.csv`](https://github.com/SikhoNow/datasets/blob/main/data/kirana-store-sales.csv): 2,500 bill lines from six fictional kirana stores in five Indian cities across FY 2025-26 (April to March). Already cleaned: ISO dates, consistent text, no duplicates. (2,500 rows)

## Business questions to answer
1. What were total net sales for FY 2025-26, and how did they move month by month?
2. Which store sells the most, and which store is falling behind the others?
3. Which categories drive revenue, and does the mix differ by city?
4. How much did discounts cost in rupees and as a share of gross sales, and were they concentrated in festive months?
5. How is the payment mix (UPI, cash, card) changing through the year?
6. Which ten products bring in the most net sales?
7. Are weekends meaningfully busier than weekdays, or is the difference small?
8. What is the average bill value per store, and does it explain the store ranking?

## What you will deliver
- Excel workbook with Raw, Cleaning Log, Sales (clean table), MIS, Findings and Dashboard sheets
- Cleaning log listing every issue found, how it was fixed, and row counts before and after
- Reconciliation: net, gross, discount and unit totals matching the clean reference file
- SUMIFS-based store × month MIS with totals, shares and month-on-month growth
- At least three pivot tables with connected slicers for city and category
- One-page dashboard with KPI cards, trend, store ranking, payment mix and top products
- Three to five written findings, each with a number and a recommendation
- README and a dashboard screenshot in a public folder or GitHub repository

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/excel-kirana-sales-mis-report](https://sikhonow.in/projects/excel-kirana-sales-mis-report)

## Resume bullets (adapt them to what you actually did)
- Cleaned a 2,540-row raw retail sales export in Excel: removed [40] duplicate rows, unified 3 date formats with DATE/MID logic, standardised city and payment fields; documented every fix in a cleaning log and reconciled totals to ₹[X].
- Built a monthly MIS report for 6 stores using structured tables and SUMIFS, cross-validated against pivot tables, covering sales, discount %, payment mix and month-on-month growth.
- Designed a one-page Excel dashboard with slicers; found that [your finding, e.g. festive months were X% above the monthly average] and recommended [your recommendation].
- Quantified discount spend of ₹[X] ([Y]% of gross sales) by store and month to support a pricing review (personal project, synthetic data).

## Interview questions to prepare
- Why did you build the report with SUMIFS when a pivot table gives the same numbers?
- How did you handle the dates in three different formats?
- How do you know your cleaning did not lose or double-count data?
- What is the difference between VLOOKUP, INDEX-MATCH and XLOOKUP?
- If the store owner wants this report every month, how would you automate it?

Answers are on the [project page](https://sikhonow.in/projects/excel-kirana-sales-mis-report).

[Back to all projects](../README.md)
