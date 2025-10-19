# Power BI Dashboard - Quick Start Checklist

## ⚡ 15-Minute Quick Start

Follow these steps to create your first dashboard in 15 minutes.

---

## ✅ Prerequisites
- [ ] Power BI Desktop installed ([Download here](https://powerbi.microsoft.com/desktop/))
- [ ] Project data files available in `reports/tables/`

---

## 📥 Step 1: Import Core Data (5 minutes)

### Import These 3 Essential Files:

1. **`flaml_predictions_holdout.csv`** ⭐ **MAIN DATA**
   - Contains: Actual vs Predicted sales with errors (already calculated!)
   - **Power BI:** Get Data → Text/CSV → Select file
   - **Transform:** 
     - Ensure `date` is Date type
     - Ensure `sales`, `predicted_sales`, `absolute_error`, `percentage_error` are Decimal Number
     - Ensure `store_nbr`, `family` are Text

2. **`flaml_performance_by_store.csv`**
   - Contains: Store-level performance metrics
   - **Power BI:** Get Data → Text/CSV
   - **Transform:** `store_nbr` as Text, all metrics as Decimal Number

3. **`flaml_performance_by_family.csv`** 
   - Contains: Product family performance metrics
   - **Power BI:** Get Data → Text/CSV
   - **Transform:** `family` as Text, all metrics as Decimal Number

> **Note:** Skip `flaml_vs_baseline_comparison.csv` for quick start - it has missing manual baseline data

---

## 🔢 Step 2: Create Time Intelligence Columns (2 minutes)

✅ **Good news:** Error metrics (`absolute_error`, `percentage_error`, `residual`) already exist in the CSV!

Only add these **time intelligence** columns in **`flaml_predictions_holdout`** table:

```DAX
Year = YEAR([date])

Month = FORMAT([date], "YYYY-MM")

MonthName = FORMAT([date], "MMM")

Quarter = "Q" & QUARTER([date])

DayOfWeek = FORMAT([date], "ddd")
```

**How to add:**
1. Click on `flaml_predictions_holdout` table in Data view
2. Click "New Column" in ribbon
3. Paste formula, press Enter
4. Repeat for each column

---

## 📊 Step 3: Create Essential Measures (3 minutes)

**How to create measures:**
1. Go to **Report View** (not Data view)
2. In **Fields pane** on right, click on `flaml_predictions_holdout` table name
3. Right-click → **New Measure**
4. Paste each formula below, press Enter
5. Repeat for each measure

**Fixed DAX Measures:**

```DAX
RMSE = SQRT(AVERAGEX(flaml_predictions_holdout, flaml_predictions_holdout[absolute_error] * flaml_predictions_holdout[absolute_error]))

MAE = AVERAGE(flaml_predictions_holdout[absolute_error])

MAPE = AVERAGE(flaml_predictions_holdout[percentage_error])

Total_Actual_Sales = SUM(flaml_predictions_holdout[sales])

Total_Predicted_Sales = SUM(flaml_predictions_holdout[predicted_sales])

Accuracy_Pct = 1 - [MAPE] / 100
```

> ✅ **Note:** The RMSE formula above works correctly with AVERAGEX. Avoid using `^2` operator as it causes errors.
> 
> 📊 **Formatting Tip:** `Accuracy_Pct` returns decimal (e.g., 0.85) - format as **Percentage** in Power BI to show 85%

---

## 🎨 Step 4: Build Your First Dashboard (4 minutes)

### Create 4 Essential Visuals:

#### 1. **KPI Cards** (Top row)
- Insert → Card (repeat 5 times)
- Drag these measures:
  - Card 1: `Total_Actual_Sales` (format as currency)
  - Card 2: `RMSE` (format to 1 decimal)
  - Card 3: `MAE` (format to 1 decimal)
  - Card 4: `MAPE` (format as %, 1 decimal)
  - Card 5: `Accuracy_Pct` (format as %, 1 decimal)
- Format: Large font, add titles

#### 2. **Time Series Chart**
- Insert → Line Chart
- X-axis: `date`
- Y-axis: `sales`, `predicted_sales`
- Legend: Automatic
- Format: Title "Actual vs Predicted Sales"

#### 3. **Error Distribution**
**Method 1: True Histogram** (Recommended)
- Insert → **More Visuals** → Search "Histogram" → Select **Histogram Chart**
- **Values:** `absolute_error`
- **Frequency:** Leave empty (auto-counts)
- Bins adjust automatically

**Method 2: Column Chart with Power Query Binning** (Simpler alternative)
- **Skip manual DAX column creation** - use Power BI's built-in binning:
- Insert → **Column Chart**
- **X-axis:** Drag `absolute_error`
- **Y-axis:** Drag `absolute_error` again (shows "Count of absolute_error")
- **Right-click** `absolute_error` field in X-axis → **New Group**
- **Group Type:** Bin → **Bin Size:** 10 → **OK**
- Format: Title "Prediction Error Distribution"

**Method 3: Quick Alternative - Range Slicer as Chart**
- Insert → **Slicer** → **Between** style
- Field: `absolute_error`
- This shows distribution visually without complex DAX

> 💡 **Tip:** Power BI's "New Group" feature automatically creates bins without DAX errors!

#### 4. **Top/Bottom Stores**
- Insert → Clustered Bar Chart
- Axis: `store_nbr` (from `flaml_performance_by_store`)
- Values: `MAE`
- Filters: Top 10 stores (lowest MAE)
- Format: Horizontal bars, title "Best Performing Stores"
- Sort: MAE ascending

---

## 🎯 Step 5: Add Interactivity (2 minutes)

1. **Add Date Slicer:**
   - Insert → Slicer
   - Field: `date`
   - Format: Between (range slider)

2. **Add Store Filter:**
   - Insert → Slicer
   - Field: `store_nbr`
   - Format: Dropdown or List

3. **Enable Cross-Filtering:**
   - Already enabled by default
   - Click on any visual to filter others

---

## 💾 Step 6: Save and Share

- **File** → **Save As** → `Store_Sales_Dashboard.pbix`
- **Publish** (optional):
  - File → Publish → Sign in to Power BI Service
  - Select workspace → Publish

---

## 🎓 Next Steps

Once comfortable with the basics, enhance your dashboard:

- [ ] Add more visuals from the full guide
- [ ] Create additional pages for different views
- [ ] Apply custom color themes
- [ ] Add tooltips with additional context
- [ ] Create drill-through pages
- [ ] Schedule data refresh (Power BI Service)

---

## 🆘 Troubleshooting

| Problem | Solution |
|---------|----------|
| **"Column already exists" error** | ✅ Skip - error metrics already in CSV! Use existing columns |
| **"New Measure" option missing** | Must be in **Report View** (not Data view). Right-click table name in Fields pane |
| **RMSE "AVERAGE parameter" error** | Use `AVERAGEX` formula provided above, not simple `AVERAGE` |
| **Error_Bin "cannot be determined" error** | Use full table reference: `flaml_predictions_holdout[absolute_error]` |
| **Date not recognized** | In Power Query: Right-click column → Change Type → Date |
| **Measures show (Blank)** | Check filter context - ensure tables are related |
| **Chart shows wrong data** | Verify field placement in visual (X-axis vs Values) |
| **Performance is slow** | Reduce data volume or use aggregations |
| **Model comparison shows empty** | ✅ Normal - manual baseline missing. Focus on FLAML metrics |

---

## 📚 Resources

- **Full Guide:** See `PowerBI_Dashboard_Guide.md`
- **DAX Reference:** See `DAX_Measures_Reference.txt`
- **Power BI Docs:** https://docs.microsoft.com/power-bi/
- **DAX Guide:** https://dax.guide/

---

## ✨ Pro Tips

1. **Name Your Measures Clearly:** Use prefixes like `Total_`, `Avg_`, `Pct_`
2. **Use Folders:** Organize measures into display folders
3. **Format Numbers:** Right-click measure → Format → Set decimal places
4. **Test Incrementally:** Add one visual at a time
5. **Save Often:** Ctrl+S frequently

---

**Time Investment:** 15-20 minutes  
**Result:** Functional dashboard with key metrics  
**Next:** Explore advanced features in main guide
