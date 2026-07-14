# Food Loss Prediction Across Countries

A data science project exploring global food loss patterns using FAO data, combining exploratory analysis, data cleaning, dataset merging, and machine learning to predict food loss percentages across countries and commodities.

---

## Overview

Food loss is a serious global issue. According to the FAO, around 14% of the world's food, valued at $400 billion, is lost every year between harvest and the retail market. At the same time, an estimated 17% is wasted at the retail and consumer level. The environmental impact is significant too since decomposing food in landfills produces methane, a greenhouse gas that contributes to climate change.

This project uses real FAO data to explore where and how food is being lost, and then builds a machine learning model to predict food loss percentages based on country, commodity, year, and supply chain stage.

---

## Datasets

Both datasets were sourced from the **FAO (Food and Agriculture Organization of the United Nations)** and the **UN Trade Statistics** database.

| Dataset | Records | Description |
|---|---|---|
| FAO Food Loss (`Fdata.csv`) | 27,773 rows | Food loss percentages by country, commodity, year, and supply chain activity |
| UN Export Data (`UNdata_Export.csv`) | 89,937 rows | Commodity export trade values and weights by country and year |

The two datasets were merged on country, commodity, and year to enrich the loss data with trade and weight context.

---

## Project Structure

```
1. Introduction            - Background and motivation
2. Column Description      - Feature explanation
3. Importing Libraries     - Setup
4. Reading the Datasets    - Loading and initial inspection
5. Data Exploration        - Pre-cleaning analysis and visualisations
6. Data Cleaning           - Handling nulls, outliers, renaming, aligning country/commodity names
7. Merging Datasets        - Joining FAO loss data with UN export data
8. Data Exploration        - Post-cleaning analysis with interactive Plotly charts
9. Modelling               - Feature combination testing, GridSearch, SVR training and prediction
10. Conclusion             - Results and reflections
```

---

## Key Steps

### Data Cleaning
- Dropped sparse columns like `treatment`, `cause_of_loss`, `region` (over 26,000 nulls each)
- Filled missing `activity_when_lost` and `location_where_lost` values with `"Unknown"` rather than dropping rows
- Resolved country name mismatches between the two datasets (e.g. `"USA"` vs `"United States of America"`, `"Syria"` vs `"Syrian Arab Republic"`)
- Aligned commodity names across both datasets
- Removed outliers in `loss_percentage` above the IQR upper bound (10.38% of data)

### Merging
- Joined on `country`, `commodity`, and `year`
- Derived `loss_usd` and `loss_kg` columns by applying the loss percentage to trade and weight values

### Modelling
- Tested **three model types** across **every possible feature combination**: Linear Regression, Polynomial Regression, and SVR
- Used **One-Hot Encoding** for all categorical features
- Used **GridSearchCV** to tune SVR hyperparameters (C and kernel)
- Focused the model on 20 selected countries chosen by data volume, export weight, and trade value to reduce overfitting

---

## Results

The best performing model was **SVR with a polynomial kernel** using all available features:

| Model | Features | R² Score | MSE |
|---|---|---|---|
| SVR (polynomial) | country, commodity, year, activity, location | **0.873** | **0.535** |

The model was then used to predict food loss percentages for Maize (corn) on farms across the top 10 countries with most data, forecasting through to 2026.

---

## Tech Stack

- **Python** (pandas, NumPy, scikit-learn, scipy, statsmodels)
- **Visualisation**: Matplotlib, Seaborn, Plotly Express
- **ML**: scikit-learn (LinearRegression, SVR, GridSearchCV, PolynomialFeatures, PCA, RFE)
- **Data quality**: missingno

---

## How to Run

1. Clone the repo and open `Food_Loss.ipynb` in Jupyter Notebook or JupyterLab
2. Place `Fdata.csv` and `UNdata_Export.csv` in the same directory
3. Install dependencies:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn plotly missingno scipy statsmodels
```
4. Run all cells from top to bottom

---

## Reflections and Next Steps

The predicted values tend to skew slightly higher than actual values, which in practice is actually preferable for food loss scenarios since overestimating loss and preparing for it is better than underestimating it.

A few things that could improve this further:
- Adding month-level data to capture seasonal patterns (Spring/Summer/Fall/Winter)
- Grouping countries by continent for a regional comparison
- World map visualisation for loss distribution
- Trying ARIMA for time series forecasting if month data becomes available

---

*Built by [Mike](https://github.com/Mikey-OG)*
