# Power BI Dashboard Guide - Store Sales Forecasting Project

## 📊 Overview

This guide provides step-by-step instructions for creating interactive Power BI dashboards to visualize the store sales forecasting results. The dashboards will help stakeholders understand model performance, sales trends, and business insights.

---

## 📁 Data Sources

### Available Data Files (located in `../reports/tables/`)

1. **Model Predictions:**
   - `flaml_predictions_holdout.csv` - FLAML AutoML predictions with error metrics
   - `pred_advanced_holdout.csv` - Advanced manual model predictions
   - `predictions_holdout_saved_model.csv` - Saved model predictions
   - `pred_global_ml.csv` - Global ML model predictions
   - `pred_seasonal_naive.csv` - Seasonal naive baseline predictions
   - `pred_sarimax_topK.csv` - SARIMAX model predictions

2. **Model Performance:**
   - `flaml_vs_baseline_comparison.csv` - Model comparison metrics
   - `advanced_holdout_summary.csv` - Advanced model performance summary
   - `baseline_summary.csv` - Baseline model performance
   - `advanced_cv_metrics.csv` - Cross-validation metrics

3. **Feature Analysis:**
   - `feature_importance_model_specific.csv` - Model-specific feature importance
   - `feature_importance_permutation.csv` - Permutation-based importance
   - `automl_flaml_feature_importance.csv` - FLAML feature importance

4. **Segmented Performance:**
   - `flaml_performance_by_store.csv` - Store-level performance metrics
   - `flaml_performance_by_family.csv` - Product family performance metrics
   - `flaml_performance_by_sales_range.csv` - Performance across sales ranges

5. **Original Data:**
   - `features_model_ready.csv` - Full feature set with historical sales

### Raw Data Files (located in `../data/`)
   - `train.csv` / `train_clean.csv` - Historical sales data
   - `stores.csv` - Store metadata
   - `holidays_events.csv` - Holiday information
   - `oil.csv` - Oil price data
   - `transactions.csv` - Transaction counts

---

## 🎯 Recommended Dashboard Structure

### Dashboard 1: **Executive Summary**
**Purpose:** High-level KPIs and model performance overview

**Key Visualizations:**
1. **KPI Cards:**
   - Total Sales (Actual vs Predicted)
   - Overall RMSE
   - Overall MAE
   - Overall R² Score
   - Model Accuracy %

2. **Model Comparison Chart:**
   - Bar chart comparing RMSE/MAE across all models
   - Data source: `flaml_vs_baseline_comparison.csv`

3. **Time Series Line Chart:**
   - Daily actual vs predicted sales over holdout period
   - Data source: `flaml_predictions_holdout.csv`
   - X-axis: Date
   - Y-axis: Sales (actual and predicted_sales)

4. **Performance Gauge:**
   - MAPE% gauge (0-100%)
   - Color-coded: Green (<10%), Yellow (10-20%), Red (>20%)

---

### Dashboard 2: **Sales Analysis**
**Purpose:** Deep dive into sales patterns and trends

**Key Visualizations:**
1. **Sales by Store:**
   - Clustered bar chart: Top 10 and Bottom 10 stores by total sales
   - Data source: `flaml_performance_by_store.csv`

2. **Sales by Product Family:**
   - Horizontal bar chart: Total sales by family (sorted)
   - Data source: `flaml_performance_by_family.csv`

3. **Sales Distribution:**
   - Histogram showing sales value distribution
   - Data source: `flaml_predictions_holdout.csv`

4. **Weekly/Monthly Trends:**
   - Line chart with date hierarchy
   - Ability to drill down: Year → Month → Week → Day

5. **Promotion Impact:**
   - Stacked bar chart: Sales with vs without promotions
   - Data source: `features_model_ready.csv` (onpromotion column)

**Filters/Slicers:**
- Date range slider
- Store number multi-select
- Product family multi-select

---

### Dashboard 3: **Model Performance Deep Dive**
**Purpose:** Detailed model evaluation and diagnostics

**Key Visualizations:**
1. **Error Distribution:**
   - Histogram of residuals (actual - predicted)
   - Data source: Calculated column from `flaml_predictions_holdout.csv`

2. **Actual vs Predicted Scatter:**
   - Scatter plot with reference line (y=x)
   - Color by product family
   - Size by absolute error

3. **Performance by Store:**
   - Heatmap: Stores × Metrics (MAE, MAPE, R²)
   - Data source: `flaml_performance_by_store.csv`

4. **Performance by Family:**
   - Table with conditional formatting
   - Columns: Family, Total_Sales, MAE, MAPE, R²
   - Data source: `flaml_performance_by_family.csv`

5. **Performance by Sales Range:**
   - Bar chart showing MAE/R² across different sales bins
   - Data source: `flaml_performance_by_sales_range.csv`

