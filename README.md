# 🚗 **CarDekho Used Car Data Analysis — EDA Project (Python, Pandas)**

## 📌 **Project Overview**

This project performs an end-to-end exploratory data analysis (EDA) on the **CarDekho Used Car Dataset** to understand pricing patterns, brand performance, depreciation trends, and key factors influencing used-car prices.
Using Python (Pandas, NumPy), statistical analysis, and data visualization techniques, the project uncovers meaningful insights useful for pricing strategy, market analysis, and model-building.

---

## 🧰 **Technologies Used**

* **Python**
* **Pandas, NumPy**
* **Matplotlib, Seaborn**
* **Jupyter Notebook**
* **Kaggle CarDekho Dataset**

---

## 📂 **Project Workflow**

### **1️⃣ Importing & Understanding the Dataset**

* Loaded dataset from Kaggle/CSV.
* Explored basic structure: shape, columns, data types.
* Identified missing values, duplicates, and anomalies.

### **2️⃣ Data Cleaning & Preprocessing**

* Handled missing and inconsistent data.
* Treated outliers (price, km driven, engine power).
* Standardized categories (fuel type, seller type, transmission).
* Created new derived features:

  * `car_age`
  * `price_per_km`
  * `depreciation_rate`
  * `brand_demand_index`

### **3️⃣ Exploratory Data Analysis (EDA)**

Performed multi-level EDA to understand the dataset deeply:

#### ✔ **Statistical Summary**

* Descriptive statistics
* Distribution checks
* Skewness & kurtosis

#### ✔ **Univariate Analysis**

* Price distribution
* Brand frequency
* Fuel type count
* Transmission & owner category comparison

#### ✔ **Bivariate Analysis**

* Selling price vs car age
* Price vs km driven
* Brand vs average selling price
* Fuel type impact on pricing

#### ✔ **Multivariate Analysis**

* Correlation matrix
* Heatmap
* Interaction analysis between age, km driven, brand & engine power

---

## 🎯 **Key Insights**

* Certain brands exhibit **higher resale value** due to trust and reliability.
* Vehicle age and kilometers driven are **strong negative predictors** of price.
* Diesel and automatic cars tend to have **higher market value** in specific segments.
* Multi-owner cars show **significantly reduced resale price**.
* Hatchbacks dominate volume, while SUVs command **higher price brackets**.

---

## 🔍 **Business Impact**

* Helps companies improve **used-car pricing strategy**.
* Supports better **market segmentation** and **customer targeting**.
* Useful foundation for building **price prediction ML models**.
* Assists dealerships in understanding **depreciation trends** and **profitable models**.

---

## 📊 **Visualizations Included**

* Histogram, KDE plots
* Scatter plots
* Boxplots
* Pairplots
* Correlation heatmaps
* Brand-level comparison charts

---

## 🚀 **Future Improvements**

* Build a **machine learning model** for used-car price prediction.
* Deploy an interactive dashboard using **Streamlit / Power BI**.
* Add automated data cleaning scripts.

---

## 🙌 **Acknowledgements**

Dataset sourced from **Kaggle – CarDekho Used Cars Dataset**.
