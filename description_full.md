# Loan Approval Prediction

**Dataset:** `loan_approval_dataset_1250.csv` (1250 synthetic rows)

## Project Overview
This project predicts whether a loan application will be **Approved** or **Rejected** using supervised machine learning models.
The dataset contains applicant financial and demographic features such as income, assets, credit score and employment status.

## Columns
- `loan_id` - Unique id for application
- `no_of_dependents` - Number of dependents
- `education` - Graduate / Not Graduate
- `self_employed` - Yes / No
- `income_annum` - Annual income (in INR)
- `loan_amount` - Loan amount requested (in INR)
- `loan_term` - Loan term (months)
- `cibil_score` - Credit score (approx. range 300-900)
- `residential_assets_value`, `commercial_assets_value`, `luxury_assets_value`, `bank_asset_value` - Asset values (INR)
- `loan_status` - Target: Approved / Rejected

## Notebook (`Loan_Approval_Prediction.ipynb`)
The notebook includes:
1. Loading the dataset and basic EDA (head, describe, missing values)
2. Visualizations (bar charts, boxplots, violin plots, correlation heatmap)
3. Preprocessing:
   - Label encoding categorical variables (`education`, `self_employed`, `loan_status`)
   - Handling outliers and scaling (example shown)
4. Model building:
   - Decision Tree Classifier
   - Random Forest Classifier
   - Model evaluation: accuracy, classification report, confusion matrix, ROC-AUC
5. Saving model and conclusions

---
*Generated on 2025-12-10T21:33:48.813796 UTC*
