Credit Card Fraud Detection using Logistic Regression 

A simple, beginner-friendly Machine Learning mini-project that predicts whether a credit card transaction is Normal or Fraudulent using Python and Logistic Regression.

Project Overview

Credit card fraud costs financial institutions billions of dollars annually. This project demonstrates how to build a binary classification model using Logistic Regression to flag suspicious transactions based on features like transaction amount, merchant ID, transaction type, and location.

Dataset Structure

The project uses a custom dataset (cc_dataset.csv) with the following attributes:
Amount: The monetary value of the transaction.
MerchantID: Unique identifier for the merchant (Categorical -> Encoded).
TransactionType: Mode of transaction (e.g., Online, POS, ATM) (Categorical -> Encoded).
Location: The city where the transaction took place (Categorical -> Encoded).

IsFraud (Target): 0 for a Normal transaction, 1 for a Fraudulent transaction.

Tech Stack & Libraries

Language: Python 
Libraries:
pandas & numpy — Data loading and preprocessing.
scikit-learn — Model training, dataset splitting, and evaluation metrics.
matplotlib & seaborn — Future data visualizations.

Project Workflow

Data Preprocessing: Converted categorical text columns (TransactionType, Location, MerchantID) into numerical codes so the machine learning model can understand them.
Data Splitting: Divided the data into 80% Training (to teach the model) and 20% Testing (to evaluate the model).
Model Training: Trained a Logistic Regression classifier using scikit-learn.
Testing & Evaluation: Tested the model using accuracy, a confusion matrix, and a classification report.
Live Prediction: Passed a brand new transaction through the trained model to predict its legitimacy in real-time.

Performance & Results

The model was tested on a sample test set and achieved perfect classification metrics:
Model Accuracy: 100% (1.0)

Confusion Matrix:
Plaintext
[[6 0]   <-- 6 Normal transactions correctly predicted
 [0 4]]  <-- 4 Fraudulent transactions correctly predicted
 
Classification Report:
Precision: 1.00 (No false alarms)
Recall: 1.00 (Caught 100% of the frauds in the test set)
F1-Score: 1.00

Live Testing Output

When tested with a custom high-value transaction (Amount: 85000):
Output: Fraudulent Transaction Detected


Conclusion & Future Scope

This project successfully shows how Logistic Regression can be used for fraud detection. While it got 100% accuracy on this sample dataset, real-world datasets are massive and highly imbalanced.

Future Improvements: * Test on larger datasets (like the Kaggle Credit Card Fraud dataset).
Handle highly imbalanced data using techniques like SMOTE (Synthetic Minority Over-sampling Technique).
Compare results with other algorithms like Random Forest or Decision Trees.
