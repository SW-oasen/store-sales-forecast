# Store Sales - Time Series Forecasting

## portfolio website on GitHub
https://sw-oasen.github.io/yuchuan-portfolio/#projects

## Project Overview

This project aims to forecast sales for thousands of product families sold at Corporation Favorita stores in Ecuador. The goal is to build a reliable time-series model that accurately predicts sales based on historical data and external factors like promotions, holidays, and oil prices.

The dataset is from the Kaggle competition: [Store Sales - Time Series Forecasting](https://www.kaggle.com/c/store-sales-time-series-forecasting).

> **📊 Portfolio Note**: This repository contains the complete analysis workflow and business intelligence dashboard. Due to GitHub size limits, large data files (1.5GB+) are referenced via Kaggle links. All notebooks, models, and key results are included for full reproducibility.

## Project Structure

The repository is organized into the following directories:

-   `data/`: Contains the raw and intermediate datasets.
-   `notebooks/`: Jupyter notebooks detailing the end-to-end workflow.
-   `models/`: Stores trained model pipelines (`.joblib`) and their metadata (`.json`).
-   `reports/`: Contains generated outputs like feature importance tables (`.csv`) and plots (`.png`).
-   `dashboards/`: Power BI dashboard files and comprehensive business intelligence analysis.

## Workflow

The analysis is broken down into a series of Jupyter notebooks:

1.  **`01_exploration.ipynb`**:
    -   Loads the raw datasets (`train`, `stores`, `oil`, `holidays`).
    -   Performs initial data cleaning and type conversion.
    -   Conducts Exploratory Data Analysis (EDA) to understand trends, seasonality, and distributions in the data.

2.  **`02_feature_engineering.ipynb`**:
    -   Creates time-series features such as lags, rolling window statistics (mean, std), and date-based features (day of week, month, year).
    -   Merges external data like oil prices and holiday information.
    -   Prepares the feature-rich dataset for model training.

3.  **`03_modeling_baseline.ipynb`**:
    -   Implements baseline forecasting models (Seasonal Naive, Simple Moving Average).
    -   Establishes performance benchmarks for comparison with advanced models.
    -   Splits data into training and holdout sets based on time.

4.  **`04_modeling_advanced.ipynb`**:
    -   Trains advanced regression models including XGBoost and Random Forest.
    -   Performs hyperparameter tuning and cross-validation.
    -   Evaluates models on the holdout set using RMSE, MAE, and MAPE metrics.

5.  **`05_feature_importance_store_model.ipynb`**:
    -   Trains the final, best-performing model (XGBoost) on the full training dataset.
    -   Calculates and saves model-agnostic (Permutation) and model-specific (SHAP) feature importances to explain the model's predictions.
    -   Saves the complete prediction pipeline (preprocessor + model) and associated metadata.
    -   Exports the model's predictions on the holdout set for further analysis or BI purposes.

6.  **`06_automl_comparison.ipynb`**:
    -   Implements FLAML AutoML for automated machine learning comparison.
    -   Compares automated feature selection and model optimization against manual approaches.
    -   Generates comprehensive performance reports and model diagnostics.

## Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd store-sales-forecast
    ```

2.  **Create and activate a virtual environment:**
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

## Business Intelligence Dashboard

The project includes a comprehensive Power BI dashboard that transforms machine learning predictions into actionable business insights. The dashboard analyzes FLAML AutoML model performance across **54 stores** and **33 product families**, covering **$48.03M in total sales**.

### Key Dashboard Findings

**Model Performance Metrics:**
- **Overall MAE**: $69.17 with 44.5% prediction accuracy
- **RMSE**: 237.8 across all stores and categories  
- **Feature Importance**: Rolling averages (61.3%) and lag features (34.7%) drive model predictions
- **Temporal Patterns**: Strong weekly seasonality with Sunday peaks and Friday lows

**Store Performance Analysis:**
- **Top Revenue Generator**: Store 44 ($2.5M sales) but highest prediction error ($132.99 MAE)
- **Best Performing Store**: Store 26 with lowest MAE of $31.29 (benchmark for optimization)
- **Performance Range**: 20% of stores achieve MAE under $50, indicating significant optimization opportunities
- **Volume Distribution**: Extreme variation from $95K (smallest) to $2.5M+ (largest) annual sales

**Category Intelligence:**
- **GROCERY I**: Dominates with $14.8M sales (31% of total revenue)
- **Top Categories**: BEVERAGES ($10.7M), PRODUCE ($7.4M), CLEANING ($4.0M), DAIRY ($2.7M)
- **Forecasting Challenges**: PRODUCE category shows highest MAE (199.49) despite high R² (0.98)
- **Promotional Impact**: Clear positive correlation between promotion intensity and sales uplift

**Operational Insights:**
- **Weekly Patterns**: Sunday peak sales (~9M), Friday lowest (~6M) enable optimized staffing
- **Seasonal Stability**: Model maintains consistent performance across 4+ year period (2013-2017)
- **Promotion Effectiveness**: Strong correlation data supports evidence-based campaign planning
- **Store Network**: 54 stores provide sufficient scale for meaningful statistical analysis

### Strategic Recommendations

**Immediate Actions (0-30 days):**
1. **Investigate Store 44**: High sales volume with high prediction errors needs operational review
2. **Replicate Store 26 Success**: Use as best practice model for other locations
3. **Focus on GROCERY I**: Small improvements in largest category yield significant impact
4. **Leverage Weekly Patterns**: Optimize inventory and staffing for known seasonal cycles

**Medium-term Improvements (1-3 months):**
1. **Store Clustering**: Group similar stores for specialized forecasting models
2. **Category-Specific Models**: Develop targeted approaches for challenging categories like PRODUCE
3. **Feature Engineering**: Expand rolling averages given their 61.3% model importance
4. **Promotional Integration**: Incorporate promotion calendar into forecasting system

## How to Run

To reproduce the results, run the Jupyter notebooks in the `notebooks/` directory in sequential order (01 through 06). For business intelligence analysis, refer to the Power BI dashboard files in the `/dashboards` directory.

## Conclusion

The project delivers a comprehensive forecasting solution combining advanced machine learning with actionable business intelligence:

**Technical Achievement:**
- **FLAML AutoML Model**: Achieves MAE of $69.17 with 44.5% accuracy across 54 stores
- **Feature Engineering Success**: Rolling averages and lag features account for 95% of model importance
- **Robust Validation**: 4+ years of historical data (2013-2017) ensures reliable performance metrics
- **Scalable Architecture**: Handles 33 product families with varying sales characteristics

**Business Impact:**
- **Revenue Analysis**: $48.03M total sales with clear performance benchmarks across stores
- **Operational Intelligence**: Weekly patterns enable optimized staffing and inventory management  
- **Strategic Insights**: Store 44 ($2.5M sales) vs Store 26 (best MAE $31.29) comparison reveals improvement opportunities
- **Category Focus**: GROCERY I dominance ($14.8M, 31% of sales) guides investment priorities

**Deliverables:**
- **End-to-End ML Pipeline**: Complete preprocessing, training, and prediction workflow
- **Power BI Dashboard**: 6-page comprehensive business intelligence analysis
- **Performance Benchmarking**: Store and category-level accuracy metrics for continuous improvement
- **Actionable Recommendations**: Specific strategic and operational guidance for stakeholders

The final FLAML AutoML model and complete prediction pipeline are saved in the `models/` directory, while the comprehensive Power BI dashboard provides ongoing business intelligence for decision-making. Feature importance analysis confirms that recent sales patterns and rolling averages are the most significant predictors, enabling both technical optimization and business strategy alignment.
