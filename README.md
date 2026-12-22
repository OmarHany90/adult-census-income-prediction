# Adult Census Income Prediction

## Project Overview
This project focuses on predicting whether an individual's annual income exceeds $50K or is $50K or less using Machine Learning classification algorithms.

The project explores multiple classification models, compares their performance, applies hyperparameter tuning, and uses Explainable AI techniques to better understand model predictions.

## Project Objectives
- Analyze and understand the dataset.
- Perform data cleaning and preprocessing.
- Train and compare multiple Machine Learning algorithms.
- Improve model performance through hyperparameter tuning.
- Handle class imbalance.
- Evaluate models using multiple performance metrics.
- Interpret model predictions using SHAP.

## Dataset
The project uses the Adult Census Income dataset.

**Target Variable:**
- `<=50K`: Annual income is $50K or less.
- `>50K`: Annual income exceeds $50K.

## Machine Learning Algorithms

The project implements 15 Machine Learning algorithms:

1. Linear Regression
2. Logistic Regression
3. K-Nearest Neighbors (KNN)
4. Naive Bayes
5. Decision Tree
6. Random Forest
7. Support Vector Machine (SVM)
8. AdaBoost
9. Gradient Boosting
10. HistGradientBoosting
11. Multi-Layer Perceptron (MLP)
12. XGBoost
13. CatBoost
14. LightGBM
15. Extra Trees

## Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis (EDA)
3. Data Visualization
4. Data Cleaning
5. Data Preprocessing
6. Model Training
7. Hyperparameter Tuning
8. Handling Class Imbalance
9. Feature Selection and Feature Importance
10. Model Evaluation and Comparison
11. SHAP Explainability
12. Final Model Selection

## Model Evaluation

Models are evaluated using several metrics, including:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC
- PR-AUC
- Balanced Accuracy
- Matthews Correlation Coefficient (MCC)
- Cohen's Kappa

## Best Model

**Selected Model: XGBoost (Tuned)**

The selected model achieved the following results on the test evaluation:

| Metric | Score |
|---|---:|
| Accuracy | 86.56% |
| Precision | 70.06% |
| Recall | 76.63% |
| F1-Score | 73.20% |
| ROC-AUC | 93.29% |
| PR-AUC | 84.15% |

The decision threshold was optimized to 0.385.

## Technologies and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- CatBoost
- LightGBM
- SHAP
- Imbalanced-learn

## Project Structure

```text
adult-census-income-prediction/
│
├── Adult_census_final3.ipynb
└── README.md
```

## Conclusion

This project demonstrates a complete Machine Learning classification workflow, from data exploration and preprocessing to model training, optimization, evaluation, and explainability.

It provides practical experience in comparing different Machine Learning algorithms and selecting a suitable model based on evaluation results.
