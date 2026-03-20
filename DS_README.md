# 🌦️ Weather Trend Forecasting — Data Science Technical Assessment

**Author:** Khai Hoang Do  
**Role:** AI Engineer Intern — PM Accelerator  
**Dataset:** [Global Weather Repository (Daily Updating)](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)

---

## Overview

A comprehensive data science analysis of the Global Weather Repository dataset, featuring both basic and advanced techniques including EDA, anomaly detection, multiple forecasting models, ensemble learning, climate analysis, air quality correlation, feature importance, spatial analysis, and AI-generated insights.

## What's Included

| Section | Techniques |
|---|---|
| Data Cleaning | Missing value imputation, outlier detection (IQR), normalization (StandardScaler) |
| Basic EDA | Temperature/precipitation distributions, correlations, weather condition analysis |
| Advanced EDA | Isolation Forest anomaly detection |
| Forecasting | Linear Regression, Ridge, Random Forest, Gradient Boosting |
| Ensemble | Voting Regressor combining top models |
| Climate Analysis | Regional temperature patterns by latitude zones |
| Air Quality | Correlation between weather parameters and air quality metrics |
| Feature Importance | MDI, Permutation Importance, Correlation-based |
| Spatial Analysis | Global scatter maps, latitude bands, continental comparisons |
| AI Insights (Bonus) | OpenAI GPT-powered executive summary |

## How to Run

### Option 1: Kaggle (Recommended)
1. Go to [Kaggle](https://www.kaggle.com/datasets/nelgiriyewithana/global-weather-repository)
2. Click "New Notebook"
3. Upload `Weather_Trend_Forecasting.ipynb`
4. Run all cells

### Option 2: Local
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openai
jupyter notebook Weather_Trend_Forecasting.ipynb
```
Place `GlobalWeatherRepository.csv` in the same directory.

## Requirements

```
pandas
numpy
matplotlib
seaborn
scikit-learn
openai (optional — for AI insights)
```

## Key Results

- **Best Model:** Linear Regression / Ridge Regression with strong R² scores
- **Ensemble** model provides robust performance combining multiple approaches
- **Anomaly Detection** identified ~3% of records as extreme weather events
- **Feature Importance** consistently highlights lag features and atmospheric pressure as top predictors
- **Spatial Analysis** confirms latitude as the dominant factor in global temperature variation

## About PM Accelerator

The **Product Manager Accelerator** is the largest product manager community in the world, empowering professionals through real-world AI product development experiences.

🔗 [PM Accelerator on LinkedIn](https://www.linkedin.com/company/product-manager-accelerator/)
