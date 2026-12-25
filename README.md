# Olist: sales and late deliveries, in SQL

Joins, CTEs and window functions on the Brazilian marketplace data from 2017-2018.

What came out of it:

- Health & beauty, watches & gifts and bed/bath bring 25.8% of revenue.
- 93% of orders arrive on time and average 4.29 stars. More than 7 days late, the average is 1.70.
- MA, CE, BA and RJ have the highest share of late orders.
- Only 3% of customers bought more than once.

Download the CSV files from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) into `data/` and run `olist_analisis.ipynb`. It builds a local SQLite database the first time (pandas, matplotlib, seaborn).
