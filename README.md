## Forecasting Half-Hourly Wholesale Electricity Prices Across New Zealand Using Machine Learning

## Project Overview

Wholesale electricity prices in New Zealand fluctuate throughout the day and can vary significantly across regions. These fluctuations are influenced by electricity demand, generation availability, generation mix, weather conditions and market dynamics.

This project investigates how machine learning can be used to forecast wholesale electricity prices 30 minutes ahead across five New Zealand pricing regions.

The project compares different machine learning algorithms and feature configurations to understand which variables contribute to predictive performance and how forecasting accuracy varies between regions.

**Study period:** 1 November 2022 – 31 October 2026  
**Geographic coverage:** Five New Zealand electricity pricing regions  
**Forecast horizon:** 30 minutes ahead  
**Data frequency:** Half-hourly electricity market data and hourly weather observations

## Business Problem

Electricity price volatility creates uncertainty for electricity consumers, generators and other market participants.

More accurate short-term price forecasts could help electricity consumers, particularly energy-intensive businesses, anticipate periods of high prices and consider adjusting flexible electricity consumption where operational and contractual conditions allow.

**Research question:**

How accurately can machine learning models forecast the next half-hour wholesale electricity price across five pricing regions in New Zealand?

## Project Objectives

- Explore historical wholesale electricity prices and identify temporal and regional patterns.
- Investigate relationships between electricity prices, demand, generation, generation mix and weather.
- Develop regional machine learning models to forecast wholesale electricity prices 30 minutes ahead.
- Compare Ridge Regression, Random Forest and XGBoost.
- Evaluate different feature configurations and the impact of hyperparameter tuning.
- Examine model errors, limitations and the challenges of forecasting extreme price movements.

## Data Sources

The project uses historical New Zealand electricity market data and weather observations.

| Dataset | Source | Purpose |
|---|---|---|
| Wholesale electricity prices | Electricity Authority (EA) | Target variable and historical price analysis |
| Electricity demand | Electricity Authority (EA) | Regional demand features |
| Electricity generation | Electricity Authority (EA) | Regional generation and generation mix |
| Weather observations | National Institute of Water and Atmospheric Research (NIWA) | Weather-related predictor variables |

The raw datasets are not included in this repository. Users should obtain the source data from the relevant providers and place the files in the appropriate local data directories before executing the notebooks.

## Geographic Scope

The analysis covers five New Zealand pricing regions:

- UNI – Upper North Island
- CNI – Central North Island
- LNI – Lower North Island
- USI – Upper South Island
- LSI – Lower South Island

Regional models are developed independently to account for differences in electricity market behaviour across regions.

## Methodology

The project follows these main stages:

1. **Data collection and preparation:** Import, inspect and prepare electricity market and weather datasets.
2. **Exploratory data analysis:** Investigate price distributions, temporal patterns, regional differences, demand, generation and weather relationships.
3. **Feature engineering:** Develop temporal, market, weather and historical price features.
4. **Model development:** Train and compare regional machine learning models.
5. **Hyperparameter tuning:** Evaluate whether model optimisation improves predictive performance.
6. **Model evaluation:** Assess performance using R², Root Mean Squared Error (RMSE) and Mean Absolute Error (MAE).
7. **Error analysis:** Investigate residuals, prediction errors and model limitations.

## Machine Learning Models

Three algorithms are evaluated:

- Ridge Regression
- Random Forest
- XGBoost

Models are trained separately for each of the five pricing regions.

## Feature Configurations

Different predictor configurations are compared to investigate the contribution of additional information.

| Configuration | Description |
|---|---|
| A | Temporal features |
| B | Temporal features and market variables |
| C Full | Market variables and weather features |
| C Reduced | Reduced market and weather feature configuration |
| D | Additional seven-day historical price features |
| E | Short-term historical price features |
| F | 24-hour buffered historical price features |

Baseline and tuned model performance are compared to assess the impact of hyperparameter optimisation.

## Model Evaluation

Model performance is assessed using:

- **R²:** Measures the proportion of variation explained by the model relative to a mean-prediction baseline.
- **RMSE:** Measures prediction error while penalising larger errors more heavily.
- **MAE:** Measures the average absolute difference between predicted and actual prices.

Chronological training, validation and test datasets are used to preserve the time-series structure.

## Key Findings

The analysis identifies differences in predictive performance across regions and feature configurations.

The short-term historical price configuration (Feature E) produces the strongest retrospective test performance among the configurations examined. However, its results should not automatically be interpreted as achievable real-time forecasting performance because the availability of historical final-price information at the forecast origin requires further verification.

The seven-day buffered configuration generally performs poorly, while the 24-hour buffered configuration produces intermediate results.

Adding market information can improve performance in some regions, although the improvements are not consistent across all regions.

## Limitations

- Wholesale electricity prices are volatile and can experience sudden extreme movements.
- Model performance differs across regional pricing areas.
- Extreme price events remain challenging to predict.
- Historical final-price features require careful consideration of publication timing to avoid information leakage.
- Weather observation timestamps do not independently establish when observations became available to market participants.
- Forecasting performance should be interpreted in the context of the information available at the forecast origin.

## Repository Structure

- `notebooks/` – Exploratory data analysis and machine learning modelling notebooks.
- `presentation/` – Project presentation.
- `images/` – Selected project visualisations.
- `requirements.txt` – Python dependencies.
- `README.md` – Project documentation.

## Tools and Technologies

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Reproducibility

To reproduce the analysis:

1. Clone or download this repository.
2. Install the required Python packages listed in `requirements.txt`.
3. Obtain the relevant electricity market and NIWA weather datasets from their original providers.
4. Place the raw datasets in the local data directories expected by the notebooks.
5. Execute the exploratory data analysis notebook.
6. Execute the modelling notebook.

Raw datasets are excluded from version control.

## Project Outcome

This project provides a comparative assessment of machine learning approaches for short-term wholesale electricity price forecasting across New Zealand's five pricing regions. It highlights the contribution of different predictor groups, regional differences in forecasting performance and the importance of considering information availability when developing practical forecasting models.
