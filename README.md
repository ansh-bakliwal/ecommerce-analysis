# 🛒 E-commerce Sales Analysis (2014–2017)

![Python](https://img.shields.io/badge/Python-3.x-blue) ![pandas](https://img.shields.io/badge/pandas-EDA-green) ![Excel](https://img.shields.io/badge/Excel-Dashboard-217346) ![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-9cf)

End-to-end sales analysis of a US e-commerce superstore across 4 years — 9,994 orders, $2.3M in revenue — with Python EDA and an interactive Excel KPI dashboard.

---

## 📌 Project Overview

This project analyzes 4 years of retail transaction data to uncover revenue trends, profit drivers, loss-making products, regional gaps, and customer behaviour — delivering actionable business recommendations backed by data.

---

## ❓ 10 Business Questions Answered

| # | Question | Key Finding |
|---|----------|-------------|
| 1 | Best category by sales & profit? | Technology leads — Furniture has only 2.5% margin |
| 2 | Monthly revenue trend? | Consistent YoY growth — Q4 spikes every year |
| 3 | Best & worst region? | West (14.9% margin) vs Central (7.9% margin) |
| 4 | Most valuable customer segment? | Consumer by volume — Home Office by order value |
| 5 | Most & least profitable sub-categories? | Labels (44.4%) vs Tables (-8.6%) |
| 6 | Top loss-making products? | Cubify 3D Printer lost $8,879 alone |
| 7 | Does discounting hurt profit? | Any discount above 30% results in average losses |
| 8 | Shipping mode preference? | 59.7% use Standard Class (5 days avg) |
| 9 | Best months for sales? | March and October peak every year |
| 10 | Best & worst states? | California 16.7% margin vs Texas -15.1% |

---

## 📊 Sample Charts

### Category Performance
![Category](charts/01_category_performance.png)

### Discount vs Profit
![Discount](charts/07_discount_profit.png)

### State-wise Sales
![States](charts/10_state_sales.png)

---

## 📋 Key Business Recommendations

| Priority | Finding | Recommendation |
|----------|---------|----------------|
| 🔴 High | Tables at -8.6% margin | Cap all discounts on Tables at 20% |
| 🔴 High | Texas & Ohio losing money | Immediate pricing review in these states |
| 🟡 Medium | Discounts above 30% always lose | Set company-wide 20% discount cap |
| 🟡 Medium | Furniture margin only 2.5% | Renegotiate supplier costs |
| 🟢 Opportunity | Home Office highest avg order value | Launch targeted upsell campaign |
| 🟢 Opportunity | Q4 peaks every year | Increase stock & marketing Oct–Nov |

---

## 🗂️ Project Structure

ecommerce-analysis/
│
├── data/
│   ├── superstore.csv            # Raw dataset
│   └── superstore_clean.csv      # Cleaned dataset (28 columns)
│
├── notebooks/
│   └── ecommerce_analysis.ipynb  # Full EDA notebook
│
├── charts/                       # 10 saved visualizations
│
├── superstore_dashboard.xlsx     # Interactive Excel KPI dashboard
│
└── README.md

---

## 🛠️ Tools & Libraries

- **Python 3** — core language
- **pandas** — data cleaning, feature engineering, aggregations
- **Matplotlib & Seaborn** — 10 business visualizations
- **Excel** — interactive KPI dashboard with pivot tables & slicers
- **Jupyter Notebook** — analysis environment

---

## 📁 Dataset

- **Source:** [Superstore Sales Dataset on Kaggle](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
- **Size:** 9,994 orders · $2.3M revenue · 4 years (2014–2017)

---

## 🚀 How to Run

1. Clone this repository
```bash
   git clone https://github.com/ansh-bakliwal/ecommerce-analysis.git
   cd ecommerce-analysis
```

2. Install dependencies
```bash
   pip install pandas numpy matplotlib seaborn jupyter
```

3. Launch Jupyter Notebook
```bash
   jupyter notebook
```

4. Open `notebooks/ecommerce_analysis.ipynb` and run all cells

5. Open `superstore_dashboard.xlsx` in Excel for the interactive dashboard

---

## 👤 Author

**Ansh Bakliwal**  
📧 anshbakliwal99@gmail.com  
🔗 [LinkedIn](https://linkedin.com/in/ansh-bakliwal)  
💻 [GitHub](https://github.com/ansh-bakliwal)

---
