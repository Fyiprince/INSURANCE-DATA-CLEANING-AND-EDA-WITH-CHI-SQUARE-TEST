# INSURANCE-DATA-CLEANING-AND-EDA-WITH-CHI-SQUARE-TEST
# 📊 Feature Selection using Correlation & Chi-Square Test

This project focuses on performing **Exploratory Data Analysis (EDA)** and statistical feature selection using Python. The main objective is to identify significant features that influence the target variable (`charges`) and improve model performance.

For numerical features, **Pearson Correlation** is used to measure the strength and direction of linear relationships. This helps detect multicollinearity and understand feature importance.

For categorical features, the **Chi-Square Test of Independence** is applied. Since Chi-Square requires categorical data, the continuous target variable (`charges`) is converted into quartiles using `pd.qcut()`. Features with a p-value less than 0.05 are considered statistically significant and retained for further modeling.

The project uses libraries such as **pandas**, **NumPy**, and **scipy** for statistical analysis.

This repository demonstrates practical implementation of statistical techniques for feature evaluation and serves as a foundational step before building machine learning models.
