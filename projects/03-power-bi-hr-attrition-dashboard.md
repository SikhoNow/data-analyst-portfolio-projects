# Power BI Project: HR Attrition Dashboard (DAX + Dataset)

**Level:** Intermediate | **Tools:** Power BI | **Time:** 10 to 12 hours

Build an HR attrition dashboard in Power BI: data model with a date table, 10 DAX measures with code, a 3-page layout and checks. Free 1,000-row HR dataset.

Attrition dashboards are among the most common Power BI portfolio projects, and most of them are wrong in the same way: they divide “employees who left” by “all employees in the file” and call it the attrition rate. Real HR teams measure attrition for a period, as leavers in that period divided by average headcount in that period. Getting this right needs a date table, two inactive relationships and a handful of careful DAX measures, which is exactly what makes it a good intermediate project.

## Dataset (free, synthetic)
- [`hr-attrition.csv`](https://github.com/SikhoNow/datasets/blob/main/data/hr-attrition.csv): 1,000 employees of a fictional Indian IT-services company: everyone on the payroll at any point from April 2024 to March 2026, with hire and exit dates, pay, ratings and work conditions. (1,000 rows)

## Business questions to answer
1. What was our attrition rate in FY 2024-25 and FY 2025-26, measured properly against average headcount?
2. How did headcount, hires and leavers move month by month?
3. Which departments, levels and locations lose people fastest?
4. Do employees who work overtime leave more often than those who do not, and by how much?
5. How does job satisfaction relate to leaving?
6. What share of leavers quit within their first year?
7. Were leavers paid differently, or given smaller hikes, than people who stayed?
8. What reasons do leavers give, and do they differ by department?

## What you will deliver
- Power BI .pbix with Employees, Date and _Measures tables and two inactive relationships
- Power Query steps for types, age band, tenure and tenure band
- At least 10 DAX measures, formatted and documented
- A scratch check page matching the reference headcount, hires and leavers
- Three report pages: Overview, Drivers, Leavers detail, with drill-through
- PDF export, screenshots and a short recorded walkthrough
- README with the model diagram, key DAX, findings and limitations

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/power-bi-hr-attrition-dashboard](https://sikhonow.in/projects/power-bi-hr-attrition-dashboard)

## Resume bullets (adapt them to what you actually did)
- Built a 3-page Power BI HR attrition dashboard on 1,000 employee records with a star-style model, a custom date table and inactive hire/exit relationships activated via USERELATIONSHIP.
- Wrote 10 DAX measures including point-in-time headcount and period attrition rate (leavers ÷ average headcount); validated outputs against independently computed reference values.
- Identified [driver, e.g. overtime] as the strongest association with leaving ([X]% vs [Y]% leaver share) and recommended [your recommendation] (personal project, synthetic data).
- Designed drill-through from department to leaver detail with exit-reason analysis and early-attrition tracking ([X]% of leavers left within a year).

## Interview questions to prepare
- How did you calculate the attrition rate, and why not just leavers divided by total employees?
- Why are both date relationships inactive?
- What does CALCULATE do?
- When do you use a calculated column versus a measure?
- Your dashboard shows overtime workers leave more. Can you tell the business that overtime causes attrition?

Answers are on the [project page](https://sikhonow.in/projects/power-bi-hr-attrition-dashboard).

[Back to all projects](../README.md)
