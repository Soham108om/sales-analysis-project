# 📊 Retail Sales Performance Analysis

## 📌 Project Overview

This project focuses on analyzing retail sales data to extract meaningful business insights. The objective is to understand sales distribution across regions, product categories, and time, enabling data-driven decision-making.

---

## 🎯 Objective

* Identify top-performing regions
* Analyze product category contributions
* Discover best-selling products
* Understand monthly sales trends

---

## 📂 Dataset

* **Dataset Name:** Superstore Sales Dataset
* **Source:** Kaggle
* Contains transactional data including:

  * Order Date
  * Region
  * Category
  * Product Name
  * Sales

---

## 🛠️ Tools & Technologies

* Python
* Pandas
* Matplotlib

---

## 🧹 Data Cleaning

* Converted date columns (`Order Date`, `Ship Date`) to datetime format
* Checked for missing values:

  * Found **11 missing values in Postal Code**
* Since Postal Code was not critical for analysis:

  * Missing values were **filled with 0**
* Removed duplicate records (if any)

---

## 🔍 Exploratory Data Analysis (EDA)

### 📊 1. Sales by Region

* Aggregated total sales across regions
* Identified high-performing markets

### 📊 2. Sales by Category

* Compared revenue contribution across product categories

### 📊 3. Top 10 Products

* Identified highest revenue-generating products

### 📊 4. Monthly Sales Trend

* Analyzed sales variation across months to detect patterns

---

## 💡 Key Insights

* The **West region** generates the highest sales, indicating strong market demand
* **Technology and Office Supplies** contribute significantly to total revenue
* A small number of products account for a large portion of total sales (**Pareto Principle**)
* Sales show **monthly fluctuations**, suggesting possible seasonal trends

---

## 📊 Business Impact

* Helps businesses focus on high-performing regions for expansion
* Supports inventory planning based on top-selling products
* Enables better forecasting through trend analysis
* Assists in strategic decision-making using data insights

---

## 📸 Visualizations

![
    
](<images/MONTHLY SALES TREND.png>)


![
    
](<images/Sales by Region.png>)


![
    
](<images/Sles by Category.png>)

![
    
](<images/TOP 10 PRODUCTS.png>)


## 📁 Project Structure

```
sales-analysis-project/
│
├── data/
│   └── train.csv
│
├── notebook/
│   └── analysis.ipynb
│
├── images/
│   ├── region_sales.png
│   ├── category_sales.png
│   ├── top_products.png
│   └── monthly_trend.png
│
├── README.md
└── requirements.txt
```

---

## ⚙️ How to Run the Project

1. Clone the repository:

```
git clone https://github.com/Soham108om/sales-analysis-project.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
jupyter notebook
```

---

## 🚀 Future Improvements

* Add profit analysis (if dataset available)
* Build interactive dashboard using Power BI / Tableau
* Implement predictive analysis for sales forecasting

---

## 🙌 Conclusion

This project demonstrates fundamental data analysis skills including data cleaning, exploratory analysis, and visualization. It highlights the importance of transforming raw data into actionable business insights.

---
