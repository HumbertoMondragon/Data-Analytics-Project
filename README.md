# Olist E-Commerce: Prioritizing Orders at Risk of Low Reviews

This is a project for the subject Programming for Data Analytics at Rennes School of Business. It explores whether information available at delivery can help prioritize orders at risk of a subsequent low customer review.

Using eight Olist datasets, we built an analytical sample of 91,056 eligible orders, handled missing values and multiple records per order, and compared Logistic Regression with Random Forest using separate training, validation and test sets.

The selected model identified 683 low-review orders within the highest-scoring 10% of the test sample, achieving 37.5% precision, 21.2% recall and a lift of 2.12 over random selection.

This is an academic analysis with moderate predictive performance. Results apply to the selected historical sample and do not establish causality or demonstrate the impact of a customer-support intervention.

Tools: Python, Pandas, NumPy, Matplotlib, Seaborn and scikit-learn.

[Notebook](BrazilianE_Commerce.ipynb) · [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)


## Data attribution and license

The eight CSV files come from the [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/olistbr/brazilian-ecommerce), published by Olist on Kaggle under the [Creative Commons Attribution–NonCommercial–ShareAlike 4.0 International license](https://creativecommons.org/licenses/by-nc-sa/4.0/). The CSVs are included for this noncommercial academic project. Keep them alongside the notebook and run its cells in order. The analysis does not use the geolocation CSV.

## Group Project Team members 
*   **[Florencia Delgado](https://github.com/florencia-delgado)** 
*   **[Clay Gutierrez](https://github.com/Clay2605293)**   
*   **[Humberto Mondragon](https://github.com/HumbertoMondragon)**
*   **[Patricio Villalobos](https://github.com/PatoLeonV)**    
