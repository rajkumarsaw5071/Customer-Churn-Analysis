Customer Churn Analysis
This project analyzes customer churn using the Telco Customer Churn dataset.
The dataset has 7,043 telecom customers and includes customer details like
tenure, contract type, monthly charges, total charges, internet service,
payment method, and churn status.

Project Goal
The goal is to understand churn patterns and find useful business insights,
mainly based on:

Tenure
Contract type
Monthly charges
Files
main.py - Python analysis code
Telco-Customer-Churn.csv - dataset file
images/ - saved charts from the analysis
README.md - project summary
Libraries Used
pandas
numpy
matplotlib
seaborn
Main Steps
Load the dataset
Clean the data
Check missing values and duplicates
Create tenure bands and contract buckets
Explore churn patterns
Create visualizations
Print insights and recommendations
Visualizations
The project creates 11 charts:

Churn count plot
Churn percentage pie chart
Tenure histogram
Monthly charges histogram
Total charges histogram
Contract type vs churn
Tenure band vs churn
Monthly charges vs churn boxplot
Internet service vs churn
Payment method vs churn
Correlation heatmap
Business Recommendations
Focus on customers in their first 3 months
Give offers to month-to-month customers
Improve onboarding and early engagement
Watch customers with high monthly charges
Encourage longer-term contracts