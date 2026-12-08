# online-purchase-prediction

## Project Overview
This CPCS433 project compares Random Forest and Logistic Regression for predicting whether an online shopping session will result in a purchase.

## Dataset
We used the Online Shoppers Purchasing Intention dataset from the UCI Machine Learning Repository.

Dataset link: https://doi.org/10.24432/C5F88Q

The original dataset contains 12,330 sessions, 17 input features, and the target variable Revenue. After removing 125 duplicate records, 12,205 sessions remained.

## Requirements
- Python 3
- pandas
- scikit-learn
- matplotlib
- seaborn

## How to Run
1. Download the dataset from the link above.
2. Extract online_shoppers_intention.csv from the downloaded ZIP file.
3. Open the project notebook in Google Colab.
4. Upload the CSV file using the Files panel on the left.
5. Ensure the CSV is located at:
   /content/online_shoppers_intention.csv
6. Run all notebook cells in order from top to bottom.

If any required libraries are missing, install them using:
pip install pandas scikit-learn matplotlib seaborn

## Methodology
- Remove duplicate records.
- Create a stratified 80:20 training–test split.
- Apply IQR capping to browsing-duration features.
- Encode categorical features using One-Hot Encoding.
- Standardize numerical features for Logistic Regression.
- Compare class-weight settings using five-fold stratified cross-validation.
- Evaluate the selected models on the held-out test set.
- Compare performance with and without IQR capping.
- Interpret predictions using permutation importance.

Preprocessing is fitted within the model pipelines to prevent information from the validation or test sets from influencing training.

## Test Results

| Model | Accuracy | Purchase Precision | Purchase Recall | Purchase F1 | ROC AUC |
|---|---:|---:|---:|---:|---:|
| Random Forest | 0.9009 | 0.7574 | 0.5393 | 0.6300 | 0.9226 |
| Logistic Regression | 0.8464 | 0.5058 | 0.8010 | 0.6201 | 0.9091 |

## Dataset Reference
Sakar, C., & Kastro, Y. (2018). Online Shoppers Purchasing Intention Dataset. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q
