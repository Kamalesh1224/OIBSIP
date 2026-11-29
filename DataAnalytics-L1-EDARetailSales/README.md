# Exploratory Data Analysis on Retail Sales Data

## Oasis Infobyte Internship Program

**Domain:** Data Analytics  
**Level:** Level 1  
**Task:** Task 1  
**Project:** Exploratory Data Analysis on Retail Sales Data

---

## 1. Project Overview

This project focuses on performing Exploratory Data Analysis (EDA) on a retail sales dataset to identify sales trends, customer behaviour, product performance, and revenue patterns.

The analysis uses Python libraries to transform raw retail data into meaningful business insights.

The project involves data cleaning, preprocessing, statistical analysis, data visualization, and business recommendations.

## 2. Project Objectives

- Understand retail sales dataset structure.
- Identify missing values and duplicate records.
- Perform data cleaning and preprocessing.
- Calculate descriptive statistics.
- Analyse monthly and quarterly sales trends.
- Study customer demographics.
- Identify top-performing product categories.
- Analyse correlations between numerical variables.
- Understand customer spending patterns.
- Generate actionable business recommendations.

## 3. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 4. Dataset Information

The project uses a retail sales dataset containing transaction details, customer demographics, product categories, quantities, unit prices, and total sales amounts.

**Dataset Source:** Kaggle

**Dataset Name:** retail_sales.csv

**Dataset Link:** https://www.kaggle.com/code/hbsaakashyadav/retail-sales-dataset

**Dataset Dimensions:**
- Total Records: 1,000
- Total Columns: 9
- Total Customers: 1,000
- Product Categories: 3

**Dataset Columns:**

1. transaction_id
2. date
3. customer_id
4. gender
5. age
6. product_category
7. quantity
8. price_per_unit
9. total_amount

The original dataset is stored inside the `dataset` directory.

## 5. Project Structure

```text
Task_1_Retail_Sales_EDA/
│
├── dataset/
│   └── retail_sales.csv
│
├── notebooks/
│   └── retail_sales_eda.ipynb
│
├── outputs/
│   ├── age_group_distribution.png
│   ├── correlation_heatmap.png
│   ├── customer_spending_distribution.png
│   ├── gender_distribution.png
│   ├── missing_values_heatmap.png
│   ├── monthly_sales_trend.png
│   ├── quarterly_sales_trend.png
│   ├── revenue_by_category.png
│   ├── top_selling_products.png
│   └── processed_retail_sales.csv
│
└── README.md
```

## 6. Data Analysis Performed

### 6.1 Data Inspection

- Dataset structure and dimensions.
- Column names and data types.
- Missing value analysis.
- Duplicate record identification.
- Dataset validation.

### 6.2 Data Cleaning and Preprocessing

- Standardized column names.
- Converted date column into datetime format.
- Checked missing values.
- Removed duplicate records.
- Validated numeric columns.
- Checked invalid records.
- Created additional columns for year, month, quarter, and age group.

### 6.3 Descriptive Statistics

Calculated the following statistical measures:

- Mean.
- Median.
- Mode.
- Standard Deviation.

### 6.4 Time Series Analysis

- Monthly sales trends.
- Quarterly sales trends.
- Highest and lowest sales periods.

### 6.5 Customer Analysis

- Customer age group distribution.
- Gender distribution.
- Customer spending analysis.
- Top spending customers.

### 6.6 Product Analysis

- Product category quantity analysis.
- Revenue by product category.
- Identification of highest revenue-generating category.

**Note:** Product-level information is unavailable in the dataset. Therefore, product category analysis was performed instead.

### 6.7 Correlation Analysis

- Correlation matrix.
- Correlation heatmap.
- Relationship between numerical variables.

## 7. Data Visualizations

The project generates the following visualizations:

1. Missing Values Heatmap.
2. Monthly Sales Trend.
3. Quarterly Sales Trend.
4. Age Group Distribution.
5. Gender Distribution.
6. Top Selling Products / Categories.
7. Revenue by Product Category.
8. Correlation Heatmap.
9. Customer Spending Distribution.

All generated charts are saved inside the `outputs` directory.

## 8. Key Business Findings

The analysis generated the following results:

### 8.1 Overall Sales Performance

| Metric | Result |
|---|---:|
| Total Revenue | 456,000 |
| Total Transactions | 1,000 |
| Total Quantity Sold | 2,514 |
| Total Customers | 1,000 |
| Average Transaction Value | 456.00 |

### 8.2 Monthly Sales Performance

