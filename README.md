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

## Results

The tuned Gradient Boosting model (via GridSearch) achieved:

- **F1 score: 0.741**
- **Accuracy: 99.94%**
- Confusion matrix: 1,905,408 true negatives, 914 false positives, 829 false negatives,  
1,635 true positives  

F1 was prioritzed over accuracy because fraud makes up only ~0.07% of transactions - 

## Project Evidence

**Confusion Matrix - GridSearchCV - Tuned Model**

![Confusion Matrix](images/ConfusionMatrix.png)

**Amount Values and Frequency (Excluding Outliers)**

![Amount Distribution](images/Amt_Values_and_Frequency.png)

**Proportions of Transactions Flagged as Fraud, by Type**

![Fraud Rate by Type](images/fraud_rate_by_type.png)

**Transaction Amount by Type, Split by Fraud Status**

![Amount by Type](images/Txn_Amt_By_Type.png)








## **<u>Repository Structure</u>** ##


```
├── EDA.ipynb (Exploratory Data Analysis Notebook)
├── README.md
├── Report.md
├── data
│   ├── Financial_Fraud_Detection.csv (Original Dataset)
│   ├── Financial_Fraud_Detection_Clean.csv (Final Dataset to be used for processing)
│   └── Financial_Fraud_Detection_Filtered.csv (Filtered Columns)
├── images
│   ├── Amt_Values_and_Frequency.png
│   ├── ConfusionMatrix.png
│   ├── Txn_Amt_By_Type.png
│   ├── fraud_rate_by_type.png
│   └── table.svg
├── model.ipynb         (Machine Learning - Modeling) 
└── preprocessing.ipynb (Preprocessing Notebook)
```

## Tech Stack

This project uses pandas, Rich, Seaborn, Matplotlib.Pyplot, and Scikit-Learn

