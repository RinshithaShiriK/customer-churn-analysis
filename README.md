# Customer Churn Analysis System

## Project Overview

Customer churn is one of the most important business metrics for subscription-based companies.

This project analyzes customer behavior and identifies factors contributing to customer churn using Python, Pandas, Data Visualization, and Power BI.

The project helps businesses understand:

- Which customers are leaving
- Why customers leave
- Revenue impact of churn
- Contract type influence
- Internet service influence
- Payment behavior patterns
- High-risk customer segments

---

## Dataset

IBM Telco Customer Churn Dataset

Records: 7,032 Customers

Features:

- Customer Demographics
- Contract Information
- Internet Service
- Payment Method
- Monthly Charges
- Tenure
- Churn Status

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Power BI
- Jupyter Notebook

---

## Key Performance Indicators

| KPI | Value |
|------|------|
| Total Customers | 7032 |
| Churn Count | 1869 |
| Churn Rate | 26.58% |
| Average Monthly Charges | 64.80 |
| Total Revenue | 16.06M |

---

## Analysis Performed

### Customer Churn Rate

Calculated total churned customers and churn percentage.

### Contract Type Analysis

Compared churn behavior across:

- Month-to-month
- One year
- Two year

### Internet Service Analysis

Compared churn among:

- DSL
- Fiber Optic
- No Internet Service

### Payment Method Analysis

Analyzed churn across:

- Electronic Check
- Credit Card
- Bank Transfer
- Mailed Check

### Gender Analysis

Compared churn patterns between male and female customers.

### Senior Citizen Analysis

Analyzed churn trends among senior citizens.

### Monthly Charges Analysis

Compared average monthly charges for churned and retained customers.

### Tenure Analysis

Compared average tenure between churned and retained customers.

---

## Key Business Insights

- Overall churn rate is 26.58%.
- Month-to-month contracts have the highest churn.
- Fiber optic customers show higher churn rates.
- Electronic check users are more likely to churn.
- Customers with higher monthly charges churn more frequently.
- Customers with shorter tenure are more likely to leave.
- Senior citizens show relatively higher churn behavior.

---

## Dashboard

The Power BI dashboard includes:

- Total Customers
- Churn Count
- Churn Rate
- Total Revenue
- Average Monthly Charges
- Churn by Contract Type
- Churn by Internet Service
- Churn by Payment Method
- Churn by Gender
- Churn by Senior Citizen
- Average Tenure by Churn



## Dashboard Screenshot

### Customer Churn Analysis Dashboard

![Customer Churn Analysis Dashboard](screenshots/CUSTOMER%20CHURN%20ANALYSIS%20DASHBOARD.png)

---

## Project Structure

customer-churn-analysis/

├── data/

├── notebooks/

│ └── churn_analysis.ipynb

├── dashboard/

│ ├── churn_summary.csv

│ ├── contract_churn.csv

│ ├── internet_churn.csv

│ ├── payment_churn.csv

│ ├── gender_churn.csv

│ ├── senior_churn.csv

│ ├── tenure_churn.csv

│ └── monthly_charges.csv

├── screenshots/

└── README.md

---

## Author

Rinshitha Shirin

Aspiring Data Analyst\
