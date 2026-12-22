# Customer Churn Prediction | 60-Day Inactivity

[Open the executed notebook](Customer_Churn_Prediction.ipynb) · [Run on Kaggle](https://www.kaggle.com/code/mohamed1970/customer-churn-prediction-60-day-inactivity) · [Mohamed Farouk](https://mfarouk2012-cell.github.io/#churn)

A retention team can review one in five buyers. Does a model using recency, frequency and monetary value (RFM) identify more customers who will stop buying for 60 days than a list based only on their last purchase?

## October 2011 results

Of 2,455 eligible customers, 1,063 placed no qualifying order in the following 60 days. Each method selected 491 customers.

| Method | ROC AUC | Brier score | Inactive buyers identified | Precision |
|---|---:|---:|---:|---:|
| Recency only | 0.5890 | 0.2494 | 292 | 59.5% |
| RFM logistic regression | 0.6916 | 0.2259 | 306 | 62.3% |

**The ranking improved, but the gain at this budget remains uncertain.** RFM identified 14 additional inactive buyers. The paired 95% bootstrap interval for the precision difference spans −1.6 to +8.4 percentage points. The model also forecast 52.4% inactivity against 43.3% observed.

## Evaluation design

- Use the previous 120 days of identified merchandise purchases at each cutoff. Inactivity is a temporary proxy for churn.
- Train only on snapshots whose 60-day outcome windows have ended. Compare logistic regression and gradient boosting in June and August.
- Evaluate the selected logistic model in October. Earlier projects examined sales in this period, and customers may recur across dates. This is a retrospective comparison.
- Before using scores for budgeting, check calibration on later cohorts. A randomized outreach experiment would measure the effect of contacting customers.

## Run locally

Install dependencies with `python -m pip install jupyterlab pandas numpy matplotlib openpyxl scikit-learn threadpoolctl`. Open the notebook and run all cells in order. For offline use, place [online+retail.zip](https://archive.ics.uci.edu/static/public/352/online+retail.zip) in the working directory.

Chen, D. (2015). [Online Retail](https://doi.org/10.24432/C5BW33). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). This analysis filters and aggregates the source invoices.