6. **Metrics Over Time:**
   - Line chart: Daily MAE/RMSE over holdout period
   - Rolling 7-day average

---

### Dashboard 4: **Feature Importance & Insights**
**Purpose:** Understanding what drives predictions

**Key Visualizations:**
1. **Top 20 Features:**
   - Horizontal bar chart of feature importance
   - Data source: `automl_flaml_feature_importance.csv`

2. **Feature Category Breakdown:**
   - Pie/Donut chart grouping features by category:
     - Lag features (lag_1, lag_7, etc.)
     - Rolling statistics (roll7_mean, roll28_mean, etc.)
     - Promotional features (onpromotion, promo_roll7, etc.)
     - Temporal features (dow, month, year, etc.)
     - External factors (oil_roll7, is_holiday, etc.)

3. **Feature Comparison:**
   - Grouped bar chart comparing feature importance across different models
   - Data sources: `feature_importance_model_specific.csv`, `automl_flaml_feature_importance.csv`

4. **Feature Correlation Matrix:**
   - Matrix visual showing correlations (if available)

---

### Dashboard 5: **Business Insights**
**Purpose:** Actionable insights for business stakeholders

**Key Visualizations:**
1. **Best/Worst Performing Stores:**
   - Card visuals showing top 3 best and worst stores
   - Data source: `flaml_performance_by_store.csv`

2. **Forecast Reliability Map:**
   - Map visual (if store location data available)
   - Size: Total sales
   - Color: MAPE% (prediction accuracy)

3. **Product Family Profitability:**
   - Treemap of product families
   - Size: Total sales
   - Color: Prediction accuracy

4. **Error Trends:**
   - Line chart showing prediction error trends over time
   - Identify systematic under/over-forecasting

5. **Recommendations Table:**
   - Text table with conditional formatting highlighting:
     - Families with high error rates (need model improvement)
     - Stores with consistent accuracy (best practices)
     - Sales ranges with poor performance

---

## 🔧 Power BI Setup Instructions

### Step 1: Import Data

1. **Open Power BI Desktop**
2. Click **Get Data** → **Text/CSV**
3. Navigate to `reports/tables/` folder
4. Import the following files in order:
   - `flaml_predictions_holdout.csv`
   - `flaml_performance_by_store.csv`
   - `flaml_performance_by_family.csv`
   - `flaml_vs_baseline_comparison.csv`
   - `features_model_ready.csv` (optional, for deeper analysis)
   - `automl_flaml_feature_importance.csv`

5. For each file:
   - Click **Transform Data** to open Power Query Editor
   - Verify data types (dates, numbers, text)
   - Remove any unnecessary columns
   - Click **Close & Apply**

### Step 2: Create Relationships

1. Go to **Model View** (left sidebar)
2. Create relationships:
   - If using multiple prediction files, link them via `date`, `store_nbr`, and `family` columns
   - Link `features_model_ready.csv` to predictions via composite key: `date + store_nbr + family`

### Step 3: Create Calculated Columns

In **Data View**, add these calculated columns:

#### For `flaml_predictions_holdout` table:

```DAX
// Residual (Error)
Residual = [sales] - [predicted_sales]

// Absolute Error
Absolute_Error = ABS([sales] - [predicted_sales])

// Percentage Error (for non-zero sales)
Percentage_Error = 
    IF([sales] > 0, 
        ABS([sales] - [predicted_sales]) / [sales] * 100, 
        BLANK())

// Squared Error
Squared_Error = ([sales] - [predicted_sales])^2

// Year, Month, Week (for time intelligence)
Year = YEAR([date])
Month = FORMAT([date], "YYYY-MM")
MonthName = FORMAT([date], "MMM")
Week = WEEKNUM([date])
DayOfWeek = FORMAT([date], "ddd")

// Accuracy Flag
Accuracy_Flag = 
    SWITCH(TRUE(),
        [Percentage_Error] < 10, "Excellent (<10%)",
        [Percentage_Error] < 20, "Good (10-20%)",
        [Percentage_Error] < 30, "Fair (20-30%)",
        "Poor (>30%)")
```

### Step 4: Create Measures

Create a new table for measures: **Home** → **Enter Data** → Name it "_Measures"

Add these DAX measures:

