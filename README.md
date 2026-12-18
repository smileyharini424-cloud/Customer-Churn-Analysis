Customer Churn Analysis

Project Overview

This project analyses customer churn in a telecom company using Python. The objective is to identify customer groups with higher churn rates and suggest practical customer retention strategies.

Dataset Information

- Dataset: Telecom Customers
- Source: VirtualWorks Internship Task 2 project files
- Total records: 7,043
- Total columns: 16

Technologies Used

- Python
- Google Colab
- Pandas
- Matplotlib
- Seaborn

Data Cleaning

- Investigated missing internet service values and replaced them with "None", based on the associated service information.
- Replaced 13 missing total charges with 0 because those customers had zero months of tenure.
- Checked duplicate records.
- Retained all 7,043 customer records.

Key Findings

1. Contract Type

- Month-to-month: 41.92% churn
- One year: 9.38% churn
- Two year: 3.76% churn

2. Customer Tenure

- 0–12 months: 42.75%
- 13–24 months: 29.51%
- 25–48 months: 16.01%
- 49–72 months: 8.05%

3. Monthly Charges

- Low: 10.22%
- Medium: 23.74%
- High: 33.92%
- Very High: 37.48%

4. Payment Method

Refer to the analysis notebook for the complete payment-method comparison.

Customer Retention Recommendations

1. Improve onboarding and customer support for new customers.
2. Encourage long-term contracts through loyalty benefits and suitable discounts.
3. Review higher monthly charges and provide personalized pricing options.

Visualizations

The notebook includes four visualizations:

- Churn by contract type
- Churn by customer tenure
- Churn by payment method
- Churn by monthly charges

Conclusion

The analysis shows that contract type, customer tenure and monthly charges have notable associations with customer churn. Businesses can use these insights to develop better customer retention strategies.

Project Files

- "Customer_Churn_Analysis.ipynb" – Complete Python analysis and visualizations.
- "README.md" – Project documentation.
Author:
V.Harini
