# Road Traffic Mortality in GCC Countries: A Regression Analysis

Do the GCC countries have higher road traffic mortality than income, oil rents and temperature would predict? (2000–2019)

This was a five-member team project for CS471. This repository covers my part: **modeling and diagnostics**.

## What I did
- Grouped 80/20 train/test split by country, repeated 100 times
- Multicollinearity check (VIF) and predictor selection
- Multiple linear regression with country-clustered standard errors
- Residual diagnostics, GCC out-of-sample analysis and sensitivity models

## Model
Mortality = 57.97 − 4.65 ln(GDP per capita) + 0.150 Oil rents + 0.156 Temperature

## Key results
- In-sample R² = 0.482 on 160 non-GCC countries
- Mean test R² = 0.431 across 100 splits (the seed-42 split gave −0.041, so performance depends on which countries are held out)
- GCC mortality averaged 5.19 deaths per 100,000 above predictions (one-sided p = 0.0095); Bahrain was below its prediction
- These are associations, not causal effects

## Data
- World Bank, World Development Indicators: road mortality, GDP per capita (PPP), oil rents
- Copernicus Climate Change Service (ERA5), processed by Our World in Data: annual mean temperature

## How to run
Put `04_clean_analysis_dataset.csv` next to the notebook, install numpy, pandas, scipy, statsmodels, scikit-learn and matplotlib, then run all cells.
