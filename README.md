# AI Adoption Analysis

## Overview
This project analyzes factors associated with AI tool adoption among developers using survey data.

## Dataset
The dataset contains survey responses including professional experience, job role, and technical environment.

## Methods
- Data cleaning and preprocessing
- Feature engineering and encoding
- Logistic Regression (final model)
- Random Forest (comparison model)
- Model evaluation (accuracy, precision, recall, F1-score, ROC-AUC)

## Results
- Logistic Regression achieved ~86% accuracy with high recall for AI users
- Random Forest underperformed (~59% accuracy)
- Professional operating system and job role were the strongest predictors

## Files
- `AI_Adoption_Analysis.ipynb`: Main analysis notebook
- .csv and .pdf files used for analysis are left out due to size.
- .csv and .pdf files can be found at https://survey.stackoverflow.com using 2024 data

## Conclusion
The results suggest that technical environment and professional role strongly influence AI adoption, while non-adoption is harder to predict using technical features alone.
