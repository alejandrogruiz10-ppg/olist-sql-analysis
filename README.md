# Olist e-commerce: sales and delivery (SQL)

**Business question:** What sells, and how much does late delivery hurt satisfaction?

**Tools:** SQL (SQLite), Python

## Key findings
- Health & beauty, watches & gifts and bed/bath are the top categories (25.8% of revenue).
- 93% of orders arrive on time and average 4.29 stars; more than 7 days late averages 1.70.
- Only 3% of customers bought more than once.

## Recommendation
Prioritise delivery in the states with most delays (MA, CE, BA, RJ) and warn customers early when an order will be late.

## Limitations
Public data from 2017-2018; review scores are associated with delays, which does not prove causation.

## How to run
1. Download the data from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) into `data/`.
2. `pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter`
3. Open `olist_analisis.ipynb` and run all cells.
