# 🛒 Exploratory Data Analysis (EDA) — Retail Sales & Food Menu

## 📋 Project Overview

This project performs a comprehensive **Exploratory Data Analysis (EDA)** on two datasets:

1. **Retail Sales Dataset** — Analyzing customer demographics, purchasing patterns, product performance, and sales trends.
2. **Food Menu Dataset** — Analyzing nutritional content, calorie distribution, and category-wise food analysis.

---

## 📁 Project Structure

```
Project_1/
│
├── Task_1 .ipynb                          # Jupyter Notebook (complete analysis)
├── README.md                              # Project documentation (this file)
├── required_csv/
│   ├── retail_sales_dataset.csv           # Retail sales dataset (1000 transactions)
│   └── menu.csv                           # Food menu dataset
├── visualizations/
│   ├── retail_sales/                      # Charts from Retail Sales EDA
│   │   ├── gender_distribution.png
│   │   ├── total_sales_by_gender.png
│   │   ├── product_category_distribution.png
│   │   ├── revenue_by_product_category.png
│   │   ├── quantity_sold_by_category.png
│   │   ├── monthly_sales_trend.png
│   │   └── correlation_heatmap.png
│   └── menu_dataset/                      # Charts from Menu EDA
│       ├── calories_distribution.png
│       ├── top_10_high_calorie_items.png
│       ├── average_calories_by_category.png
│       ├── top_protein_rich_foods.png
│       ├── fat_vs_calories.png
│       └── correlation_heatmap.png
└── video/
    └── 2026-06-13 05-04-50.mp4            # Project walkthrough video
```

---

## 📊 Dataset 1: Retail Sales Dataset

### Description

| Column Name       | Description                           | Data Type |
|--------------------|---------------------------------------|-----------| 
| Transaction ID     | Unique identifier for each transaction | Integer   |
| Date               | Date of the transaction               | Date      |
| Customer ID        | Unique customer identifier            | String    |
| Gender             | Customer gender (Male/Female)         | String    |
| Age                | Customer age                          | Integer   |
| Product Category   | Category of product purchased         | String    |
| Quantity           | Number of items purchased             | Integer   |
| Price per Unit     | Unit price of the product             | Integer   |
| Total Amount       | Total transaction amount              | Integer   |

**Dataset Size:** 1,000 transactions | 9 columns

### Analysis Steps

1. **Data Loading** — Loaded the dataset using `pandas.read_csv()`
2. **Dataset Overview** — Checked shape, info, and descriptive statistics
3. **Data Cleaning** — Checked for missing values & duplicates (None found ✅)
4. **Date Conversion** — Converted `Date` column to datetime format
5. **Descriptive Statistics** — Calculated mean, median, min, max for Age
6. **Total Revenue** — Calculated total revenue generated
7. **Gender Distribution** — Count plot of male vs female customers
8. **Sales by Gender** — Total revenue comparison by gender
9. **Product Category Distribution** — Count of transactions per category
10. **Revenue by Product Category** — Total revenue per product category
11. **Quantity Sold by Category** — Total quantity sold per category
12. **Average Transaction Value** — Mean transaction amount
13. **Top 10 Transactions** — Highest value transactions
14. **Monthly Sales Trend** — Time series analysis of monthly sales
15. **Correlation Heatmap** — Relationships between numeric variables
16. **Business Insights** — Top category, peak month, average age, total revenue

### 📸 Screenshots — Retail Sales EDA

#### Gender Distribution
![Gender Distribution](visualizations/retail_sales/gender_distribution.png)

#### Total Sales by Gender
![Total Sales by Gender](visualizations/retail_sales/total_sales_by_gender.png)

#### Product Category Distribution
![Product Category Distribution](visualizations/retail_sales/product_category_distribution.png)

#### Revenue by Product Category
![Revenue by Product Category](visualizations/retail_sales/revenue_by_product_category.png)

#### Quantity Sold by Category
![Quantity Sold by Category](visualizations/retail_sales/quantity_sold_by_category.png)

#### Monthly Sales Trend
![Monthly Sales Trend](visualizations/retail_sales/monthly_sales_trend.png)

#### Correlation Heatmap
![Correlation Heatmap](visualizations/retail_sales/correlation_heatmap.png)

---

## 🍔 Dataset 2: Food Menu Dataset

### Description

The food menu dataset contains nutritional information about various menu items across different categories including Calories, Total Fat, Protein, Carbohydrates, and more.

### Analysis Steps

1. **Data Loading** — Loaded the menu dataset using `pandas.read_csv()`
2. **Dataset Overview** — Checked info and descriptive statistics
3. **Calories Distribution** — Histogram showing the distribution of calories
4. **Top 10 High Calorie Items** — Bar chart of most calorie-dense items
5. **Average Calories by Category** — Category-wise average calorie comparison
6. **Top Protein Rich Foods** — Bar chart of highest protein items
7. **Fat vs Calories** — Scatter plot showing relationship between fat and calories
8. **Correlation Heatmap** — Relationships between all numeric nutritional variables

### 📸 Screenshots — Menu Dataset EDA

#### Calories Distribution
![Calories Distribution](visualizations/menu_dataset/calories_distribution.png)

#### Top 10 High Calorie Items
![Top 10 High Calorie Items](visualizations/menu_dataset/top_10_high_calorie_items.png)

#### Average Calories by Category
![Average Calories by Category](visualizations/menu_dataset/average_calories_by_category.png)

#### Top Protein Rich Foods
![Top Protein Rich Foods](visualizations/menu_dataset/top_protein_rich_foods.png)

#### Fat vs Calories
![Fat vs Calories](visualizations/menu_dataset/fat_vs_calories.png)

#### Correlation Heatmap
![Menu Correlation Heatmap](visualizations/menu_dataset/correlation_heatmap.png)

---

## 🔧 Technologies Used

| Technology     | Purpose                     |
|----------------|-----------------------------| 
| Python 3.x     | Programming language        |
| Pandas          | Data manipulation & analysis |
| NumPy           | Numerical computations       |
| Matplotlib      | Data visualization           |
| Seaborn         | Statistical visualization    |

---

## 💡 Business Recommendations

### Retail Sales
1. **Increase inventory for top-selling product categories.**
2. **Launch promotions during low-sales months.**
3. **Target marketing campaigns toward active customer age groups.**
4. **Focus on high-revenue product categories.**
5. **Use customer demographics for personalized marketing.**

### Food Menu
1. **Highlight low-calorie options** for health-conscious customers.
2. **Promote protein-rich items** to fitness-oriented demographics.
3. **Balance menu offerings** across categories based on nutritional analysis.

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn
```

### Run the Analysis
Open and run the Jupyter Notebook:
```bash
jupyter notebook "Task_1 .ipynb"
```

This will:
- Execute all analysis cells for both datasets
- Display all visualization charts inline

---

## 📝 Conclusion

This EDA project demonstrates a complete data analysis workflow across two datasets. The **Retail Sales** analysis reveals customer behavior, product performance, and seasonal trends. The **Food Menu** analysis uncovers nutritional patterns, high-calorie items, and category-wise comparisons. Together, they provide actionable business insights.

---

## 👤 Author

**Data Analyst** | Oasis Infobyte Internship Project

---

## 📄 License

This project is for educational and internship purposes.
