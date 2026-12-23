# Retail Sales Analysis and Revenue Prediction

## Project Overview
This project focuses on analysing retail transaction data to identify sales trends, understand customer purchasing behaviour, and predict daily revenue using machine learning.

The project uses the Online Retail dataset and applies data cleaning, exploratory data analysis (EDA), feature engineering, and Random Forest Regression.

## Objectives
- Analyse retail sales trends over time.
- Identify top-selling products.
- Understand country-wise revenue distribution.
- Explore customer purchasing behaviour.
- Analyse daily and hourly sales patterns.
- Predict daily revenue using machine learning.

## Dataset
**Dataset:** Online Retail Dataset  
**Source:** UCI Machine Learning Repository  
**File:** `Online Retail.xlsx`

The dataset contains retail transaction records with details such as invoice number, product description, quantity, invoice date, unit price, customer ID, and country.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Feature Engineering
4. Exploratory Data Analysis
5. Daily Revenue Aggregation
6. Random Forest Regression
7. Model Evaluation

## Key Findings
- The United Kingdom contributed the highest revenue.
- PAPER CRAFT, LITTLE BIRDIE was the top-selling product by quantity.
- Thursday recorded the highest revenue among weekdays in the analysis.
- Sales activity was concentrated during daytime hours.
- Revenue distribution was right-skewed, with some high-value transactions.

## Machine Learning Model
**Algorithm:** Random Forest Regression

The model predicts daily revenue using date-related features and historical sales information.

### Model Performance

| Evaluation Metric | Result |
|---|---:|
| Mean Absolute Error (MAE) | 14,147.45 |
| Mean Squared Error (MSE) | 596,133,079.52 |
| Root Mean Squared Error (RMSE) | 24,415.84 |
| R² Score | 0.368 |

The model achieved an R² score of approximately 36.8%, indicating moderate predictive performance.

## Project Structure
```text
Retail_Sales_Project/
│
├── Online Retail.xlsx
├── Retail_Sales_Analysis.ipynb
└── README.md
```

## Conclusion
This project demonstrates how Python-based data analysis and machine learning can be applied to real-world retail data. It provides insights into sales trends, product performance, customer behaviour, and daily revenue prediction.

---
**Project Type:** Data Analysis and Machine Learning  
**Domain:** Retail
