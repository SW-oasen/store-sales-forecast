# Store Sales Forecast - Power BI Dashboard Report

## � Access the Power BI Dashboard

**📁 Power BI File Location**: `dashboards/store-sales-forecast.pbix` (100.20 MB)

> **⚠️ GitHub File Size Note**: The Power BI file exceeds GitHub's 100MB limit and is not included in this repository. However, you can access the complete dashboard analysis through:
> 
> - **📸 Dashboard Screenshots**: Available in `dashboards/guide/` (report_1.png through report_6.png)
> - **📋 Comprehensive Analysis**: Complete written analysis below covers all insights from the dashboard
> - **📁 Request Access**: Contact the repository owner for the complete .pbix file
> - **🔄 Reproducible**: All dashboard data is generated from the notebooks in this repository

## �📊 Executive Summary

This Power BI dashboard analyzes FLAML AutoML model performance for store sales forecasting across **54 stores** and **33 product families**. The analysis covers **$48.03M in total actual sales** with comprehensive performance metrics and business insights.

## 📈 Dashboard Pages Overview

### Page 1: Executive Overview
**Key Performance Metrics:**
- **Total Actual Sales**: $48.03M
- **RMSE**: 237.8 (Root Mean Square Error)
- **MAE**: $69.17 (Mean Absolute Error)
- **MAPE**: $55.48 (Mean Absolute Percentage Error)
- **Accuracy**: 44.5%

**Visualizations:**
- Daily actual vs. predicted sales trend (June-July period)
- Prediction error distribution histogram (majority of errors < 2K)
- Best performing stores ranking (Store 44 leads with MAE 133, followed by stores 47, 45, 46, 48)

### Page 2: Sales Analysis
**Store Performance Analysis:**
- **Top 10 Stores by Sales**: Store 44 leads ($2.5M), followed by stores 45, 47, 3, 49, 46, 48, 51, 52, 8
- **Bottom 10 Stores**: Stores 12, 15, 22, 13, 30, 10, 16, 35, 26, 32 (all under $0.4M)
- **Product Family Rankings**: GROCERY I dominates ($14.8M), BEVERAGES ($10.7M), PRODUCE ($7.4M), CLEANING ($4.0M), DAIRY ($2.7M)
- **Sales Distribution**: Right-skewed distribution showing most transactions in lower value ranges

### Page 3: Sales Prediction
**Time Series Analysis:**
- **Daily Predictions**: Close alignment between predicted (blue) and actual (orange) sales over 35-day period
- **Weekly Patterns**: Sunday shows peak sales (~9M), with Friday being lowest (~6M)
- **Model Tracking**: Consistent performance with occasional divergence during peak periods
- **Date Range**: Analysis covers January 2013 to August 2017

### Page 4: Sales Promotion
**Promotional Impact Analysis:**
- **Family-Level Promotion Effects**: GROCERY I shows highest promotional impact, BEVERAGES moderate impact
- **Promotion Intensity**: High (50+), Medium (11-50), Low (1-10), No Promotion categories
- **Correlation Analysis**: Strong positive correlation between promotion levels and sales across families
- **Interactive Filters**: Date selector, store selector, and comprehensive product family selector (33 categories from AUTOMOTIVE to GROCERY II)

### Page 5: Model Performance Evaluation and Diagnostics
**Feature Importance Analysis:**
- **Top Features**: roll7_mean (highest importance), lag_7, lag_14, lag_1, lag_28, store_nbr_2
- **Feature Categories**: Rolling Averages (61.3%), Lag Features (34.7%), Store/Temporal/Product Features (small percentages)
- **FLAML vs Manual**: Comparison showing FLAML's automated feature selection effectiveness
- **Feature Hierarchy**: Detailed treemap showing relative importance of different feature types

### Page 6: Business Insights
**Performance Benchmarking:**
- **Best Performing Stores** (Lowest MAE): Store 26 ($31.29), Store 10 ($29.38), Store 35 ($29.10)
- **Worst Performing Stores** (Highest MAE): Store 44 ($132.99), Store 47 ($119.17), Store 45 ($116.05)
- **Temporal Trends**: MAE fluctuations over time with notable peaks and valleys
- **Category Performance Table**: Complete breakdown of 33 product families with Total Sales, MAE, and R² values (PRODUCE leads in sales but has high MAE of 199.49)

