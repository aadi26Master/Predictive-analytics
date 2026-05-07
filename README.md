# Predictive Analytics Project
## Modelling Employment and Salary Outcomes for International Graduates

## Overview
This group project applies predictive analytics techniques to examine employment status and salary outcomes for international graduates. Using a large structured dataset, the study develops and evaluates statistical and predictive models to understand how graduate characteristics influence labour market outcomes.

The project was completed as part of the *Predictive Analytics* module and focuses on both classification and regression problems.

---

## Objectives
- Build predictive models for graduate employment status
- Estimate salary outcomes for employed graduates
- Compare model performance and interpret key predictors
- Translate statistical results into practical insights

---

## Dataset
- **Source:** `cleaned_dataset.csv`
- **Observations:** 300,000 international graduates
- **Data type:** Cross-sectional

### Key Features
- Language proficiency  
- Education level  
- Internship experience  
- University ranking  
- Demographic attributes  

### Target Variables
- **Employment Status** (categorical)
- **Salary** (continuous, employed graduates only)

---

## Methodology

### Classification Task: Employment Status
- Problem type: Multiclass classification
- Techniques explored:
  - Logistic regression (baseline)
  - Tree-based classifiers (for comparison)
- Evaluation metrics:
  - Accuracy
  - Precision / Recall
  - Confusion matrix

---

### Regression Task: Salary Prediction
- Problem type: Continuous prediction
- Techniques explored:
  - Multiple Linear Regression
  - Interaction terms for key predictors
- Evaluation metrics:
  - R²
  - RMSE
  - Residual diagnostics

---

## Feature Engineering
- Encoding of categorical variables
- Interaction terms between education, language proficiency, and experience
- Filtering and validation of salary observations

---

## Key Findings
- Education level and language proficiency are the strongest predictors across both tasks
- Internship experience improves employment probability more than salary at higher education levels
- Interaction effects provide better predictive performance than single-variable models

---

## Model Performance
- Classification models achieved meaningful improvement over baseline guessing
- Regression models explain a substantial proportion of salary variation, with reduced error when interaction effects are included

---

## Limitations
- Job sector information is incomplete
- Results are predictive.
- Model performance may vary across regions or industries not fully represented in the data

---

## Future Improvements
- Incorporate sector-specific modelling
- Apply regularisation techniques
- Explore non-linear models for salary prediction
- Perform external validation on unseen datasets

---

## Team
Group 9 – Predictive Analytics  
University of Edinburgh

---

## Tools & Technologies
- Python  
- pandas, numpy  
- scikit-learn  
- statsmodels  
- matplotlib / seaborn
