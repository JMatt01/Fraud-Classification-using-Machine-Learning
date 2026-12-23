# Financial Fraud Detection Using Machine Learning

## Confusion Matrices

![Confusion Matrices - Random Forest, XGBoost, and LightGBM](Confusion%20Matrices.png)

*Figure 1: Confusion matrices comparing Random Forest, XGBoost, and LightGBM.*

## Project Overview

This project explores the application of machine learning algorithms to classify financial transactions as fraudulent or legitimate.

Using a synthetic financial transaction dataset containing 50,000 transactions, three machine learning models were trained and evaluated:

- Random Forest
- XGBoost
- LightGBM

A key focus of this project was investigating unusually high model accuracy, identifying potential data leakage, and evaluating the challenges associated with fraud detection.

The project highlights why accuracy alone is insufficient for evaluating fraud detection systems and demonstrates the importance of precision, recall, and confusion matrices.

## Project Objectives

- Explore financial transaction data and identify patterns associated with fraudulent activity.
- Investigate potential data leakage and remove problematic features.
- Train machine learning models to classify fraudulent and legitimate transactions.
- Compare Random Forest, XGBoost, and LightGBM.
- Evaluate model performance using accuracy, precision, recall, and F1-score.
- Investigate the trade-off between detecting fraudulent transactions and minimising false positives.

## Dataset Overview

The project uses a synthetic financial transaction dataset containing 50,000 transactions.

### Class Distribution

| Transaction Type | Count | Percentage |
|---|---:|---:|
| Legitimate (0) | 33,933 | 67.87% |
| Fraudulent (1) | 16,067 | 32.13% |
| **Total** | **50,000** | **100%** |

The dataset contains approximately 2.11 legitimate transactions for every fraudulent transaction.

Although the dataset is moderately imbalanced, the distribution is not as extreme as that commonly encountered in real-world fraud detection.

This makes it important to evaluate model performance using multiple classification metrics rather than relying solely on accuracy.

## Methodology

### 1. Exploratory Data Analysis

Exploratory Data Analysis (EDA) was performed to understand the dataset's structure, features, and class distribution.

The analysis focused on:

- Examining the distribution of fraudulent and legitimate transactions.
- Identifying potentially useful predictive features.
- Investigating relationships between transaction characteristics and fraud labels.
- Identifying features that could introduce data leakage.

### 2. Data Leakage Investigation

Initial model evaluation produced unusually high classification accuracy, raising concerns about potential data leakage.

Further investigation identified the **Risk Score** feature as a potential source of target leakage.

In the synthetic dataset, Risk Score was observed to perfectly separate fraudulent and legitimate transactions.

This raised concerns that models could rely heavily on this feature rather than learning more generalisable patterns associated with fraudulent behaviour.

To reduce this risk, the following features were excluded before retraining:

| Feature | Reason for Removal |
|---|---|
| Risk Score | Perfectly separated the fraud classes, raising concerns about potential target leakage. |
| Transaction ID | Unique transaction identifier with limited generalisable predictive value. |
| User ID | User identifier excluded to reduce reliance on identity-specific patterns. |

Removing these features allowed the models to be evaluated using the remaining transaction characteristics.

### 3. Model Training

Three machine learning algorithms were trained and compared.

#### Random Forest

Random Forest is an ensemble learning algorithm that combines multiple decision trees to generate predictions.

It can capture nonlinear relationships and interactions between features.

#### XGBoost

XGBoost is a gradient boosting algorithm that builds decision trees sequentially, with each new tree attempting to improve the predictions of the existing ensemble.

#### LightGBM

LightGBM is a gradient boosting framework designed for computational efficiency and effective training on structured datasets.

### 4. Model Evaluation

The models were evaluated using the following classification metrics:

- **Accuracy:** Proportion of all transactions correctly classified.
- **Precision:** Proportion of predicted fraudulent transactions that were actually fraudulent.
- **Recall:** Proportion of actual fraudulent transactions successfully identified.
- **F1-Score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Breakdown of correct and incorrect predictions for each class.

Particular attention was given to fraud precision and recall because fraud detection involves balancing two competing objectives:

1. Detecting as many fraudulent transactions as possible.
2. Minimising false fraud alerts for legitimate transactions.

## Model Performance

### Model Comparison

The following results were calculated from the confusion matrices, treating fraudulent transactions as the positive class (1).

| Metric | Random Forest | XGBoost | LightGBM |
|---|---:|---:|---:|
| Accuracy | 87.77% | 87.69% | 87.71% |
| Fraud Precision | 100.00% | 99.57% | 99.67% |
| Fraud Recall | 61.93% | 61.97% | 61.97% |
| Fraud F1-Score | 76.49% | 76.43% | 76.46% |
| False Positives | 0 | 13 | 10 |
| False Negatives | 1,835 | 1,833 | 1,833 |

### Confusion Matrices

![Confusion Matrices](images/confusion_matrices.png)

*Figure 1: Confusion matrices comparing Random Forest, XGBoost, and LightGBM.*

### Random Forest

Random Forest achieved an overall accuracy of **87.77%**.

**Key Results:**

- Accuracy: 87.77%
- Fraud Precision: 100.00%
- Fraud Recall: 61.93%
- False Positives: 0
- False Negatives: 1,835

The model correctly identified 2,985 fraudulent transactions out of 4,820 actual fraud cases.

Its perfect fraud precision indicates that every transaction predicted as fraudulent was genuinely fraudulent in the evaluation dataset.

However, its recall of 61.93% means that approximately 38.07% of fraudulent transactions were missed.

This demonstrates a key limitation: although the model avoids false fraud alerts, it fails to identify a substantial proportion of fraudulent transactions.

### XGBoost

XGBoost achieved an overall accuracy of **87.69%**.

**Key Results:**

- Accuracy: 87.69%
- Fraud Precision: 99.57%
- Fraud Recall: 61.97%
- False Positives: 13
- False Negatives: 1,833

XGBoost correctly identified 2,987 fraudulent transactions.

Compared with Random Forest, it detected two additional fraud cases but incorrectly classified 13 legitimate transactions as fraudulent.

This represents a small improvement in fraud recall at the expense of precision.

Overall, XGBoost demonstrated performance very similar to Random Forest.

### LightGBM

LightGBM achieved an overall accuracy of **87.71%**.

**Key Results:**

- Accuracy: 87.71%
- Fraud Precision: 99.67%
- Fraud Recall: 61.97%
- False Positives: 10
- False Negatives: 1,833

LightGBM correctly identified 2,987 fraudulent transactions, matching XGBoost's fraud detection performance.

However, LightGBM generated only 10 false positives compared with XGBoost's 13.

This resulted in slightly higher precision and accuracy than XGBoost.

Overall, LightGBM provided a marginally better balance between fraud detection and false positives than XGBoost at the evaluated classification threshold.

## Key Findings

### 1. Potential Data Leakage Can Produce Misleading Results

Initial model evaluation produced unusually high classification performance.

Further investigation identified Risk Score as a feature that perfectly separated fraudulent and legitimate transactions in the synthetic dataset.

This raised concerns about potential target leakage.

Removing the feature helped evaluate whether the remaining transaction characteristics could support fraud classification.

This highlights the importance of investigating unusually strong model performance rather than assuming that high accuracy indicates successful learning.

### 2. High Precision Does Not Guarantee High Fraud Detection

All three models achieved fraud precision above 99%.

However, their fraud recall remained approximately 62%.

This means that although their fraud predictions were highly reliable, the models missed approximately 38% of actual fraudulent transactions
