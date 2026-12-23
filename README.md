# Fraud Classification

## Project Overview

This project explores the use of machine learning to classify financial transactions as fraudulent or legitimate. Using a synthetic transaction dataset, multiple classification models were trained and evaluated to understand their ability to identify fraudulent activity.

A key part of the project involved investigating suspiciously high model accuracy, identifying potential data leakage, and evaluating how class imbalance affects fraud detection performance.

## Objectives

- Explore transaction data and identify patterns associated with fraudulent activity.
- Train machine learning models to classify fraudulent and legitimate transactions.
- Identify and address potential data leakage.
- Compare the performance of different classification algorithms.
- Evaluate the trade-off between detecting fraud and avoiding false positives.

## Methodology

### 1. Data Exploration and Preparation

The synthetic transaction dataset was explored to understand its features, class distribution, and potential predictors of fraudulent activity.

Data preparation involved reviewing feature relevance and identifying columns that could introduce data leakage or fail to generalise to unseen transactions.

### 2. Data Leakage Investigation

Initial model evaluation produced suspiciously high accuracy, suggesting that some features might reveal the fraud label directly.

Further feature evaluation identified **Risk Score** as a potential source of data leakage. In this synthetic dataset, the risk score perfectly predicted the fraud label. This near-perfect relationship could allow models to learn the target label rather than meaningful patterns associated with fraudulent behaviour.

The following columns were removed before retraining:

- **Risk Score:** Perfectly predicted the fraud label in the synthetic dataset, indicating potential data leakage.
- **Transaction ID:** Unique identifier that does not provide generalisable predictive information.
- **User ID:** Unique identifier that does not provide generalisable predictive information.

### 3. Model Training

Three machine learning algorithms were trained and evaluated:

- **Random Forest:** An ensemble learning algorithm that combines multiple decision trees to make predictions.
- **XGBoost:** A gradient boosting algorithm that builds trees sequentially, improving predictions by learning from previous errors.
- **LightGBM:** A gradient boosting framework designed for efficient model training and handling larger datasets.

### 4. Model Evaluation

The models were evaluated using classification metrics, including:

- **Accuracy:** Overall proportion of correctly classified transactions.
- **Precision:** Proportion of transactions predicted as fraudulent that were actually fraudulent.
- **Recall:** Proportion of actual fraudulent transactions correctly identified by the model.

Particular attention was given to fraud precision and recall, as identifying fraudulent transactions while minimising false positives is an important challenge in fraud detection.

## Model Performance

### Random Forest

The Random Forest model achieved an overall accuracy of **0.88**.

Key results:

- **Accuracy: 0.88**
- **Fraud Precision: 1.00**
- **Fraud Recall: 0.38**
- **Legitimate Transaction Recall: 1.00**

The model demonstrated perfect precision for fraud predictions, meaning transactions classified as fraudulent were correctly identified in the evaluation results.

However, its fraud recall was considerably lower at 0.38. This means the model identified only 38% of actual fraud cases, missing the remaining 62%.

The results suggest a conservative classification approach: the model avoids false fraud alerts but misses a substantial proportion of fraudulent transactions.

### XGBoost

XGBoost was evaluated as an alternative to Random Forest to determine whether gradient boosting could improve fraud detection.

Its performance was similar to Random Forest, suggesting that changing the classification algorithm alone did not substantially improve the results.

### LightGBM

LightGBM was also tested to compare another gradient boosting approach.

Its performance was similarly close to the other models. The consistent results suggest that the limitations may be more closely related to the dataset's feature structure and class imbalance than the choice of algorithm.

## Key Findings

- Initial model accuracy was suspiciously high, highlighting the importance of investigating potential data leakage.
- Risk Score perfectly predicted the fraud label in the synthetic dataset and was removed before retraining.
- Transaction ID and User ID were removed because they are unique identifiers that do not provide meaningful generalisable predictive information.
- Random Forest achieved 0.88 accuracy and 1.00 fraud precision, but only 0.38 fraud recall.
- XGBoost and LightGBM produced similar performance to Random Forest.
- The models demonstrated high precision but relatively low fraud recall, prioritising fewer false positives over identifying a larger proportion of fraudulent transactions.

## Conclusion

The three models achieved similar performance, demonstrating that strong overall accuracy and precision do not necessarily translate into effective fraud detection.

The Random Forest model achieved perfect fraud precision but only 0.38 fraud recall, meaning it identified 38% of actual fraud cases while missing the remaining 62%.

The consistency across Random Forest, XGBoost and LightGBM suggests that the dataset's feature structure and class imbalance may be more influential limitations than the choice of algorithm.

Further improvements could focus on addressing class imbalance, exploring feature engineering techniques, and experimenting with classification thresholds to improve fraud recall while maintaining an acceptable level of precision.

## Tools & Technologies

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Machine Learning:** Scikit-learn, Random Forest, XGBoost, LightGBM
- **Visualisation:** Matplotlib, Seaborn
- **Environment:** Jupyter Notebook

## Project Focus

Fraud Detection · Binary Classification · Exploratory Data Analysis · Data Leakage · Imbalanced Data · Ensemble Learning · Model Evaluation
