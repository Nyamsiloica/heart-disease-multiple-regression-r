# Heart Disease Risk Factors — Multiple Linear Regression Analysis (R)

# Project Overview

This project explores how community lifestyle factors—specifically biking to work (%) and smoking prevalence(%). Impact heart disease rates (%) across 498 observations. Using R in Google Colab, I conducted end-to-end data cleaning, exploratory bivariate analysis, multiple linear regression modeling, and full diagnostic validation. 

# Key Findings

-Biking vs. Heart Disease (r = -0.94): Strong negative linear relationship; every 1% increase in biking to work is associated with a 0.20% decrease in heart disease rates (p < 0.001), holding smoking constant.
-Smoking vs. Heart Disease (r = +0.31): Moderate positive linear relationship; every 1% increase in smoking is associated with a 0.18% increase in heart disease rates (p < 0.001), holding biking constant.
-No Multicollinearity (r = 0.015): Biking and smoking show virtually zero correlation with each other, confirming predictor independence.
-High Model Fit (Adjusted R² = 0.98): Together, biking and smoking explain 98% of the variance in heart disease prevalence across the dataset (p < 0.001).

# Methodology & Diagnostics

1. Data Cleaning: Inspected missing values (0 NAs) and removed redundant index columns (X).
2. Exploratory Data Analysis (EDA): Evaluated variable distributions via histograms and examined pairwise relationships using correlation matrices (cor()) and scatter plot grids (pairs()).
3. Modeling (lm()): Built a multiple linear regression model (heart.disease ~ biking + smoking).
4. Assumption Validation:** Confirmed all linear regression assumptions using standard diagnostic plots: 

  * Linearity:Random horizontal scatter around zero in *Residuals vs. Fitted*.
  * Normality:Residuals closely follow the diagonal reference line in *Normal Q-Q*.
  * Homoscedasticity: Constant error spread across fitted values in *Scale-Location*.
  * Outliers: All observations remain well within Cook's distance thresholds in *Residuals vs. Leverage*.

# Repository Contents

* heart_disease_regression.ipynb — Complete R notebook containing code, statistical outputs, diagnostic plots, and written interpretations.
* heart.data.csv — Dataset used for the analysis (n = 498).

# Tools & Libraries

* Language: R
* Environment: Google Colab
* Core Functions: lm(), cor(), pairs(), summary(), plot()
