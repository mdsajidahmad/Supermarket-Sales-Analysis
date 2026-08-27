🛒 Supermarket Sales Analysis



📊 Exploratory Data Analysis using Python

A data analysis project focused on exploring and understanding supermarket sales data using Python and popular data analysis and visualization libraries.

This project analyzes sales performance, customer behavior, product categories, payment preferences, branch performance, and revenue trends to extract meaningful business insights from the dataset.

🎯 Project Objective

The main objective of this project is to perform Exploratory Data Analysis (EDA) on supermarket transaction data and identify useful patterns and trends.

The analysis focuses on:

📈 Overall revenue and gross income
🏪 Branch-wise performance
🌆 City-wise revenue
🛍️ Product line performance
👥 Customer behavior
💳 Payment method preferences
⭐ Customer ratings
📦 Quantity sold
📅 Daily revenue trends
🔗 Relationships between numerical variables
🛠️ Technologies & Libraries
Technology	Purpose
🐍 Python	Programming & Analysis
🐼 Pandas	Data manipulation
🔢 NumPy	Numerical operations
📊 Matplotlib	Data visualization
📉 Seaborn	Statistical visualization
📓 Jupyter Notebook	Development environment
📂 Dataset

The dataset contains supermarket transaction records with information about customers, products, revenue, costs, payments, and ratings.

Dataset Columns
invoice_id
branch
city
customer_type
gender_customer
product_line
unit_cost
quantity
5pct_markup
revenue
date
time
payment_method
cogs
gm_pct
gross_income
rating
🔍 Data Analysis Process
1️⃣ Data Loading

The dataset was loaded using Pandas.

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("supermarket_sales.csv")
2️⃣ Data Exploration

The dataset was explored using:

df.head()
df.shape
df.info()
df.describe()
df.isnull().sum()
df.duplicated().sum()
df.nunique()
df.columns
3️⃣ Data Preprocessing

The transaction date was converted into datetime format:

df['date'] = pd.to_datetime(df['date'])

Additional date features were extracted:

df['month'] = df['date'].dt.month
df['day'] = df['date'].dt.day
df['day_name'] = df['date'].dt.day_name()
📊 Visualizations

The project contains multiple visualizations to understand different aspects of the supermarket data.

Revenue Analysis
Revenue by City
Revenue by Branch
Revenue by Product Line
Daily Revenue Trend
Customer Analysis
Customer Gender Distribution
Customer Type vs Revenue
Customer Rating Distribution
Average Rating by Product Line
Product Analysis
Product Line Distribution
Quantity Sold by Product Line
Gross Income by Product Line
Payment Analysis
Payment Method Distribution
Correlation Analysis

A correlation heatmap was used to understand relationships between numerical variables.

📈 Key Results

The analysis produced the following results:

Metric	Result
💰 Total Revenue	322,966.749
📈 Total Gross Income	15,379.369
📦 Total Quantity Sold	5,510
⭐ Average Customer Rating	6.9727
🏆 Top Product Line	Food and beverages
🌆 Highest Revenue City	Naypyitaw
🏪 Highest Revenue Branch	Branch C
💳 Most Used Payment Method	Ewallet
💡 Business Insights

Based on the analysis:

🛍️ Product Performance

Food and beverages was the highest-revenue product line in the analyzed dataset, indicating strong demand for this category.

🌆 City Performance

Naypyitaw generated the highest total revenue among the cities in the dataset.

🏪 Branch Performance

Branch C recorded the highest revenue compared with the other branches.

💳 Payment Preference

Ewallet was the most frequently used payment method, showing strong adoption of digital payments among customers.

⭐ Customer Satisfaction

The average customer rating was approximately 6.97, providing an overall view of customer satisfaction in the dataset.

📌 Project Structure
Supermarket-Sales-Analysis/
│
├── supermarket_sales_analysis.ipynb
├── supermarket_sales.csv
├── supermarket_sales_cleaned.csv
└── README.md
🚀 How to Run the Project
1. Clone the Repository
git clone https://github.com/YOUR-USERNAME/Supermarket-Sales-Analysis.git
2. Navigate to the Project Folder
cd Supermarket-Sales-Analysis
3. Install Required Libraries
pip install pandas numpy matplotlib seaborn jupyter
4. Launch Jupyter Notebook
jupyter notebook
5. Open the Notebook

Open:

supermarket_sales_analysis.ipynb

Run the notebook cells sequentially to reproduce the analysis.

🎓 Learning Outcomes

Through this project, I practiced:

Data loading and exploration
Data cleaning and preprocessing
Handling datetime data
GroupBy operations
Aggregation and statistical analysis
Data visualization
Correlation analysis
Extracting business insights from raw data
Presenting analytical results
🔮 Future Improvements

The project can be further improved by adding:

📊 Interactive dashboards using Power BI
📈 Advanced sales forecasting
🤖 Machine Learning-based sales prediction
👥 Customer segmentation
📅 Monthly and seasonal sales analysis
📦 Inventory demand prediction
🏁 Conclusion

This project demonstrates how Exploratory Data Analysis can transform raw supermarket transaction data into meaningful business insights.

By analyzing revenue, product performance, customer behavior, payment methods, branches, and cities, the project provides a clearer understanding of supermarket sales patterns and helps identify areas that can support better business decisions.

👨‍💻 Author
Mohammad Sajid Ahmad

B.Tech — Computer Science & Engineering (Artificial Intelligence)

Interested in:

🤖 Artificial Intelligence
📊 Data Analysis
🐍 Python
🧠 Machine Learning
💻 Software Development

⭐ If you find this project useful, consider giving the repository a star!
