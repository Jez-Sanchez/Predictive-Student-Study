# Predictive-Student-Study
## Overview
This project was made to understand and apply both data science and machine learning concepts using a dataset from UC Irvine. It utilizes the Predict Students' Dropout and Academic Success dataset. This project is split into 4 parts which was to look into our research question
### Research Question
What are the most influential factors/patterns that play a role in the students decision on whether or not they drop out or graduate?

## Part 1
In Project Part 1, the goal was to apply EDA and data wrangling to
- Remove any null values
- Correct any grammar mistakes
- One Hot encode categorical variables to be applied later into the other parts of the project
- Create new variables that better categorized the dataset (Ex: Application order to Course Interest)
- Visualize any frequencies on some of the features
- Start looking at any relationships between 2 variables to be applied on our research question
## Part 2
In Project Part 2, the goal was to start looking at different hypothesis (both null and alternative) where 2 will be applied to t-test, 2 for Chi-Square, and 2 for linear regression
### T-test Hypothesis
- H0: There is no difference between someone's scholarship status and their application order.  
- HA: There is a difference between someone's scholarship status and their application order.

- H0: There is no difference in admission grade based on someone's gender.  
- HA: There is a difference in admission grade based on someone's gender.
### Chi-Square Hypothesis
- H0: International status and target are independent.  
- HA: There is an association between international status and target.

- H0: The student's application interest and their target category are independent of each other  
- HA: There is an relationship between a student's application interest and their target category
### Linear Regression Hypothesis
- H0: A student's previous qualification grade is not associated with their total accredited credits they got through the year  
- HA: A student's previous qualification grade positively associates with their total accredited credits  
- Independent Variable: Previous Qualification Grade  
- Dependent Variable: Total Accredited Credits  
- Control Variables: Scholarship Holder and Educational Special Needs

- H0:A student's admission grade and their age at enrollment are independent of each other  
- HA: A student's age at enrollment negatively associates with a student's admission grade  
- Independent Variable: Student's age  
- Dependent Variable: Admission Grade  
- Control Variables: International Status and Scholarship holder
## Part 3
In Project Part 3, it was when machine learning concepts started coming into the application of the dataset where the following models were utilized
- Logistic Regression
- Gradient Boosting
- Random Forest
- L1, L2, and Net Regularization
- K-Fold Cross Validation
## Part 4
In Project Part 4, was when unsupervised learning was being used to test out it's accuracy compared to the supervised learning concepts where the following unsupervised learning models were used
- PCA (Principle Component Analysis)
- K-Means Clustering
## Result
Among all the models that were trained, Gradient Boosting with K-Fold Cross validation shown to be the best of the models where it's F1 score was 90% while the other models were averaging around 80%. In both the lasso model and PCA it showed that only about half the features we selected which were about 12 were proven useful to predicting the correct result of whether a student dropped out or not meaning the rest of the variables from our selection were not as useful. Now given if all features were tested in Part 3 and Part 4 there could have been other features that proven more impactful to the outcome variable.
