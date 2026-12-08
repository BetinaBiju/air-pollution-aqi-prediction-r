# Air Pollution Analysis and Next-Day AQI Prediction (R)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/<your-username>/air-pollution-aqi-prediction-r/blob/main/notebooks/air_pollution.ipynb)

## Overview
One short paragraph on the problem: air pollution in Indian cities and why forecasting AQI helps.

## Key Results
- Random forest R² = 0.87, RMSE = 40.8 (linear regression: R² = 0.83, RMSE = 45.9)
- AQI category classifier accuracy: 81.4%
- AQI was about 39% lower in Mar-Jun 2020 than in 2019 (lockdown)
- Most polluted: Ahmedabad, Delhi, Patna, Gurugram, Lucknow; worst months: Nov-Jan

## Visuals
![Top cities](images/top_cities.png)
![Feature importance](images/feature_importance.png)

## Dataset
Kaggle: "Air Quality Data in India (2015-2020)" (`city_day.csv`). Download it and place it in the `data/` folder.

## How to Run
1. Open the notebook in Google Colab (badge above) and set the runtime to R.
2. Upload `city_day.csv`.
3. Run all cells.
4. (Optional) Run the Shiny app: `shiny::runApp("app")`

## Methodology
Cleaning, EDA, next-day AQI target, time-based split, linear regression, random forest, classification.

## Tools
R, tidyverse, lubridate, caret, randomForest, Shiny, Google Colab

## Limitations and Future Work
- Missing values filled with medians; no weather data
- Ideas: add weather variables, try XGBoost, deploy the app online

## Author
[Betina Biju], [SSIT]
