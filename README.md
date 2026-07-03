# Wine Quality Prediction: Comparative Machine Learning Study

## Project Overview

This project presents a comparative machine learning study on predicting wine quality using physicochemical attributes. Two publicly available datasets containing **Red Wine** and **White Wine** samples were analyzed to evaluate and compare the performance of two classification algorithms:

- Logistic Regression (Baseline Model)
- Random Forest (Tree-Based Ensemble Model)

The primary objective of this study is to identify:

1. Which wine dataset is easier to predict.
2. Which machine learning model performs better.
3. Which wine quality classes are most difficult to classify.

---

## Problem Statement

Wine quality prediction is a multi-class classification problem where the goal is to predict the quality score of a wine sample based on its chemical properties.

This study performs a comparative analysis on both Red and White wine datasets using identical preprocessing, train-test split, and evaluation metrics to ensure a fair comparison.

---

## Dataset Information

Two datasets were used:

- **Red Wine Dataset**
- **White Wine Dataset**

Each record represents a wine sample characterized by laboratory-measured chemical properties.

### Features

The datasets contain the following 11 numerical features:

1. Fixed Acidity
2. Volatile Acidity
3. Citric Acid
4. Residual Sugar
5. Chlorides
6. Free Sulfur Dioxide
7. Total Sulfur Dioxide
8. Density
9. pH
10. Sulphates
11. Alcohol

### Target Variable

- **quality** → Wine quality rating (Multi-class classification target)

---

## Project Workflow

The project follows the below workflow:

### Task 1: Data Loading and Inspection

- Load Red and White wine datasets
- Inspect dataset shape
- Verify target variable
- Display first few records

### Task 2: Data Quality Analysis

- Missing value analysis
- Duplicate record analysis
- Class distribution analysis
- Comparative imbalance analysis

### Task 3: Data Preparation

- Feature and target separation
- Stratified train-test split
- Distribution preservation validation

### Task 4: Logistic Regression Model

- StandardScaler + Logistic Regression Pipeline
- Model evaluation

### Task 5: Random Forest Model

- Random Forest model training
- Comparative evaluation

### Task 6: Comparative Performance Analysis

Comparison based on:

- Accuracy
- Macro F1-score
- Confusion Matrix
- Classification Report

### Task 7: Final Comparative Conclusion

- Best dataset
- Best model
- Most challenging classes
- Future improvement recommendations

---

## Technologies Used

| Category | Tools/Libraries |
|-----------|----------------|
| Programming Language | Python 3.x |
| Notebook Environment | Jupyter Notebook / PyCharm |
| Data Manipulation | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-Learn |

---

## Machine Learning Models

### 1. Logistic Regression

A baseline linear classification algorithm used for multi-class classification.

Pipeline:

```python
Pipeline([
    ('scaler', StandardScaler()),
    ('model', LogisticRegression(max_iter=5000))
])
```

### 2. Random Forest

An ensemble tree-based algorithm consisting of multiple decision trees.

```python
RandomForestClassifier(
    n_estimators=300,
    random_state=42
)
```

---

## Evaluation Metrics

The following evaluation metrics were used:

- Accuracy
- Macro F1-Score
- Confusion Matrix
- Classification Report
  - Precision
  - Recall
  - F1-score

---

## Experimental Results

| Dataset | Model | Accuracy | Macro F1-Score |
|----------|------------------------|-----------|----------------|
| Red Wine | Logistic Regression | 59.06% | 0.2776 |
| Red Wine | Random Forest | **68.13%** | **0.4094** |
| White Wine | Logistic Regression | 54.90% | 0.2367 |
| White Wine | Random Forest | **67.24%** | **0.4222** |

---

## Key Findings

### Which dataset was easier to predict?

The **Red Wine dataset** was easier to predict because it achieved the highest overall accuracy and contains fewer quality classes.

### Which model performed better?

The **Random Forest model** outperformed Logistic Regression on both datasets due to its ability to capture complex non-linear relationships.

### Which classes were hardest to predict?

Quality classes:

- 3
- 8
- 9

were the most difficult to predict due to severe class imbalance and overlapping feature distributions.

---

## Future Improvements

Potential improvements include:

- Hyperparameter Tuning
- Feature Engineering
- Class Balancing Techniques
- Converting the problem into Low/Medium/High quality classes

---

## Project Structure

```text
Wine_Quality_Assignment/
│
├── winequality-red.csv
├── winequality-white.csv
├── Wine_Quality_Assignment.ipynb
├── README.md
└── requirements.txt
```

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

or open the notebook directly in PyCharm.

---

## Requirements

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

## Author

**Biplab**  
Solution Architect | AI/ML Upskilling Professional

---

## License

This project is developed as part of an academic upskilling assignment for educational purposes only.