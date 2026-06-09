# Chronic Kidney Disease (CKD) - Exploratory Data Analysis

## Overview

This project performs Exploratory Data Analysis (EDA) on the Chronic Kidney Disease (CKD) dataset to understand patient health attributes, identify missing values, analyze feature distributions, and discover patterns related to kidney disease.

The analysis helps in understanding the dataset before applying machine learning techniques for disease prediction.

---

## Objectives

- Understand the structure of the CKD dataset.
- Identify and analyze missing values.
- Explore numerical and categorical features.
- Detect outliers in medical attributes.
- Study relationships between different variables.
- Prepare the dataset for future machine learning applications.

---

## Dataset Information

The dataset contains various medical attributes such as:

- Age
- Blood Pressure
- Specific Gravity
- Albumin
- Sugar
- Blood Glucose Random
- Blood Urea
- Serum Creatinine
- Sodium
- Potassium
- Hemoglobin
- Packed Cell Volume
- White Blood Cell Count
- Red Blood Cell Count
- Hypertension
- Diabetes Mellitus
- Appetite
- Anemia

### Target Variable

- Classification
  - CKD
  - Not CKD

---

## Project Workflow

### 1. Data Loading
- Import dataset using Pandas.
- Inspect dataset shape and columns.

### 2. Data Cleaning
- Remove unnecessary columns.
- Rename columns for better readability.
- Convert data types where required.
- Check and analyze missing values.

### 3. Exploratory Data Analysis (EDA)

#### Numerical Analysis
- Statistical summary
- Distribution analysis
- Boxplots for outlier detection

#### Categorical Analysis
- Count plots
- Frequency distribution

#### Correlation Analysis
- Correlation heatmap
- Relationship between features

#### Multivariate Analysis
- Pair plots
- Feature interaction visualization

---

## Tools and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

---

## Project Structure

```
Kidney-disease-EDA/
│
├── Kideney-disease-EDA.ipynb
├── kidney_disease.csv
└── README.md
```

---

## Key Insights

- Identified missing values across multiple medical attributes.
- Explored distributions of important health indicators.
- Visualized relationships among features.
- Detected potential outliers in numerical variables.
- Prepared the dataset for future predictive modeling.
---

## License

This project is intended for educational and learning purposes.
