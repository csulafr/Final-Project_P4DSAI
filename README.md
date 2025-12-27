# Final-Project_P4DSAI

Comparative analysis of machine learning model stability across multiple benchmark datasets.

## Group Members

- Cut Sula Fhatia Rahma (2208107010048)
- Zahra Zafira (2208107010040)

## Overview

This project evaluates six classical ML algorithms (SVM, KNN, Random Forest, Logistic Regression, Naive Bayes, Decision Tree) across four datasets to assess both accuracy and stability.

## Key Features

- **Multi-metric evaluation**: Accuracy, stability scores, CV, and rankings
- **Cross-dataset analysis**: Spearman correlation between dataset pairs
- **Feature stability**: Jaccard and Kuncheva indices
- **Statistical rigor**: 10-fold stratified cross-validation

## Datasets

- Banknote Authentication (n=1,372, features=4)  
- Breast Cancer Wisconsin (n=569, features=30)  
- Iris (n=150, features=4)  
- Wine (n=178, features=13)  

## Main Results

| Model | Mean Rank | Std Dev |
|-------|-----------|---------|
| SVM | 1.5 | 1.00 |
| KNN | 3.0 | 1.41 |
| Random Forest | 3.0 | 1.63 |
| Logistic Regression | 3.5 | 1.29 |
| Naive Bayes | 4.5 | 1.29 |
| Decision Tree | 5.5 | 1.00 |

**Key Finding:** SVM achieves best performance-stability balance (rank 1.5, stability $>0.95$)

## Installation
### 1. Setup Environment

Pastikan Python sudah terinstal.  
Buat virtual environment :

```bash
python3 -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows
```

### 2. Install Requirements

Install requirement.txt

```bash
pip install -r rerequirements.txt
```

### 3. Jalankan File ipynb
