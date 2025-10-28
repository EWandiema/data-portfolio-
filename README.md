# Credit Card Customer Churn Prediction 
## Project Overview 
The goal of this project is to find out which factors can be used to predict churn behaviour. To attain this goal, we'll use a dataset that contains information about the bank's customers found [here](https://raw.githubusercontent.com/EWandiema/data-portfolio-/refs/heads/main/BankChurners.csv). The dataset was obtained from Kaggle.

# Exploratory Data Analysis
The distribution of the target variable, Attrition_Flag, was checked and found that the population of existing customers was four times that of attrited customers. The relationship between the target variable and the features was investigated and the following features showed to be indicators of churn behaviour: Total_Trans_Ct, Total_Trans_Amt, Gender, Income_Category, Marital_Status and Card_Category. A correlation matrix was also created and it showed negative correlation between the Attrition_Flag and Total_Trans_Ct,Total_Ct_Chng_Q4_Q1 and Total _Revolving_Bal.

Before submitting the data to the models, the categorical variables were first encoded, then the dataset was split,trained and scaled.

# Data modeling and evaluation
Two predictive models were employed: logistic regression  and Random Forest. Random Forest outperformed logistic regression  with an accuracy score of 0.96, compared to the latter's 0.91. The Random Forest classifier indicated the importance of Total_Trans_Amt and Total_Trans_Ct in predicting customer churn.

# Conclusion 
Total_Trans_Amt and Total_Trans_Ct emerged to be the most significant predictors of customer churn. The Random Forest classifier proved to be more effective in predicting churn.











