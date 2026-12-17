# Customer-Churn-Analysis
This project focuses on understanding why customers stop using a company's service and how the company can reduce customer loss.
Project objective

Analyze customer data to identify:
How many customers leave the company.
Which customers are most likely to leave.
Why customers discontinue the service.
Which customer groups have higher churn rates.
How the company can improve customer retention.

Tools
Python
Pandas
NumPy
Matplotlib
Seaborn

Project workflow
Step Activity
1 Collect customer dataset
2 Clean missing and duplicate data
3 Perform exploratory data analysis
4 Calculate customer churn rate
5 Identify patterns and trends
6 Create visualizations
7 Present business recommendations

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("customer_churn.csv")

print(df.shape)
print(df.head())
print(df.info())
print(df.describe())