```DAX
// === Performance Metrics ===

Total_Actual_Sales = SUM(flaml_predictions_holdout[sales])

Total_Predicted_Sales = SUM(flaml_predictions_holdout[predicted_sales])

RMSE = 
    SQRT(AVERAGE(flaml_predictions_holdout[Squared_Error]))

MAE = 
    AVERAGE(flaml_predictions_holdout[Absolute_Error])

MAPE = 
    AVERAGEX(
        FILTER(flaml_predictions_holdout, flaml_predictions_holdout[sales] > 0),
        ABS(flaml_predictions_holdout[sales] - flaml_predictions_holdout[predicted_sales]) 
        / flaml_predictions_holdout[sales]
    ) * 100

R_Squared = 
    VAR SSres = SUMX(flaml_predictions_holdout, POWER([sales] - [predicted_sales], 2))
    VAR MeanActual = AVERAGE(flaml_predictions_holdout[sales])
    VAR SStot = SUMX(flaml_predictions_holdout, POWER([sales] - MeanActual, 2))
    RETURN 
        1 - DIVIDE(SSres, SStot, 0)

// === Prediction Accuracy ===

Accuracy_Percentage = 
    (1 - [MAPE] / 100) * 100

Predictions_Within_10pct = 
    CALCULATE(
        COUNTROWS(flaml_predictions_holdout),
        flaml_predictions_holdout[Percentage_Error] <= 10
    )

Total_Predictions = COUNTROWS(flaml_predictions_holdout)

Accuracy_Rate_10pct = 
    DIVIDE([Predictions_Within_10pct], [Total_Predictions], 0) * 100

// === Bias Metrics ===

Mean_Residual = AVERAGE(flaml_predictions_holdout[Residual])

Forecast_Bias = 
    SWITCH(TRUE(),
        [Mean_Residual] > 5, "Over-forecasting",
        [Mean_Residual] < -5, "Under-forecasting",
        "Unbiased")

// === Time Intelligence ===

Sales_Previous_Period = 
    CALCULATE(
        [Total_Actual_Sales],
        DATEADD(flaml_predictions_holdout[date], -1, MONTH)
    )

Sales_Growth = 
    DIVIDE(
        [Total_Actual_Sales] - [Sales_Previous_Period],
        [Sales_Previous_Period],
        0
    ) * 100

// === Conditional Formatting ===

MAPE_Color = 
    SWITCH(TRUE(),
        [MAPE] < 10, "Green",
        [MAPE] < 20, "Yellow",
        "Red")
```

### Step 5: Create Visualizations

#### Example: Model Comparison Chart

1. **Insert** → **Clustered Bar Chart**
2. **Axis:** Model (from `flaml_vs_baseline_comparison.csv`)
3. **Values:** RMSE, MAE
4. **Format:**
   - Data labels: On
   - Colors: Custom (Blue for RMSE, Orange for MAE)
   - Title: "Model Performance Comparison - Holdout Set"

#### Example: Actual vs Predicted Time Series

1. **Insert** → **Line Chart**
2. **X-axis:** date
3. **Y-axis:** sales, predicted_sales
4. **Legend:** Field names
5. **Format:**
   - Line styles: Solid for actual, Dashed for predicted
   - Colors: Black for actual, Blue for predicted
   - Markers: On
   - Title: "Sales Forecast vs Actual (Holdout Period)"

#### Example: Performance Heatmap

1. **Insert** → **Matrix**
2. **Rows:** store_nbr
3. **Columns:** Metrics (MAE, MAPE, R²)
4. **Values:** Corresponding metric values
5. **Conditional Formatting:**
   - Background color by value
   - MAE/MAPE: Red (high) to Green (low)
   - R²: Green (high) to Red (low)

---

## 🎨 Design Best Practices

### Color Palette
```
Primary Brand Colors:
- Dark Blue: #1f3a93
- Light Blue: #4a90e2
- Orange (Accent): #ff7f0e
- Green (Positive): #2ca02c
- Red (Negative): #d62728
- Gold (Highlight): #ffd700
- Gray (Neutral): #7f7f7f
```

### Visual Hierarchy
1. **Most Important:** Top-left (KPIs)
2. **Supporting Details:** Center and right
3. **Filters:** Left sidebar or top
4. **Legends:** Bottom-right

### Interactivity
- **Enable cross-filtering** between visuals
- Add **bookmarks** for different views (e.g., "By Store", "By Family")
- Use **drill-through pages** for detailed analysis
- Add **tooltips** with additional context

---

## 📊 Key Metrics to Track

### Model Performance Metrics
| Metric | Description | Ideal Value | Calculation |
|--------|-------------|-------------|-------------|
| **RMSE** | Root Mean Squared Error | Lower is better | √(Σ(actual - predicted)² / n) |
| **MAE** | Mean Absolute Error | Lower is better | Σ\|actual - predicted\| / n |
| **MAPE** | Mean Absolute Percentage Error | <10% excellent, <20% good | Σ(\|actual - predicted\| / actual) / n × 100 |
| **R²** | Coefficient of Determination | Closer to 1.0 | 1 - (SSres / SStot) |
| **sMAPE** | Symmetric MAPE | <20% good | More robust to zero values |

