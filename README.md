# Indian City AQI Analysis

Analysis of air quality trends across Indian cities using pollutant
concentration data (PM2.5, PM10, NOx, SO2, CO, O3, etc.), with two
modeling tasks:

## Tasks

- **Regression**: Predict continuous AQI value using Linear Regression
- **Classification**: Predict AQI category (Good/Moderate/Poor/etc.)
  using Logistic Regression

## Results

- Linear Regression: R² = 0.858, RMSE = 52.34
- Logistic Regression: Accuracy = 74.6%, weighted F1 = 0.74

## Dataset

[Air Quality Data in India
(2015-2020)](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
--- city-day level pollutant and AQI data.

## Tools

Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

## Visualizations

![Actual vs Predicted](actual_vs_predicted_aqi.png) ![Confusion
Matrix](confusion_matrix.png) ![Feature
Importance](feature_importance.png)
