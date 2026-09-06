# 🪔 Diwali Sales Data Analysis

An exploratory data analysis project using Python to understand customer behavior, purchasing patterns, and product performance during the Diwali sales period.

## 🎯 Business Goal

To analyze customer demographics, purchasing behavior, and product performance to identify key revenue drivers and useful customer segments for future festive campaigns.

## 📊 Analysis Performed

### 👥 Customer Analysis

- Sales contribution by gender
- Spending patterns across age groups
- Age–gender combinations
- Sales by marital status

### 🌍 Geographical Analysis

- Top states by total sales
- States with the highest number of orders

### 💼 Occupation & Customer Segmentation

- Revenue contribution by occupation
- Occupations with the highest number of orders
- Age and gender based customer segmentation

### 🛍️ Product Analysis

- Product categories generating the highest sales
- Categories with the highest order volume
- Most frequently purchased product categories

### 💰 Sales Performance

- Average order value
- Total revenue
- Purchase amount distribution

### 🔎 Advanced Insights

- Relationship between age and spending
- Spending comparison by marital status
- Identification of high-value customer segments
- Target customer segment for future Diwali campaigns

## 🧹 Data Cleaning

The dataset was prepared for analysis by:

- Removing unnecessary columns
- Checking missing values
- Handling missing purchase amounts using the median
- Converting purchase amounts to integer format
- Creating age groups for customer segmentation

## 🔍 Key Insights

- Male customers contribute slightly higher total sales than female customers.
- Middle-aged customers show slightly higher average spending.
- Marital status has little impact on average purchase amount.
- Sales and order volume are concentrated in a limited number of product categories and states.
- Purchase amounts are right-skewed, with most transactions being low to medium value and a smaller number of high-value transactions.
- Male customers aged 55+ have the highest average purchase value.
- Female customers in the 26–55 age range represent a strong and scalable target segment for future Diwali campaigns.

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Google Colab

## 📂 Project Structure

```text
python-eda-project/
│
├── Exploratory_Data_Analysis_of_Diwali_Sales_Data_using_Python.ipynb
└── README.md
