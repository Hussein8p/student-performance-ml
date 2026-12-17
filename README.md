# Student Performance Machine Learning Assignment

Practical assignment implementing three machine learning approaches on the UCI Student Performance dataset (Mathematics).

## Overview

This project demonstrates the use of supervised and unsupervised learning techniques to analyze and predict student academic performance. The work covers data preparation, linear regression, logistic regression, and K-Means clustering.

## Dataset

- **Source**: [UCI Machine Learning Repository – Student Performance](https://archive.ics.uci.edu/dataset/320/student+performance)
- **File used**: `student-mat.csv` (Mathematics course)
- **Size**: 395 students × 33 features
- **Target variables**: Final grade (G3) and Pass/Fail classification

## Models Implemented

| Model                  | Type              | Purpose                                      | Key Result          |
|------------------------|-------------------|----------------------------------------------|---------------------|
| Linear Regression      | Supervised        | Predict final grade (G3)                     | R² = 0.782         |
| Logistic Regression    | Supervised        | Classify Pass (≥10) vs Fail (<10)            | Accuracy ≈ 90%     |
| K-Means Clustering     | Unsupervised      | Group students by study habits & performance | 3 distinct clusters|

## Key Findings

- **Linear Regression**: The model explains about 78% of the variance in final grades using earlier grades (G1, G2), study time, absences, and failures.
- **Logistic Regression**: Achieved high accuracy in predicting whether a student would pass or fail.
- **Clustering**: Identified three groups of students with clear differences in previous grades, failures, and study habits.

## Features Used

Main predictors across models:
- G1 (first period grade)
- G2 (second period grade)
- studytime
- absences
- failures

## How to Run

1. Open the notebook in Google Colab (recommended).
2. Upload the `student-mat.csv` file when prompted, or modify the path if using Google Drive.
3. Run all cells from top to bottom.

## Tools & Libraries

- Google Colab
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib / Seaborn

## Repository Contents

- `Student_Performance_ML_Assignment.ipynb` – Full notebook with code, outputs, visualizations, and interpretations

---

*Academic practical assignment focused on understanding the differences between regression, classification, and clustering approaches.*
