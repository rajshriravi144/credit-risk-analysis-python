# Credit Risk Assessment and Predictive Modelling Using Python

## Project Overview

This independent business analytics project investigates how financial and behavioural indicators can support credit risk assessment. It combines exploratory data analysis, logistic regression modelling, class imbalance handling and cost-based decision analysis.

## Business Problem

Financial institutions must balance the identification of potentially high-risk borrowers against the consequences of incorrectly classifying creditworthy customers. This project investigates how predictive analytics can support that decision-making process.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: South German Credit
- Observations: 1,000 historical credit records
- Selected predictors: 6
- Target variable: Good or bad credit
- Class distribution: 70% good credit and 30% bad credit

Dataset: https://doi.org/10.24432/C5X89F

## Tools and Technologies

Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn and Google Colab.

## Methodology

1. Data collection and preparation
2. Exploratory data analysis
3. Numerical standardisation and categorical encoding
4. Logistic regression modelling
5. Baseline performance comparison
6. Class weighting
7. Five-fold cross-validation
8. Comparative model evaluation
9. Business cost analysis

## Key Findings

- Bad credit borrowers exhibited longer median repayment periods and greater variability in credit amounts.
- Savings categories and historical credit behaviour demonstrated associations with credit outcomes.
- The initial model achieved reasonable overall accuracy but struggled to identify bad credit borrowers.
- Class weighting substantially improved the identification of bad credit cases.

## Model Performance

| Metric | Original Model | Balanced Model |
|---|---:|---:|
| Accuracy | 72.00% | 66.00% |
| Precision | 56.67% | 45.12% |
| Recall | 28.33% | 61.67% |
| F1 Score | 37.78% | 52.11% |
| ROC-AUC | ~0.70 | 0.7017 |

Results are based on a 200-record test dataset.

## Key Outcomes

- Increased recall from 28.33% to 61.67%.
- Reduced missed bad credit cases from 43 to 23.
- Achieved a 46.51% relative reduction in false negatives.
- Achieved a hypothetical classification cost reduction of 29.82% under illustrative cost assumptions.

## Business Implications

The findings demonstrate that overall classification accuracy may not be the most appropriate measure of success in credit risk assessment. Models should be evaluated according to business objectives, financial consequences and the costs of incorrect predictions.

## Reproducing the Analysis

Download the notebook and accompanying dataset. Install the libraries listed in requirements.txt, place the dataset in the notebook's working directory and run the cells sequentially.

## Limitations

The dataset is historical, has a relatively small sample size and contains an oversampled proportion of bad credit cases. The model is an educational prototype and requires independent validation, contemporary financial data and fairness assessment before practical implementation.

## Conclusion

This project demonstrates how descriptive and predictive analytics can be combined with business-oriented evaluation to support financial risk assessment and informed decision-making.

## Dataset Attribution

South German Credit [Dataset]. (2019). UCI Machine Learning Repository. https://doi.org/10.24432/C5X89F

Dataset license: CC BY 4.0.
