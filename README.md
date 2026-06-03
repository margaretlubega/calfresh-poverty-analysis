# Predicting County-Level Poverty in California

> A regression pipeline that predicts poverty rates for California's **58 counties** from Census demographics and CalFresh program reach, cutting prediction error to about a fifth of a county-average baseline and surfacing child-population share as the dominant driver.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Result](https://img.shields.io/badge/Error-~5%C3%97%20below%20baseline-0A7C75)

CalFresh is California's food-assistance program, and the question behind this project is a policy-relevant one: which county characteristics best explain where poverty concentrates, and how far does program reach go in tracking it? The work joins federal Census data with state CalFresh reach figures, then models poverty rate at the county level so the drivers can be ranked and the geography made visible.

![Findings at a glance: error roughly five times below baseline, child demographics driving most of the model, CalFresh reach a weak signal, and a clear regional gradient](images/findings-at-a-glance.png)

## The data

| | |
|---|---|
| **Census source** | ACS 5-Year Subject Table S1701 (poverty status), 2019, 2020, 2021 |
| **Program source** | CalFresh Program Reach Index (PRI), state data |
| **Unit of analysis** | California's 58 counties across three years |
| **Merged dataset** | 174 county-year rows, reshaped from indicator-year to county-year |
| **Target** | County poverty rate |
| **Features** | age composition (under 5, under 18), unemployment, education, and CalFresh PRI |

## Approach

The modeling moved from a deliberately simple floor to stronger learners, so every gain is measured against a real baseline:

1. **Baseline:** predict every county's poverty rate as the overall mean.
2. **Linear and ensemble models:** Linear Regression, Random Forest, and Gradient Boosting Regressor.
3. **Validation:** 10-fold cross-validation with standardized features, scoring on held-out folds rather than training fit.

## What the data shows

Poverty rate correlates tightly with a county's age structure and labour-force profile, while CalFresh program reach moves more independently.

![Correlation heatmap of features against poverty rate](images/correlation-heatmap.png)

There is a clear regional gradient and a steady downward drift across the three years, with the Central region carrying the highest rates and the Bay Area the lowest.

![Average poverty rate by California region and year](images/poverty-by-region-year.png)

At the county level the spread is wide, from Tulare and Fresno at the top to San Mateo, Marin, and Santa Clara at the bottom.

![Top and bottom 10 counties by average poverty rate](images/poverty-by-county.png)

## Results

Evaluated with 10-fold cross-validation, the Gradient Boosting model drove mean squared error down to roughly **0.0004**, against a mean-prediction baseline of **0.00192**, about a five-times reduction, and it held steady across folds rather than overfitting (every fold landed near or below 0.001).

The feature-importance picture was decisive. The under-18 population share alone accounted for **0.74** of predictive importance and the under-5 share another **0.17**, so child demographics together drove about **91%** of the model's signal. Unemployment contributed modestly (0.05), while CalFresh program reach (0.02) and the no-high-school share (0.02) barely registered. That low weight for program reach echoes its weak **0.42** correlation with poverty: reach alone is not where the structural story sits.

Because the modeling unit is counties, the dataset is small by design (174 county-year rows), so the result is best read as a clear, interpretable signal about poverty's structural drivers rather than a large-scale forecasting system.

## My role

My contribution ran from raw files to fitted model:

- **Data integration:** combined three years of ACS tables, reshaped them from indicator-year rows into a clean county-year structure, cleaned the CalFresh PRI data, and merged the two sources into the modeling dataset.
- **Exploratory analysis:** distribution checks, the correlation analysis above, feature-versus-target relationships, regional and time-based trends, and county-level disparity views.
- **Modeling:** built the mean baseline and the improved Gradient Boosting Regressor with 10-fold cross-validation, and ran the feature-importance analysis.

**Team:** Alex Kim, Kirthi Shanbhag, Margaret Lubega.

## Repository contents

```
calfresh-poverty-analysis/
├── README.md
├── calfresh-poverty-analysis.ipynb     integration, EDA, and modeling
└── images/
    ├── findings-at-a-glance.png
    ├── correlation-heatmap.png
    ├── poverty-by-region-year.png
    └── poverty-by-county.png
```

## Tech and methods

Python, pandas, NumPy, scikit-learn (Linear Regression, Random Forest, Gradient Boosting), matplotlib, seaborn, and Jupyter, with 10-fold cross-validation and feature scaling.

## A note on the data

All inputs are public. The Census figures come from the American Community Survey 5-Year Subject Tables (S1701), and the CalFresh reach data is publicly accessible state data. The raw files are not bundled in this repository; they can be obtained directly from those sources under their original terms.

---

UC Berkeley, Master of Information and Data Science. DATASCI 207: Applied Machine Learning.
