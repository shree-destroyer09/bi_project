# Data Analytics – Internship Project 1: Superstore Sales Dashboard

## 📊 Project Overview
This project demonstrates a complete data analytics workflow using the **Global Superstore Dataset (2014-2017)**. 
We created an interactive Power BI dashboard and Python-based analysis to uncover sales performance, profit trends, 
and customer segmentation insights.

---

## 🎯 Key Metrics & KPIs

| Metric | Value |
|--------|-------|
| **Total Revenue** | $2,297,200.86 |
| **Total Profit** | $286,397.02 |
| **Profit Margin** | 12.47% |
| **Total Orders** | 5,009 |
| **Average Order Value** | $229.86 |
| **Unique Customers** | 793 |

---

## 📈 Dashboard Visualizations

### 1. Sales by Region
**Key Insight:** West region dominates with $725,457.82 in sales, followed by East region at $678,781.24.
- See `assets/01_sales_by_region.html` for interactive chart

### 2. Sales Distribution by Category
**Key Insight:** Technology leads with 36.4% of total sales ($836,154), followed by Furniture and Office Supplies.
- See `assets/02_sales_by_category.html` for interactive chart

### 3. Top 10 Products by Sales
**Key Insight:** Canon imageCLASS 2200 Advanced Copier is the top-selling product with $61,599.82 in sales.
- See `assets/03_top_products.html` for interactive chart

### 4. Profit by Region
**Key Insight:** West region also leads in profitability with $91,636.45 profit, but all regions are profitable.
- See `assets/04_profit_by_region.html` for interactive chart

### 5. Monthly Sales & Profit Trends
**Key Insight:** Clear seasonal patterns visible with peaks in November-December (holiday season) and September.
- See `assets/05_monthly_trend.html` for interactive chart

### 6. Sales & Profit by Customer Segment
**Key Insight:** Consumer segment drives 60% of sales but Home Office has the highest profit margin (14.03%).
- See `assets/06_segment_analysis.html` for interactive chart

### 7. Top 10 States by Sales
**Key Insight:** California leads with $458,505.70 in sales, followed by Texas and New York.
- See `assets/07_top_states.html` for interactive chart

---

## 📁 Project Structure

```
internship/1/
├── Data/
│   ├── Sample - Superstore.csv           # Original dataset (2.2 MB, 9,994 rows)
│   ├── Superstore_Cleaned.csv            # Cleaned dataset for Power BI
│   ├── Dashboard_Analysis.ipynb          # Python analysis notebook
│   └── global-superstore-dataset-data-exploration.ipynb
│
├── PowerBI_Reports/
│   └── 1.pbix                            # Power BI dashboard file
│
├── Documentation/
│   ├── project_notes.md
│   └── insights.md
│
├── assets/                               # Exported visualizations (HTML)
│   ├── 01_sales_by_region.html
│   ├── 02_sales_by_category.html
│   ├── 03_top_products.html
│   ├── 04_profit_by_region.html
│   ├── 05_monthly_trend.html
│   ├── 06_segment_analysis.html
│   └── 07_top_states.html
│
├── README.md                             # This file
├── GETTING_STARTED.md
├── Export_Visuals_and_Push.ipynb
└── .git/
```

---

## 🛠️ Technology Stack

- **Data Analysis:** Python (Pandas, NumPy)
- **Visualization:** Plotly, Matplotlib, Seaborn, Power BI
- **Dataset Source:** Kaggle - Global Superstore Dataset
- **Version Control:** Git & GitHub

---

## 📊 Dataset Overview

| Property | Value |
|----------|-------|
| **Records** | 9,994 transactions |
| **Columns** | 21 features |
| **Date Range** | Jan 2014 - Dec 2017 |
| **Regions** | 4 (West, East, Central, South) |
| **Categories** | 3 (Furniture, Office Supplies, Technology) |
| **Sub-Categories** | 17 |
| **Unique Products** | 1,850 |
| **Customers** | 793 unique customers |
| **Segments** | 3 (Consumer, Corporate, Home Office) |

---

## 📝 Key Insights

### Sales Performance
- **West region** is the sales leader with $725K revenue
- **Technology products** generate the highest revenue (36.4%)
- **Canon printers & copiers** are top-performing products

### Profit Analysis
- **Overall profit margin:** 12.47%
- **Home Office segment:** Highest profit margin (14.03%)
- **Consumer segment:** Largest revenue driver (60% of sales)

### Geographic Insights
- **Top 5 states:** California, Texas, New York, Pennsylvania, Washington
- **Strong markets:** West and East coasts show highest concentration

### Seasonal Patterns
- **Peak season:** November-December (holiday shopping)
- **Second peak:** September
- **Consistent growth:** Year-over-year revenue increase

---

## 🚀 How to Use

### View the Dashboard Locally
1. Open `PowerBI_Reports/1.pbix` in Power BI Desktop
2. Interact with slicers: Region, Category, Segment, Year
3. Hover over charts for detailed information

### Run the Analysis
```bash
jupyter notebook Data/Dashboard_Analysis.ipynb
```

### View Interactive Visualizations
Open any HTML file in the `assets/` folder with your web browser to interact with the charts:
```bash
# Example: Open first visualization
start assets/01_sales_by_region.html
```

### Recreate All Visuals
```bash
jupyter notebook Export_Visuals_and_Push.ipynb
```

---

## 🎓 Learning Outcomes

✅ Data cleaning & transformation with Pandas  
✅ Creating interactive visualizations with Plotly  
✅ Building Power BI dashboards with filters & slicers  
✅ Exploratory data analysis (EDA) techniques  
✅ Business insight extraction from data  
✅ Git workflow & GitHub collaboration  

---

## 📌 Next Steps

- Add predictive models (forecasting, clustering)
- Create drill-down capabilities in Power BI
- Automate dashboard refresh with Power BI Gateway
- Deploy as Power BI Service app for team access

---

## 👤 Author
**Name:** Kalakrit  
**Project Date:** May 2026  
**Internship:** Data Analytics Program  

---

## 📄 License
This project is for educational purposes.

---

**Last Updated:** May 30, 2026
