
# 🚨 Risk Alert Classifier
### Predicting High-Risk Banking Customers Using Machine Learning

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Classification-orange)
![Scikit Learn](https://img.shields.io/badge/Scikit--learn-ML-yellow?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Completed-success)

[![GitHub Profile](https://img.shields.io/badge/GitHub-My%20Profile-181717?logo=github)](https://github.com/arsalanmohd13482-blip)

---

## 📌 Project Overview

Can machine learning help banks identify risky customers before
financial losses occur?

This project develops a classification pipeline to identify
high-risk customers based on their demographic, financial,
transactional and credit-related information.

The primary focus is handling imbalanced data, comparing
classification algorithms and selecting a model that prioritises
the detection of high-risk customers.

**Business Scenario:** Digital Banking / Financial Risk Analytics

**Target Variable:** `risk_status`
- `0` — Low Risk
- `1` — High Risk

---

## 🎯 Project Objectives

- Identify customers with potentially high-risk behaviour.
- Investigate class imbalance and its impact on classification.
- Implement multiple classification algorithms.
- Apply sampling techniques to improve minority-class detection.
- Evaluate models using advanced classification metrics.
- Optimise model hyperparameters.
- Select a final model based on business requirements.

---

## 📂 Project Workflow

1. Data Loading and Understanding
2. Exploratory Data Analysis
3. Missing Value Analysis
4. Feature Engineering
5. Outlier Detection and Handling
6. Data Encoding and Scaling
7. KNN Imputation
8. Baseline Logistic Regression
9. Imbalanced Data Handling
10. Decision Tree and Random Forest
11. Hyperparameter Tuning
12. ROC Curve and AUC Analysis
13. Final Model Selection

---

## 🛠️ Tech Stack

| Category | Tools |
|---|---|
| Language | Python |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Imbalanced Learning | Imbalanced-learn |
| Statistical Tools | SciPy |
| Environment | Jupyter Notebook |

### Machine Learning Algorithms

- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

### Sampling Techniques

- Random Under-Sampling
- Random Over-Sampling
- SMOTE
- ADASYN

### Optimization Techniques

- RandomizedSearchCV
- GridSearchCV
- Stratified 5-Fold Cross-Validation

---

## 📊 Dataset Information

The dataset contains **4,600 customer records**.

| Description | Value |
|---|---:|
| Total Customers | 4,600 |
| Low-Risk Customers | 4,043 |
| High-Risk Customers | 557 |
| High-Risk Percentage | 12.11% |
| Training Records | 3,680 |
| Testing Records | 920 |

The input variables include customer demographics,
credit scores, missed payments, credit utilisation,
transaction activity and account information.

---

## 📈 Model Evaluation Results

### Logistic Regression

| Metric | Test Result |
|---|---:|
| Accuracy | 1.0000 |
| Precision | 1.0000 |
| Recall | 1.0000 |
| F1-Score | 1.0000 |

### Random Forest

| Metric | Test Result |
|---|---:|
| Accuracy | 0.9978 |
| Precision | 0.9910 |
| Recall | 0.9910 |
| F1-Score | 0.9910 |
| ROC-AUC | 0.9999 |

### Final Selected Model: Logistic Regression + SMOTE

| Evaluation | Result |
|---|---:|
| High-Risk Customers Detected | 111 / 111 |
| Missed High-Risk Customers | 0 |
| False Alarms | 1 |
| False Alarms Among Low-Risk Customers | 1 / 809 |

**Important:** These are the results reported by the supplied
notebook on its particular train-test split. They are not
guaranteed production performance.

The notebook's five-fold CV table and final model-selection
output contain a discrepancy in the reported recall tie for
SMOTE. This should be resolved before treating that CV
comparison as definitive.

---

## 🔍 Key Business Insights

The notebook identifies several important risk indicators:

- Average late-payment days
- Missed payments during the last 12 months
- Credit utilisation ratio
- Failed login attempts
- Cash advance frequency
- Credit score

These features help explain the relationship between
customer financial behaviour and risk classification.

**Business interpretation:** Missing a genuinely high-risk
customer can be more expensive than generating an additional
false alert. Therefore, recall is particularly important
for this business scenario.

---

## 📷 Results and Visualizations

Add your actual notebook-generated screenshots here.

### 1. Class Distribution
[Class Distribution](https://github.com/arsalanmohd13482-blip/Risk_Alert_Classifier/blob/6b76c4480472287a5a860c485bc64be2c620cd5f/Class_distribution.png
)

### 2. Confusion Matrix
[Confusion Matrix](https://github.com/arsalanmohd13482-blip/Risk_Alert_Classifier/blob/6b76c4480472287a5a860c485bc64be2c620cd5f/Confusion_matrix_baseline.png)

### 3. Model Comparison
[Model Comparison](https://github.com/arsalanmohd13482-blip/Risk_Alert_Classifier/blob/6b76c4480472287a5a860c485bc64be2c620cd5f/Decision_tree%20VS%20Random_Forest.png)

### 4. ROC Curve
[ROC Curve](https://github.com/arsalanmohd13482-blip/Risk_Alert_Classifier/blob/6b76c4480472287a5a860c485bc64be2c620cd5f/Roc_curves.png)

> Replace the image paths with your actual saved plots.

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/arsalanmohd13482-blip/Risk-Alert-Classifier.git
cd Risk-Alert-Classifier
```

Install the required libraries:

```bash
pip install pandas numpy matplotlib scikit-learn scipy openpyxl imbalanced-learn
```

### Required Dataset

Place the dataset in the same directory as the notebook:

`Risk_Alert_Classifier_Dataset_4600.xlsx`

The dataset must be available locally before execution.

---

## ▶️ Usage

1. Open `Risk_Alert_Classifier.ipynb` in Jupyter Notebook.
2. Make sure the dataset is in the correct directory.
3. Install the required dependencies.
4. Select **Kernel → Restart and Run All**.
5. Review the evaluation tables and generated visualizations.

The notebook also saves generated charts in a `plots/`
directory.

---

## 📁 Repository Structure

```text
Risk-Alert-Classifier/
│
├── Risk_Alert_Classifier.ipynb
├── Risk_Alert_Classifier_Dataset_4600.xlsx
├── README.md
│
├── plots/
│   ├── class_distribution.png
│   ├── confusion_matrix.png
│   ├── model_comparison.png
│   └── roc_curve.png
│
└── documentation/
    └── Risk_Alert_Classifier_Project_Expansion.pdf
```

---

## 💡 Learning Outcomes

Through this project, I explored:

- Practical classification workflows.
- Imbalanced dataset handling.
- KNN-based missing value imputation.
- Feature engineering and outlier analysis.
- Classification performance metrics.
- Cross-validation and hyperparameter tuning.
- ROC-AUC-based model evaluation.
- Business-oriented model selection.

---

## 👨‍💻 GitHub Profile

Explore my other data analytics and machine learning projects:

[GitHub Profile](https://github.com/arsalanmohd13482-blip)

---

**Project Focus:** Machine Learning | Classification |
Financial Risk Analytics | Predictive Modelling
