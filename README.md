# IBM Telco Customer Churn Analysis

![Python](https://img.shields.io/badge/Python-3.11-blue?logo=python)
![Power%20BI](https://img.shields.io/badge/Power%20BI-Dashboard-yellow?logo=powerbi)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn)

A complete end-to-end data analytics and machine learning project that predicts customer churn using Python and presents business insights through an interactive Power BI dashboard.

## Project Overview

Customer churn is one of the biggest challenges faced by subscription-based businesses. Understanding why customers leave enables organizations to improve retention strategies, reduce revenue loss, and enhance customer satisfaction.

This project analyzes the IBM Telco Customer Churn dataset using Python for data analysis and machine learning, and Microsoft Power BI for interactive business intelligence reporting.

The project demonstrates an end-to-end analytics workflow including:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Model Development
- Model Evaluation
- Business Insights
- Interactive Power BI Dashboard

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Dataset](#dataset)
- [Technologies Used](#technologies-used)
- [Machine Learning Models](#machine-learning-models)
- [Power BI Dashboard](#power-bi-dashboard)
- [Key Business Insights](#key-business-insights)
- [Project Structure](#project-structure)
- [How to Run the Project](#how-to-run-the-project)
- [Author](#author)
- [Skills Demonstrated](#skills-demonstrated)
- [Future Improvements](#future-improvements)


## Business Problem

Customer retention is significantly less expensive than acquiring new customers. This project aims to identify the factors associated with customer churn and build predictive models that help organizations proactively identify customers who are at risk of leaving.

---

## Dataset

**Dataset:** IBM Telco Customer Churn Dataset

The dataset contains customer demographic information, subscribed services, account details, billing information, and whether a customer has churned.

Key features include:

- Customer demographics
- Contract type
- Internet service
- Monthly charges
- Total charges
- Payment method
- Tenure
- Churn status

---

## Technologies Used

- Python
- Google Colab (Notebook Environment)
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Microsoft Power BI

---

## Machine Learning Models

The following classification models were developed and evaluated:

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

Performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

---

## Power BI Dashboard

The interactive Power BI dashboard provides business stakeholders with quick insights into customer churn patterns.

Dashboard Highlights:

- Total Customers
- Customers Churned
- Overall Churn Rate
- Average Monthly Charges
- Customer Churn Distribution
- Churn by Contract Type
- Churn by Internet Service
- Interactive Contract and Internet Service slicers

### Dashboard Preview

![IBM Telco Customer Churn Dashboard](images/dashboard.png)


## Key Business Insights

- Approximately **26.5%** of customers have churned.
- Customers on **Month-to-Month contracts** exhibit the highest churn rate.
- **Fiber Optic** customers experience higher churn than DSL customers.
- Customers who churn generally have **higher monthly charges**.
- Longer-term contracts are associated with significantly better customer retention.

---

## Project Structure

```text
IBM-Telco-Customer-Churn-Analysis/
│
├── dashboard/
│   └── IBM_Telco_Customer_Churn_Dashboard.pbix
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── images/
│   └── dashboard.png
│
├── notebooks/
│   └── IBM_Telco_Customer_Churn_Analysis.ipynb
│
└── README.md
```

---

## How to Run the Project

1. Clone this repository.
2. Open the Jupyter Notebook in the `notebooks` folder.
3. Install the required Python libraries.
4. Run the notebook sequentially.
5. Open the Power BI dashboard (`.pbix`) using Microsoft Power BI Desktop.

---

## Author

**Margaret Odoh**

Data Analyst | Business Intelligence | Machine Learning Enthusiast

---

## Skills Demonstrated

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Classification
- Model Evaluation
- Business Intelligence Reporting
- Data Visualization
- DAX Measures
- Interactive Dashboard Development
- Business Storytelling using Data

---

## Future Improvements

- Hyperparameter tuning
- Deployment using Streamlit
- Customer churn prediction API
- Automated dashboard refresh
- Model deployment using Azure
