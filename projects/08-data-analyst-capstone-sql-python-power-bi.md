# Data Analyst Capstone: SQL, Python and Power BI End to End

**Level:** Intermediate | **Tools:** SQL, Python, Power BI | **Time:** 15 to 20 hours

An end-to-end data analyst capstone on campus placement data: model and query in SQL, analyse in pandas, present in Power BI. Free two-table dataset.

A capstone shows that you can carry one question through the whole analyst workflow: store and shape the data in SQL, analyse it properly in Python, and present it to decision-makers in a BI tool. Using one dataset across all three tools is the point; it mirrors real work, where the output of one step is the input to the next, and mistakes early on show up later.

## Dataset (free, synthetic)
- [`placement-students.csv`](https://github.com/SikhoNow/datasets/blob/main/data/placement-students.csv): 1,200 final-year engineering students across the 2024, 2025 and 2026 batches of a fictional college, with academics, skills scores and placement registration. Not real outcome data. (1,200 rows)
- [`placement-offers.csv`](https://github.com/SikhoNow/datasets/blob/main/data/placement-offers.csv): 604 job offers made to students of the same fictional college by 70 anonymous companies (CMP001 to CMP070) across seven sectors, with role, CTC and offer status. (604 rows)

## Business questions to answer
1. What share of registered students received at least one offer, by batch year?
2. How do offer rates differ by branch?
3. How do CGPA and internships together relate to getting an offer?
4. Which pre-placement scores (aptitude, communication, coding) are most associated with offers?
5. How do backlogs affect eligibility and outcomes?
6. Which sectors hire the most, and how do CTCs compare across sectors?
7. How many students get multiple offers, and how many offers are declined?
8. What should the placement cell focus on for the next batch?

## What you will deliver
- SQL scripts: schema, integrity checks, the double-count example and fix, the student_outcomes view
- Exported analysis table (1,082 rows, one per registered student)
- Jupyter notebook with grain assertion, rate tables, controlled comparison and correlation, with caveats
- Power BI report (two pages) with eight measures and matching check values
- One-page executive summary with findings, recommendations and limitations
- README with a workflow diagram, screenshots and reproduction steps

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/data-analyst-capstone-sql-python-power-bi](https://sikhonow.in/projects/data-analyst-capstone-sql-python-power-bi)

## Resume bullets (adapt them to what you actually did)
- Delivered an end-to-end placement analytics capstone on 1,200 students and 604 offers: SQL data model and analysis view, pandas analysis, and a 2-page Power BI report.
- Caught and fixed a join fan-out that overstated registered students by [X]% by aggregating offers to student grain before joining; added grain assertions in Python.
- Showed that within each CGPA band, students with [2+] internships had [X]–[Y] point higher offer rates, and recommended [your recommendation] (fictional college, synthetic data).
- Wrote 8 DAX measures (offer, acceptance and decline rates, median CTC) validated against pandas outputs.

## Interview questions to prepare
- Walk me through your capstone in two minutes.
- What is a join fan-out and how do you prevent it?
- Your data shows internships are associated with offers. Can the college say internships cause placements?
- Why did you use the median for CTC?
- Why do SQL, Python and Power BI all in one project instead of one tool?

Answers are on the [project page](https://sikhonow.in/projects/data-analyst-capstone-sql-python-power-bi).

[Back to all projects](../README.md)
