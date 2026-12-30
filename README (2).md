# Credit Scoring Model using Logistic Regression

## Project Overview

This project focuses on developing a Machine Learning-based Credit Scoring Model using Logistic Regression to predict whether a customer is a good-loan or bad-loan applicant.

The main objective is to identify potential risky borrowers and support better credit-risk assessment.

## Dataset Information

- Total Records: 3,000
- Input Features: 28
- Target Variable: `TARGET`
- Class 0: Good Loan
- Class 1: Bad Loan

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Matplotlib

## Project Workflow

1. Imported the dataset using Pandas.
2. Removed the customer ID column.
3. Checked and handled missing values using mean imputation.
4. Divided the dataset into 80% training and 20% testing data.
5. Applied StandardScaler for feature scaling.
6. Developed a Logistic Regression classification model.
7. Applied balanced class weights to address class imbalance.
8. Experimented with different classification thresholds.
9. Evaluated model performance using confusion matrix, precision, recall, F1-score and ROC-AUC.

## Model Development

**Algorithm:** Logistic Regression

Two approaches were compared:

- Original Logistic Regression.
- Logistic Regression with balanced class weights.

Threshold tuning was also performed to find a suitable balance between precision and recall.

## Model Performance

### Original Logistic Regression

- Accuracy: 83.33%
- Bad-loan Precision: 0.50
- Bad-loan Recall: 0.13
- Bad-loan F1-score: 0.21

### Balanced Logistic Regression (Threshold 0.5)

- Accuracy: 73%
- Bad-loan Precision: 0.34
- Bad-loan Recall: 0.69
- Bad-loan F1-score: 0.46
- ROC-AUC: 0.7647

### Balanced Logistic Regression (Threshold 0.6)

- Accuracy: 78.5%
- Bad-loan Precision: 0.40
- Bad-loan Recall: 0.56
- Bad-loan F1-score: 0.46

## Key Findings

- Identified class imbalance as a limitation of the original model.
- Improved bad-loan recall from 13% to 69% using balanced class weights at the default threshold.
- Experimented with different prediction thresholds to balance precision and recall.
- Achieved an ROC-AUC score of approximately 0.765.

## How to Run the Project

1. Download or open the project notebook.
2. Upload the dataset to Google Colab or mount Google Drive.
3. Install the required Python libraries.
4. Update the dataset file path.
5. Run all notebook cells to train and evaluate the model.

## Future Improvements

- Experiment with additional classification algorithms.
- Improve feature selection and feature engineering.
- Perform hyperparameter tuning.
- Use validation data for threshold selection and evaluate the final model on an untouched test set.
- Further improve bad-loan detection while maintaining reasonable precision.

## Conclusion

This project demonstrates how Logistic Regression can be used for credit-risk classification. By addressing class imbalance and experimenting with classification thresholds, the model's ability to identify risky borrowers was improved compared with the original model.

## Author

**Guguloth Dinesh**

B.Tech – Chemical Engineering

Indian Institute of Technology Patna