- Highest Sales Month: May 2023.
- Highest Monthly Revenue: 53,150.
- Lowest Sales Month: January 2024.
- Lowest Monthly Revenue: 1,530.

### 8.3 Quarterly Sales Performance

- Best Performing Quarter: Q4 2023.
- Quarterly Revenue: 126,190.

### 8.4 Customer Demographics

**Age Group Distribution:**

| Age Group | Customer Count |
|---|---:|
| Below 18 | 21 |
| 18–30 | 252 |
| 31–45 | 303 |
| 46–60 | 331 |
| Above 60 | 93 |

The 46–60 age group represents the largest age segment.

**Gender Distribution:**

| Gender | Count | Percentage |
|---|---:|---:|
| Female | 510 | 51% |
| Male | 490 | 49% |

Female customers represent the highest proportion of transactions.

### 8.5 Product Category Performance

| Product Category | Revenue |
|---|---:|
| Electronics | 156,905 |
| Clothing | 155,580 |
| Beauty | 143,515 |

Electronics is the highest revenue-generating product category.

### 8.6 Customer Spending

- Highest Spending Customer Identified: CUST015.
- Customer Spending: 2,000.

**Note:** Multiple customers share the same highest spending amount of 2,000.

### 8.7 Correlation Analysis

Important correlation results:

| Variables | Correlation |
|---|---:|
| Age and Total Amount | -0.0606 |
| Quantity and Total Amount | 0.3737 |
| Price per Unit and Total Amount | 0.8519 |

Price per unit has a strong positive correlation with total amount.

Quantity also shows a positive correlation with total amount.

## 9. Business Insights

1. May 2023 recorded the highest monthly sales of 53,150.
2. January 2024 recorded the lowest monthly sales of 1,530.
3. Q4 2023 was the best-performing quarter with revenue of 126,190.
4. Electronics generated the highest category revenue of 156,905.
5. The 46–60 age group represents the largest customer segment.
6. Female customers account for 51% of transactions.
7. Multiple customers recorded the highest spending amount of 2,000.
8. Price per unit has a strong positive relationship with total amount.

## 10. Business Recommendations

### 10.1 Improve Sales Performance

Analyse low-performing sales periods and introduce targeted promotional campaigns to improve revenue.

Use successful sales strategies from Q4 2023 to support future sales planning.

### 10.2 Customer Targeting Strategy

Focus on understanding the purchasing behaviour of the 46–60 age group.

Develop targeted marketing campaigns based on customer demographics and purchasing patterns.

### 10.3 Product and Inventory Optimization

Prioritize inventory planning for Electronics, which generated the highest revenue.

Review other product categories to identify opportunities for improving sales performance.

### 10.4 Customer Retention

Introduce customer loyalty programs, personalized discounts, and promotional offers to encourage repeat purchases.

### 10.5 Data-Driven Business Planning

Regularly monitor monthly sales, quarterly performance, customer demographics, and product category revenue to support better business decisions.

## 11. How to Run the Project

### Step 1: Clone or Download the Repository

Download the project repository to your local system.

### Step 2: Install Required Packages

```bash
pip install pandas numpy matplotlib seaborn jupyter ipykernel openpyxl
```

### Step 3: Open the Project in VS Code

Open the downloaded project folder using Visual Studio Code.

### Step 4: Open the Jupyter Notebook

Navigate to:

```text
notebooks/retail_sales_eda.ipynb
```

### Step 5: Select Python Environment

Select the appropriate Python environment and ensure the required packages are installed.

### Step 6: Execute Notebook Cells

Run all notebook cells sequentially to perform data analysis and generate visualizations.

The generated charts and processed dataset will be stored inside the `outputs` directory.

## 12. Conclusion

This project demonstrates the practical application of Exploratory Data Analysis techniques using Python.

The analysis was performed on 1,000 retail transactions containing customer demographics, product categories, transaction details, and sales information.

The analysis identified important sales trends, customer demographic patterns, product category performance, and customer spending behaviour.

Electronics emerged as the highest revenue-generating category, while Q4 2023 recorded the highest quarterly sales.

The project also demonstrated data cleaning, preprocessing, statistical analysis, correlation analysis, and data visualization techniques.

Overall, this project provides valuable business insights that can support data-driven decision-making and improve retail business strategies.

---

**Internship Organization:** Oasis Infobyte  
**Internship Domain:** Data Analytics  
**Level:** Level 1  
**Task:** Task 1  
**Project:** Retail Sales Exploratory Data Analysis