## 🎯 Key Business Findings

### **Model Performance Assessment**
- **Overall Accuracy**: 44.5% accuracy rate with MAE of $69.17 indicates reasonable forecasting performance
- **Store Variation**: Significant performance differences across stores (MAE range: $29-$133)
- **Volume Impact**: Higher-volume stores (like Store 44 at $2.5M sales) show different error patterns than low-volume stores
- **Temporal Stability**: Model maintains consistent prediction accuracy over time periods

### **Operational Insights**
- **Top Revenue Drivers**: Store 44 generates $2.5M+ in sales, significantly outperforming others
- **Category Dominance**: GROCERY I accounts for $14.8M (31% of total sales), making it critical for accurate forecasting
- **Promotional Effectiveness**: Clear positive correlation between promotion intensity and sales uplift across product families
- **Seasonal Patterns**: Weekly cycles show Sunday peak sales and Friday lows, enabling optimized staffing/inventory

## � Strategic Recommendations

### **Immediate Actions (0-30 days)**
1. **Focus on High-Error Stores**: Investigate operational factors at Store 44 (MAE $132.99) despite high sales volume
2. **Optimize GROCERY I Forecasting**: As the largest category ($14.8M), small improvements yield significant impact
3. **Leverage Promotional Insights**: Use correlation data to optimize promotion timing and intensity
4. **Weekend Staffing**: Adjust resources for Sunday peak sales patterns

### **Medium-term Improvements (1-3 months)**
1. **Store Clustering**: Group stores by similar characteristics for specialized forecasting models
2. **Category-Specific Models**: Develop targeted approaches for high-variance categories like PRODUCE (MAE 199.49)
3. **Feature Engineering**: Expand rolling averages (currently 61.3% of importance) with additional temporal patterns
4. **Promotional Planning**: Integrate promotion calendar with forecasting system for better accuracy

### **Long-term Strategic Initiatives (3-12 months)**
1. **Real-time Forecasting**: Implement dynamic updates based on current sales trends
2. **External Data Integration**: Add weather, economic indicators, and competitor data
3. **Automated Inventory Management**: Connect forecasts directly to ordering systems
4. **Performance Incentives**: Tie store manager KPIs to forecast accuracy improvements

## 📊 Technical Model Insights

### **Feature Engineering Success**
- **Rolling Averages Dominance**: 61.3% of model importance comes from rolling average features (roll7_mean is top feature)
- **Lag Feature Importance**: 34.7% importance from historical sales patterns (lag_7, lag_14 are key features)
- **FLAML Effectiveness**: Automated feature selection outperforms manual feature engineering in most cases
- **Temporal Dependencies**: Strong reliance on 7-day and 14-day historical patterns

### **Model Validation Results**
- **Prediction-Actual Alignment**: Close tracking between predicted and actual sales in time series analysis
- **Error Distribution**: Majority of prediction errors concentrated in 0-2K range, indicating good model calibration
- **Store-Specific Performance**: Model effectiveness varies significantly by store characteristics and volume
- **Category Challenges**: PRODUCE (MAE 199.49) and CLEANING (MAE 239.15) present forecasting difficulties

### **Data Quality Observations**
- **Sales Volume Range**: Extreme variation from $95K (smallest store) to $14M+ (largest category)
- **Promotional Coverage**: Comprehensive promotion tracking across 33 product families
- **Temporal Coverage**: 4+ years of historical data (2013-2017) provides robust training foundation
- **Store Network**: 54 stores provide sufficient scale for meaningful statistical analysis

## 🎯 Stakeholder Action Items

### **For Executives**
- **Investment Priority**: Focus ML improvement budget on GROCERY I and BEVERAGES (highest revenue impact)
- **Store Portfolio**: Investigate why high-sales Store 44 has high prediction errors ($132.99 MAE)
- **Performance Benchmarking**: Use Store 26 (lowest MAE $31.29) as best practice model for other locations
- **ROI Validation**: 44.5% accuracy with $48M sales volume demonstrates strong business case for ML investment

