#### Fraud Detection 
This repo analyzes a 6.3 million row dataset aimed at predicting fraudulent transactions while minimizing false positives using exploratory data analysis and classification machine modeling. 

#### Overview

This project works through a transactions dataset with severely imbalanced target (~0.07% of transactions are fraudulent). 

-- Exploratory data analysis (univariate, bivariate, and multivariate)
-- Feature engineering (One-hot encoding for categorical features)
-- Preprocessing and train/test splitting (70/30 ratio)
-- Model training with Gradient Boosting
-- Hyperparameter tuning via GridSearchCV
-- Evaluation focused on F1 score

## **<u>Repository Structure</u>** ##


```
├── EDA.ipynb (Exploratory Data Analysis Notebook)
├── README.md
├── Report.md
├── data
│   ├── Financial_Fraud_Detection.csv (Original Dataset)
│   ├── Financial_Fraud_Detection_Clean.csv (Final Dataset to be used for processing)
│   └── Financial_Fraud_Detection_Filtered.csv (Filtered Columns)
├── model.ipynb (Machine learning - Modeling Notebook)
└── preprocessing.ipynb (Preprocessing Notebook)
```

## Tech Stack

This project uses pandas, Rich, Seaborn, Matplotlib.Pyplot, and Scikit-Learn