##### 1. Which insights did you gain from your EDA? 

From the exploratory data analysis, I observed a very low rate of transactions flagged for 'isFraud' (16!), which in a dateset of 6.3 million transactions didn't seem right with me. At the outset, the naive classifier seemed like it was categorizing transactions with far too many false negatives. 



#### 2. How did you determine which columns to drop or keep? If your EDA informed this process, explain which insights you used to determine which columns were not needed. 

For the EDA process, I determined that using value_counts() on ‘nameOrig’ column were very low so that meant that the model that I would end up choosing, wouldn’t be able to generalize any meaningful insight.  

I also ended up dropping the ‘step’ column as this corresponded to the hour unit in the dataset.  

Financial transactions can be made at all hours and don’t necessarily contribute to fraudulent activity. My thinking is that it might be difficult to trace hourly activity to instances of fraudulent transactions. In the end, this column would not contribute to any meaningful patterns but just noise (in my opinion).  

Initially, as I was thinking through on which columns to drop or keep, I mistakenly thought about how to categorize outliers which could lead me to see which columns to drop. I initially calculated IQR for amounts column to rule out outlier amounts to set an upper boundary since intuitively, I thought fraudulent transactions were more likely to occur with higher transaction amount but this meant that I neglected the smaller transaction amounts. Fraudulent transactions can occur in batches in small amounts and once I realized that, it made me rethink my approach. 

I also dropped ‘OldBalanceOrg’ and ‘NewBalanceOrg’ which specify the old and new balances from the origin sending accounts. I didn’t think these 2 columns would be able to provide insight as much as ‘oldbalanceDest’ and ‘newbalanceDest’ as we’re looking to classify whether a transaction is actually fraudulent or not. 

##### 3. Which hyperparameter tuning strategy did you use? Grid-search or random-search? Why?

For this exercise, I used Grid-search tuning as I understand this strategy is often used in Kaggle competitions and I wanted to learn more about it.  

Grid-search Cross Validation searches through a predefined list of hyperparameters that I’ve provisioned to locate the best model performance.

#### 4. How did your model's performance change after discovering optimal hyperparameters? 

For this exercise, I used the following models:

-- base model (GradientBoostClassifier). 
-- second model using tuned hyperparameters with GridSearchCV   
-- third model using tuned hyperparameters with HalfGridSearchCV

It turns out that the tuned model with optimized hyperparameters using GridSearch cross-validation outperformed my base model (Gradient Boost).  I had selected my original baseline hyperparameters picked by initial judgement, which had an initial F1 score of 0.55 which wasn't too bad but there was definite room for improvement. 

Contrast with the base model, Grid search optimized hyperparameters resulted in increased instances of false positive of fraud (914) vs my base model (342).  

It highlighted the data imbalance given that fraud only made up 7% of cases in the dataset & test mismatch on rare-class problems. 

My base model had 100 n_estimators with 0.5 learning rate while the tuned model with optimized hyperparameters of 50 n_estimators (# of trees) with learning rate of 0.1 looked to have been the sweet spot. My hypothesis is that the base model might have overfitted the data with the larger learning rate and more number of trees when compared to the tuned model that had half the number of trees and lower learning rate which, while it took longer to converge resulted in better performance of predicting both positive and negative cases. 

#### 5. What was your final F1 score? And what is your interpretation of the precision metric vs the recall metric? 

Among my best performing model Gradient Boosting with GridSearch CV provided the final F1 score of: 0.6523

The corresponding accuracy score: 0.9993


#### Precision: All transactions that were flagged as fraud, how many were actually fraud?

#### Recall: Of all the actual fraud transactions that exist in the dataset, how many did I actually catch. 

![F1 Scores by Model](data/table.svg)
