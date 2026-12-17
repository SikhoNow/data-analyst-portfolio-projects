# Python + AI Project: Automated Weekly Report with an LLM

**Level:** Intermediate | **Tools:** Python, AI | **Time:** 8 to 10 hours

Automate a weekly report: pandas computes every number, an LLM drafts the summary, and a check blocks invented figures. Provider-agnostic Python code.

Many analysts spend Monday mornings building the same weekly report: pull the data, calculate the KPIs, paste them into a template, and write a paragraph explaining what changed. This project automates that, and it does it the responsible way. Python and pandas compute every number. A large language model (LLM) only writes the words around them. Then your code checks that every number in the AI’s text actually appears in the data you gave it, and flags the report if it does not.

## Dataset (free, synthetic)
- [`food-delivery-orders.csv`](https://github.com/SikhoNow/datasets/blob/main/data/food-delivery-orders.csv): 3,000 orders from 836 customers between January and June 2026, with order value, coupon discount, delivery fee, status, delivery time and rating. (3,000 rows)
- [`food-delivery-restaurants.csv`](https://github.com/SikhoNow/datasets/blob/main/data/food-delivery-restaurants.csv): 60 fictional restaurants on a food delivery app, 15 in each of Bengaluru, Hyderabad, Pune and Delhi, with cuisine, price band and average preparation time. (60 rows)

## Business questions to answer
1. How many orders and how much net food value did we do last week, and how does that compare with the week before?
2. Did average order value, cancellation rate, delivery time or rating move meaningfully?
3. How many customers were active, and is that rising?
4. Which city drove the change, and which city is slowest to deliver?
5. Which three restaurants contributed most last week?
6. Can we produce this report automatically each Monday with a short, accurate summary a manager can read in one minute?

## What you will deliver
- weekly_report.py that runs end to end with environment-variable configuration
- Facts JSON and a generated Markdown report for at least three different weeks
- Number-verification function with a test showing it catches an invented figure
- Evaluation log of prompt iterations and issues found
- Fallback behaviour for API errors and empty weeks
- README with architecture, prompt, example output, limitations and scheduling instructions

## Step-by-step guide

The full guide, with every step, formulas and code, is here: [sikhonow.in/projects/python-ai-automated-weekly-report](https://sikhonow.in/projects/python-ai-automated-weekly-report)

## Resume bullets (adapt them to what you actually did)
- Automated a weekly operations report in Python: pandas computes all KPIs (orders, net value, AOV, cancellations, delivery time) and an LLM drafts a short summary from aggregated facts only.
- Built a verification step that extracts every number from AI-generated text and checks it against source facts, with retry and a human-review fallback; caught [N] unverified figures across [M] test runs.
- Kept the pipeline provider-agnostic (any OpenAI-compatible endpoint, including local models) with keys in environment variables and no row-level data sent to the model.
- Cut report preparation from [X] minutes to [Y] minutes in testing on a synthetic dataset (personal project).

## Interview questions to prepare
- Why not just upload the CSV to an AI tool and ask it for a weekly report?
- What does your verification step catch, and what does it miss?
- How would you handle the API being down on Monday morning?
- How do you stop the model from inventing causes, like “orders rose because of a festival”?
- Why did you report on the last complete week instead of the most recent seven days?

Answers are on the [project page](https://sikhonow.in/projects/python-ai-automated-weekly-report).

[Back to all projects](../README.md)
