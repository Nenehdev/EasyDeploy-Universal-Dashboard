# ⚡ EasyDeploy Universal Demand Forecasting Dashboard


An interactive, fully reusable demand forecasting dashboard built in Microsoft Power BI using real data processed through the **EasyDeploy AI** platform. The dashboard is designed to work for **any industry** — retail, restaurants, distribution, manufacturing — without rebuilding.

---

## 📸 Dashboard Preview

> Page 1 — Performance Overview | Page 2 — Deep Dive Analysis

---

## 🎯 About This Project

This dashboard connects directly to EasyDeploy's demand forecasting model output. It visualizes how accurately the model predicted demand, where it struggled, and lets users explore patterns by dimension, month and quarter. The template is built around a **Config sheet** that any client can fill in to relabel the entire dashboard for their industry in minutes.

**Built on EasyDeploy AI:** [easydeploy.ai](https://www.easydeploy.ai)

**Dataset reference:** [Demand Forecasting for Multi-Product Datasets](https://medium.com/@humzahmalik/demand-forecasting-for-multi-product-datasets-time-series-analysis-c501d432f553)

---

## 📊 Dashboard Pages

### Page 1 — Performance Overview
| Visual | Description |
|---|---|
| **3 KPI Cards** | Forecast Accuracy (%), MAPE (%), Over-Forecast Rate (%) |
| **Line Chart** | Actual vs Predicted demand across all 12 months |
| **Error Bar Chart** | Forecast error % by month — color coded green/orange/red |
| **Dimension_1 Slicer** | Filter all visuals by Store (or your primary dimension) |

### Page 2 — Deep Dive Analysis
| Visual | Description |
|---|---|
| **Select Dimension Slicer** | Toggle between Dimension_1 and Dimension_2 views |
| **Demand Breakdown Chart** | Total demand ranked by selected dimension |
| **Residual Error Heatmap** | Error by Dimension × Month — blue=under, white=perfect, red=over |

---

## 🔑 Key Findings

- EasyDeploy model achieved **92.37% forecast accuracy** across all stores and items
- **MAPE of 7.63%** — predictions are typically off by about 7.6 units per 100, well within industry standard
- **Over-Forecast Rate of 50.30%** — perfectly balanced model with no systematic bias
- **February and December** show the highest error rates — consistent with post-holiday and late-holiday demand challenges
- The residual heatmap reveals store and month-specific patterns that can be fed back into the next model training cycle

---

## 🌍 How to Use This Dashboard

### The Residual Error Heatmap (Main Visual)

The heatmap shows a grid where rows are your stores or items and columns are months January through December. Each cell color shows the prediction error:

- 🔵 **Blue** — model predicted less than actual (under-forecast)
- ⚪ **White** — model predicted almost perfectly
- 🔴 **Red** — model predicted more than actual (over-forecast)

**What to look for:**
- A row consistently red or blue — that store or item is systematically hard to predict
- A column consistently red or blue — that month is structurally difficult for the model
- A single dark cell — an isolated spike that may be explained by a promotion or event

### Interactive Features

| Action | Result |
|---|---|
| Click **Dimension_1** in Select Dimension slicer | Heatmap shows stores × months |
| Click **Dimension_2** in Select Dimension slicer | Heatmap switches to items × months |
| Click a store in the Store slicer | All visuals filter to that store only |
| Click the same tile again | Deselects and returns to full view |

---

## ⚙️ How a New Client Customizes This Dashboard

Any client can customize this dashboard for their industry in 6 steps — no rebuilding required.

**Step 1** — Open `EasyDeploy_Universal_Template_Fixed.xlsx`

**Step 2** — Go to the **Config** sheet

**Step 3** — Change the **Your_Value** column to match your business:

| Setting | Retail | Restaurant | Distributor |
|---|---|---|---|
| Dashboard_Title | My Retail Dashboard | My Restaurant Dashboard | My Distribution Dashboard |
| Dimension_1_Label | Store | Location | Region |
| Dimension_2_Label | Item | Menu Category | SKU |
| Actual_Label | Units Sold | Covers Served | Units Shipped |
| Predicted_Label | Predicted Units | Predicted Covers | Predicted Shipments |
| Industry | Retail | Restaurant | Distribution |
| Company_Name | Your Company | Your Restaurant | Your Company |

**Step 4** — Save the Excel file

**Step 5** — In Power BI click **Home → Refresh**

**Step 6** — Every label, title and slicer updates automatically

---

## ❓ Quick Reference

| Question | What to do |
|---|---|
| How is the model performing overall? | Look at the 3 KPI cards on Page 1 |
| Which month had the worst forecasting? | Look for the tallest red bar on the Error chart |
| Which store is hardest to predict? | Page 2 → look for the darkest row in the heatmap |
| Which item drives the most demand? | Page 2 → Select Dimension_2 → look at the longest bar |
| How did store_3 perform in February? | Page 2 → click store_3 in slicer → find February column in heatmap |
| Reset everything back to default | Click any selected slicer tile to deselect it |

---

## 🗂️ Files in This Repository

| File | Description |
|---|---|
| `EasyDeploy_Universal_Dashboard.pbix` | Main Power BI dashboard file |
| `EasyDeploy_Universal_Template_Fixed.xlsx` | Excel data file with Config sheet |
| `README.md` | This file |

---

## 🛠️ Tools Used

- **Microsoft Power BI Desktop** — Dashboard design and visualization
- **Python (pandas, openpyxl)** — Data cleaning, aggregation and Excel generation
- **EasyDeploy AI** — Regression model training and prediction generation
- **Microsoft Excel** — Data staging and Config sheet for client customization
- **DAX Measures** — Dynamic labels that update from the Config sheet

---

## 📂 Data Sources

| File | Description |
|---|---|
| `demand_train_sampled.csv` | Training data used to build the EasyDeploy model |
| `demand_test_with_actuals.csv` | Test dataset with real demand values |
| `inventory_demand_predictions.csv` | Predictions returned by EasyDeploy platform |

All data processed using Python. Final dataset contains 6,000 rows aggregated to one row per Store + Item + Month. Structure follows EasyDeploy's **one prediction column per row** regression output format exactly.

---

## 🚀 How to Open the Dashboard

1. Download **Power BI Desktop** free from [microsoft.com](https://www.microsoft.com/en-us/power-platform/products/power-bi/desktop)
2. Download `EasyDeploy_Universal_Dashboard.pbix` from this repository
3. Open it in Power BI Desktop
4. All data is pre-loaded — no additional setup needed
5. Use the slicers and Select Dimension parameter to explore interactively

---

## 🔗 EasyDeploy Platform

This dashboard was built to showcase output from the EasyDeploy AI platform.
Learn more at [easydeploy.ai](https://www.easydeploy.ai)
