# Python EDA Project: UPI Transactions Analysis with Pandas

**Level:** Beginner | **Tools:** Python | **Time:** 6 to 8 hours

Clean and explore 3,000 UPI transactions in pandas: duplicates, blanks, groupby, ticket sizes, time patterns, failure rates and charts. Free dataset and code.

Exploratory data analysis (EDA) is the first thing you will do with any new dataset in a Python analyst role: understand its shape, fix what is broken, and find the handful of patterns worth a deeper look. UPI data is a great subject for it because everyone in India understands what the rows mean, and the questions (when do people pay, for what, how often does it fail) are genuinely interesting.

## Dataset (free, synthetic)
- [`upi-transactions.csv`](https://github.com/SikhoNow/datasets/blob/main/data/upi-transactions.csv): 3,000 UPI payments by 650 anonymous users across ten states, plus 24 duplicate rows to find. Fictional apps (App A to D) and banks (Bank A to F); amounts, categories, status and failure reasons. (3,024 rows)

## Business questions to answer
1. How are transaction amounts distributed? What share of transactions and of value is small-ticket?
2. How did volume, value and active users change month to month?
3. Are the first five days of the month (salary days) busier than the rest?
4. At what hours do people pay most?
5. Which merchant categories carry the most value, and do weekends change the mix?
6. What is the failure rate, and does it differ by bank, app, age group or amount?
7. What are the most common failure reasons, and do they point to the user or the system?
8. How concentrated is spending: what share of value comes from the top 10% of users?

## What you will deliver
- Jupyter notebook that runs top to bottom after a kernel restart
- Documented cleaning: duplicates removed (with count), types fixed, blanks handled and explained
- At least eight groupby or pivot analyses answering the business questions
- Three or more saved charts with clear titles and labelled axes
- Findings and limitations in markdown at the end of the notebook
- Cleaned CSV and a README in a GitHub repository

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/python-upi-transactions-eda](https://sikhonow.in/projects/python-upi-transactions-eda)

## Resume bullets (adapt them to what you actually did)
- Performed exploratory analysis of 3,000 UPI transactions in Python (pandas, matplotlib): removed [24] duplicate records, handled structural vs erroneous missing values, and engineered time-based features.
- Showed that payments of ₹500 or less were [X]% of transactions but only [Y]% of value, and that the top 10% of users drove [Z]% of value.
- Analysed failure rates by bank, app, age group and amount with sample-size caveats; flagged [segment] at [X]% vs [Y]% overall for follow-up (personal project, synthetic data).
- Published a reproducible notebook with findings, limitations and charts on GitHub.

## Interview questions to prepare
- How did you decide how to handle the missing merchant categories?
- Why did you report the median transaction amount instead of the mean?
- What is the difference between groupby().agg() and pivot_table()?
- One bank’s failure rate is twice the others. Is that bank unreliable?
- How do you make sure your notebook is reproducible?

Answers are on the [project page](https://sikhonow.in/projects/python-upi-transactions-eda).

[Back to all projects](../README.md)