### Business Metrics
- **Sales Volume:** Total units/revenue
- **Sales Growth:** Period-over-period change
- **Forecast Accuracy:** % predictions within ±10%
- **Forecast Bias:** Systematic over/under-forecasting
- **Store Performance:** Store-level accuracy rankings
- **Family Performance:** Product category accuracy rankings

---

## 🔍 Advanced Features

### 1. What-If Parameters
Create scenarios to explore forecast sensitivity:
- **Parameter:** Promotion intensity (0-100%)
- **Measure:** Forecasted sales impact
- **Visual:** Slider to adjust and see impact

### 2. Python/R Visuals (Optional)
If Python is enabled in Power BI:
```python
# Example: Advanced residual plot
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(10, 6))
plt.scatter(dataset['predicted_sales'], dataset['Residual'], alpha=0.5)
plt.axhline(y=0, color='r', linestyle='--')
plt.xlabel('Predicted Sales')
plt.ylabel('Residuals')
plt.title('Residual Plot')
plt.show()
```

### 3. Drill-Through Pages
Create detail pages for:
- **Store Detail:** Click on any store to see full breakdown
- **Family Detail:** Click on any family to see trends
- **Date Detail:** Click on any date to see hourly/daily breakdown

### 4. Mobile Layout
- Design a mobile-optimized view
- Prioritize top 3-4 KPIs
- Use vertical scrolling

---

## 📦 Publishing and Sharing

### Option 1: Power BI Service (Cloud)
1. **Publish to Workspace:**
   - File → Publish → Select Workspace
   - Sign in to Power BI Service

2. **Share Dashboard:**
   - Create a dashboard from report
   - Share with stakeholders (email)
   - Set permissions (view only / edit)

3. **Schedule Refresh:**
   - Configure data gateway if using local files
   - Set refresh schedule (daily/weekly)

### Option 2: Export Options
- **PDF:** File → Export to PDF (static report)
- **PowerPoint:** File → Export to PowerPoint
- **Excel:** Export data from visuals
- **Image:** Export visuals as PNG

---

## 🛠️ Troubleshooting

### Common Issues

**Issue 1: Date not recognized**
- Solution: In Power Query, ensure date column type is Date
- Format: YYYY-MM-DD

**Issue 2: Relationships not working**
- Solution: Check data types match (e.g., store_nbr as whole number in both tables)
- Use composite keys for complex relationships

**Issue 3: Measures returning blank**
- Solution: Verify filter context and table references
- Use CALCULATE() to override filters

**Issue 4: Performance is slow**
- Solution: 
  - Reduce data granularity (aggregate daily to weekly if needed)
  - Limit imported columns
  - Use DirectQuery for large datasets
  - Optimize DAX measures (avoid iterators in visuals)

---

## 📚 Additional Resources

### Power BI Learning
- [Power BI Documentation](https://docs.microsoft.com/power-bi/)
- [DAX Guide](https://dax.guide/)
- [Power BI Community](https://community.powerbi.com/)

### Dashboard Inspiration
- [Power BI Gallery](https://community.powerbi.com/t5/Data-Stories-Gallery/bd-p/DataStoriesGallery)
- [Retail Analytics Templates](https://appsource.microsoft.com/marketplace/apps?product=power-bi)

### Color Palettes
- [Coolors.co](https://coolors.co/) - Color scheme generator
- [Adobe Color](https://color.adobe.com/) - Color wheel

---

## 📝 Checklist for Dashboard Creation

- [ ] Import all necessary CSV files
- [ ] Verify data types and formats
- [ ] Create relationships between tables
- [ ] Add calculated columns (residuals, errors, dates)
- [ ] Create DAX measures (RMSE, MAE, R², etc.)
- [ ] Design Executive Summary dashboard
- [ ] Design Sales Analysis dashboard
- [ ] Design Model Performance dashboard
- [ ] Design Feature Importance dashboard
- [ ] Design Business Insights dashboard
- [ ] Apply consistent color scheme
- [ ] Add filters and slicers
- [ ] Enable cross-filtering
- [ ] Add titles and descriptions
- [ ] Test interactivity
- [ ] Optimize performance
- [ ] Create mobile view
- [ ] Publish to Power BI Service (if applicable)
- [ ] Share with stakeholders
- [ ] Document key insights

---

## 🎯 Next Steps

1. **Start with Executive Summary:** Focus on high-level KPIs first
2. **Iterate:** Get feedback from stakeholders
3. **Enhance:** Add more detailed views based on questions
4. **Automate:** Set up data refresh schedules
5. **Monitor:** Track which visuals are most used
6. **Update:** Refresh with new model predictions regularly

---

**Created for:** Store Sales Forecasting Project  
**Last Updated:** {{ current_date }}  
**Version:** 1.0  
**Contact:** [Your contact information]
