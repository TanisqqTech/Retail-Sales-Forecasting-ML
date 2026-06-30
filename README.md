# 📈 Sales Forecasting using Linear Regression

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter)

> **An end-to-end Machine Learning project that predicts retail sales using historical data, feature engineering, exploratory data analysis (EDA), and Linear Regression.**

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Project Preview](#-project-preview)
- [Technologies Used](#️-technologies-used)
- [Dataset Information](#-dataset-information)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis](#-exploratory-data-analysis-eda)
- [Machine Learning Pipeline](#-machine-learning-pipeline)
- [Model Performance](#-model-performance)
- [Skills Demonstrated](#-skills-demonstrated)
- [Key Business Insights](#-key-business-insights)
- [Project Structure](#-project-structure)
- [How to Run](#️-how-to-run)
- [Future Improvements](#-future-improvements)
- [Conclusion](#-conclusion)
- [About the Author](#-about-the-author)

## 📌 Project Overview

Sales forecasting plays a crucial role in retail by helping businesses optimize inventory, improve demand planning, and make informed business decisions.

In this project, I developed a **Linear Regression** model to predict daily retail sales using historical sales records, promotional activities, store information, oil prices, and holiday events. The project follows a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), feature engineering, model training, and performance evaluation.

Beyond predictive modeling, the project focuses on extracting meaningful business insights through visualizations, making it a comprehensive demonstration of both **Data Analysis** and **Machine Learning** skills.

## 🎯 Project Objectives

- Predict daily retail sales using Linear Regression.
- Analyze historical sales trends and seasonality.
- Study the impact of promotions on sales performance.
- Examine the influence of holidays and oil prices on retail demand.
- Perform comprehensive exploratory data analysis (EDA).
- Build a complete machine learning pipeline from data preprocessing to model evaluation.

## 📊 Project Highlights

## 📊 Power BI Dashboard

This project features a **three-page interactive Power BI dashboard** that combines business intelligence with machine learning to provide comprehensive retail sales analysis and forecasting.

### 📈 Executive Dashboard

- High-level KPIs (Total Revenue, Total Stores, Product Families, Days Analysed)
- Daily Sales Trend analysis
- Monthly Sales Performance visualization

![Executive Dashboard](images/dashboard_page1.png)

---

### 📊 Sales Insights Dashboard

- Top 10 Product Families by Sales
- Promotion Impact Analysis
- Weekday Sales Distribution
- Top 10 Performing Stores
- Business Insights summary

![Sales Insights Dashboard](images/dashboard_page2.png)

---

### 🤖 Sales Forecast Dashboard

- Linear Regression model performance
- Actual vs Predicted Sales comparison
- MAE, RMSE and R² evaluation metrics
- Machine Learning insights and interpretation

![Sales Forecast Dashboard](images/dashboard_page3.png)

### Daily Sales Trend

![Daily Sales Trend](images/daily_sales_trend.png)

### Promotion Impact

![Promotion Impact](images/promotion_impact.png)

### Actual vs Predicted Sales

![Actual vs Predicted](images/actual_vs_predicted.png)

## 🛠️ Technologies Used

| Category | Tools & Libraries |
|----------|-------------------|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Model | Linear Regression |
| Development Environment | Jupyter Notebook |

## 📂 Dataset Information

The project uses four datasets:

| Dataset | Description |
|---------|-------------|
| **train.csv** | Historical daily sales data |
| **stores.csv** | Store information including city, state, type, and cluster |
| **oil.csv** | Daily crude oil prices |
| **holidays_events.csv** | National, regional, and local holiday information |

## 📥 Dataset

This project uses the **Store Sales – Time Series Forecasting** dataset.

You can download it from:

https://www.kaggle.com/competitions/store-sales-time-series-forecasting/data

> **Note:** The original `train.csv` file is **not included** in this repository because it exceeds GitHub's 100 MB file size limit. You can download the complete dataset from the original source and place it inside the `Data/Raw/` directory before running the notebook.

### Dataset Summary

- 📈 Records: **3,000,888**
- 🏪 Stores: **54**
- 🛍 Product Families: **33**
- 📅 Time Period: **2013 – 2017**

### Target Variable

- **sales**

### Important Features

- Store Number
- Product Family
- Promotion Count
- Date Features (Year, Month, Day, Day of Week)
- Oil Prices
- Holiday Information
- Store Location

## 🔄 Project Workflow

1. Data Collection
2. Data Cleaning
3. Feature Engineering
4. Exploratory Data Analysis (EDA)
5. Data Preprocessing
6. Linear Regression Model
7. Model Evaluation
8. Business Insights

## 📊 Exploratory Data Analysis (EDA)

The exploratory data analysis provided valuable insights into sales behavior, customer demand, and promotional impact.

### Key Visualizations


### 🛒 Top Product Families

![Top Product Families](images/top_product_families.png)

**Insight:** Grocery I and Beverages generated the highest sales, indicating that essential consumer goods contributed the largest share of total revenue.
---

### 🏪 Top Performing Stores

![Top Stores](images/top_stores.png)

**Insight:** A small number of stores consistently outperformed others, suggesting that store location and customer demand significantly influence sales.
---

### 📅 Monthly Sales Distribution

![Monthly Sales](images/monthly_sales.png)

**Insight:** Sales exhibited seasonal fluctuations, with higher revenue observed during specific months.
---

### 📆 Sales by Day of Week

![Weekday Sales](images/weekday_sales.png)

**Insight:** Weekend sales were generally higher than weekday sales, reflecting increased customer shopping activity.
---

## 🤖 Machine Learning Pipeline

The machine learning workflow followed these steps:

- Data Cleaning
- Missing Value Treatment
- Feature Engineering
- Categorical Feature Encoding (One-Hot Encoding)
- Train-Test Split (80:20)
- Linear Regression Model Training
- Model Prediction
- Performance Evaluation

## 📈 Model Performance

| Metric | Value |
|---------|-------|
| MAE | **300.71** |
| RMSE | **729.18** |
| R² Score | **0.5722** |

### Interpretation

The Linear Regression model achieved an **R² Score of 0.5722**, explaining approximately **57% of the variation** in retail sales.
Considering the size and complexity of the dataset (over **3 million records**), this provides a solid baseline model. Future work will compare this approach with ensemble models such as **Random Forest Regressor** to improve predictive performance.

## 🚀 Skills Demonstrated

- Power BI
- Data Cleaning
- Data Preprocessing
- Feature Engineering
- Exploratory Data Analysis (EDA)
- Data Visualization
- Machine Learning
- Linear Regression
- Model Evaluation
- Business Insight Generation

## 💡 Key Business Insights

The exploratory data analysis revealed several important business insights:

- 🛒 **Grocery and Beverages** contributed the highest overall sales among all product families.
- 🏪 A small number of stores consistently generated significantly higher sales than others.
- 📅 Sales exhibited clear seasonal patterns, with noticeable peaks during certain months.
- 📈 Weekend sales were generally higher than weekday sales, indicating increased customer activity.
- 🎯 Promotional campaigns substantially increased average daily sales.
- 🛢️ External factors such as oil prices and holidays may influence customer purchasing behavior.

## 📁 Project Structure

```
Sales-Forecasting-ML/
│
├── 📂 Data/
│   ├── train.csv
│   ├── stores.csv
│   ├── oil.csv
│   └── holidays_events.csv
│
├── 📂 Notebook/
│   ├── Sales_Forecasting.ipynb
│   └── Sales_Forecasting.html
│
├── 📂 images/
│   ├── daily_sales_trend.png
│   ├── top_product_families.png
│   ├── top_stores.png
│   ├── monthly_sales.png
│   ├── weekday_sales.png
│   ├── promotion_impact.png
│   └── actual_vs_predicted.png
│
├── 📂 dashboard/
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```
## ▶️ How to Run

1. Clone this repository.

```bash
git clone https://github.com/TanisqqTech/Sales-Forecasting-ML.git
```

2. Install the required libraries.

```bash
pip install -r requirements.txt
```

3. Open the Jupyter Notebook.

```bash
jupyter notebook
```

4. Run all notebook cells in order.

## 🔮 Future Improvements

• Implement Random Forest Regressor for comparison
• Compare multiple machine learning algorithms
• Hyperparameter tuning
• Deploy using Streamlit
• Real-time sales forecasting
• Automated Power BI data refresh

## 🏆 Results Summary

| Metric | Result |
|---------|---------|
| Dataset Size | 3,000,888 records |
| Algorithm | Linear Regression |
| MAE | 300.71 |
| RMSE | 729.18 |
| R² Score | 0.5722 |

## 🎯 Conclusion

This project demonstrates an end-to-end machine learning workflow for retail sales forecasting, combining data preprocessing, feature engineering, exploratory data analysis, predictive modeling, and business insight generation.

It serves as a strong foundation for experimenting with more advanced regression algorithms and deploying data-driven forecasting solutions.

## 👩‍💻 About the Author

**Tanishq Khareliya**

🎓 B.E. Electronics & Telecommunication Engineering

📊 Aspiring Data Analyst & Machine Learning Enthusiast

💡 Passionate about transforming data into actionable business insights through Python, SQL, Power BI, Excel, and Machine Learning.

### 🌐 Connect with Me

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/TanisqqTech)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/tanishqqkhareliya)

⭐ Feel free to connect with me on LinkedIn and explore more of my projects on GitHub.