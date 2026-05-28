# 🔬 Breast Cancer Classification — Wisconsin Dataset

Exploratory data analysis on the Wisconsin Breast Cancer dataset to identify patterns that differentiate malignant from benign tumors based on cell nucleus measurements.

## 📋 Dataset
- **Source:** UCI Machine Learning Repository
- **Records:** 569 samples
- **Variables:** Geometric features of cell nuclei (radius, texture, perimeter, area, and others)
- **Target:** Diagnosis (M = Malignant, B = Benign)

## 🔍 Analysis
- Distribution of malignant vs. benign cases (bar chart)
- Comparison of mean nucleus area between diagnoses — hypothesis: malignant cells tend to have larger nuclei
- Density curves for malignant and benign tumors
- Scatter plot of radius vs. area to evaluate visual separation between diagnoses
- Scatter plot of radius vs. texture to explore combined predictive power
- Correlation matrix and heatmap to identify redundant variables

## 📊 Key Findings
- Malignant tumors consistently show greater area, radius, and perimeter than benign ones
- Clear visual separation between diagnoses when plotting radius vs. area confirms strong predictive power
- Radius, perimeter, and area are highly correlated (redundant), while texture provides independent information
- **Next step:** Train a classification model (Logistic Regression, Random Forest) using these variables

## 🛠️ Technologies
![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-green)
![Matplotlib](https://img.shields.io/badge/Matplotlib-red)
![Seaborn](https://img.shields.io/badge/Seaborn-purple)

## 📁 File
| File | Description |
|------|-------------|
| `CancerWisconsin.ipynb` | Full exploratory analysis notebook with markdown documentation |
