# Breast Cancer Classification using Gaussian Naive Bayes

## Overview
This project applies a Gaussian Naive Bayes machine learning model to classify breast tumors as benign or malignant using the Breast Cancer Wisconsin (Diagnostic) dataset.

## Dataset
- Source: UCI / scikit-learn Breast Cancer Wisconsin Dataset
- Features: Continuous measurements derived from digitized images of breast masses
- Target: Binary classification (Benign vs Malignant)

## Methodology
- Data loading and exploration
- Train–test split with stratification
- Feature standardization
- Gaussian Naive Bayes model training
- Model evaluation using accuracy, precision, recall, F1-score, and ROC-AUC

## Results
- Accuracy: **92%**
- ROC-AUC: **0.989**
- Strong class-balanced performance with high discriminatory power

## Tools & Libraries
- Python
- NumPy, Pandas
- scikit-learn
- Matplotlib, Seaborn
- Google Colab

## Key Takeaway
Despite its simplicity and strong independence assumptions, Gaussian Naive Bayes demonstrated excellent performance, highlighting its effectiveness as a baseline model for medical classification tasks.