### **For Store Managers**
- **Inventory Planning**: Use Sunday peak patterns for weekend stock preparation
- **Promotional Strategy**: Leverage promotion-sales correlation data for campaign planning
- **Performance Improvement**: Stores 12, 15, 22 need operational review for low sales volumes
- **Category Focus**: Prioritize GROCERY I accuracy given its $14.8M revenue contribution

### **For Data Science Team**
- **Model Enhancement**: Investigate why PRODUCE category has highest MAE (199.49) despite high R² (0.98)
- **Feature Engineering**: Expand rolling average features given their 61.3% model importance
- **Store Clustering**: Develop store-specific models based on volume and performance patterns
- **External Data**: Integrate promotion calendar and seasonal factors to improve prediction accuracy

## � Performance Benchmarks & Targets

### **Current Performance Metrics**
- **Overall MAE**: $69.17 across all stores and categories
- **Best Store Performance**: Store 26 with MAE $31.29 (target benchmark)
- **Worst Store Performance**: Store 44 with MAE $132.99 (needs improvement)
- **Category Performance Range**: MAE from $4.17 (MAGAZINES) to $473.38 (GROCERY I)

### **Business Impact Assessment**
- **Revenue Coverage**: $48.03M total sales with 44.5% prediction accuracy
- **Store Performance Distribution**: 20% of stores (top performers) have MAE under $50
- **Category Concentration**: Top 5 categories account for 75%+ of total sales volume
- **Temporal Consistency**: Model maintains stable performance across 4+ year period

### **Improvement Opportunities**
- **High-Volume/High-Error**: Store 44 represents biggest improvement opportunity ($2.5M sales, $132.99 MAE)
- **Category Focus**: GROCERY I improvements could reduce overall MAE significantly
- **Feature Expansion**: Rolling averages show 61.3% importance, suggesting more temporal features could help
- **Promotional Integration**: Strong correlation data indicates promotion-aware models could improve accuracy

## � Critical Success Factors

### **Model Strengths**
- **Temporal Pattern Recognition**: Strong performance in capturing weekly seasonality (Sunday peaks, Friday lows)
- **Feature Automation**: FLAML successfully identified rolling averages and lag features as most important
- **Scale Handling**: Effective across diverse store sizes (from $95K to $2.5M+ annual sales)
- **Category Breadth**: Handles 33 different product families with varying characteristics

### **Areas for Enhancement**
- **High-Volume Store Accuracy**: Address prediction challenges at top revenue generators like Store 44
- **Fresh Category Forecasting**: Improve PRODUCE and perishable category predictions (current MAE 199.49)
- **Promotional Integration**: Better incorporate promotion effects into base forecasting models
- **Store-Specific Adaptation**: Develop customized models for different store archetypes

### **Business Value Delivered**
- **Inventory Optimization**: MAE of $69.17 enables effective stock level planning
- **Resource Allocation**: Clear store performance rankings guide operational focus
- **Promotional Planning**: Correlation analysis supports evidence-based campaign decisions
- **Predictable Operations**: Weekly pattern recognition enables optimized staffing and logistics

---

## � Dashboard Summary Table

| Page | Focus | Key Insight | Action Required |
|------|-------|-------------|----------------|
| 1. Executive Overview | Overall Performance | MAE $69.17, 44.5% accuracy | Monitor trending and set improvement targets |
| 2. Sales Analysis | Store & Category Rankings | Store 44 leads sales ($2.5M), GROCERY I dominates | Focus optimization on high-impact areas |
| 3. Sales Prediction | Time Series Accuracy | Strong daily/weekly pattern recognition | Leverage patterns for operational planning |
| 4. Sales Promotion | Promotional Effectiveness | Clear promotion-sales correlation | Integrate promotion planning with forecasting |
| 5. Model Diagnostics | Feature Importance | Rolling averages (61.3%) + lags (34.7%) drive model | Expand temporal feature engineering |
| 6. Business Insights | Performance Benchmarking | Store 26 (best MAE $31.29) vs Store 44 (worst $132.99) | Investigate performance drivers and replicate best practices |

**Dashboard Files**: `report_1.png` through `report_6.png` in `/guide` folder  
**Analysis Period**: 2013-2017 (4+ years of historical data)  
**Model Technology**: FLAML AutoML with automated feature selection  
**Business Impact**: $48.03M sales forecasting with actionable insights for 54 stores

