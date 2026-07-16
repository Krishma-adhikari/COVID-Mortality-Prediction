# COVID Mortality Prediction

This project predicts COVID-19 mortality risk using machine learning techniques applied to patient clinical data. It combines both **unsupervised learning** and **supervised learning** to improve predictive performance and provide interpretable results.

## Project Overview

- Performed data preprocessing and feature engineering.
- Applied **K-Means clustering** as an unsupervised learning technique to identify patient risk groups.
- Used the generated risk cluster as an additional feature for prediction.
- Trained and compared supervised machine learning models, including:
  - Logistic Regression
  - Random Forest
  - Gradient Boosting
- Evaluated model performance using standard classification metrics.
- Interpreted the Logistic Regression model using **SHAP (SHapley Additive Explanations)** to understand feature contributions.

## Features

- **Data Preprocessing**: Data cleaning and feature engineering.
- **Unsupervised Learning**: K-Means clustering to identify patient risk groups.
- **Supervised Learning**: Logistic Regression, Random Forest, and Gradient Boosting models for mortality prediction.
- **Model Evaluation**: Performance assessment using classification metrics.
- **Interpretability**: SHAP-based feature importance and model explanation.

## Requirements

- Python 3.7+
- Dependencies listed in `requirements.txt`:
  - numpy
  - pandas
  - matplotlib
  - scikit-learn
  - shap
  - joblib

## Installation

1. Clone the repository:

```bash
git clone https://github.com/Krishma-adhikari/COVID-Mortality-Prediction.git
cd COVID-Mortality-Prediction
```

2. Install the required packages:

```bash
pip install -r requirements.txt
```

3. Open and run the Jupyter notebook:

```bash
jupyter notebook COVID_Mortality_Prediction.ipynb
```

# Author
Krishma Adhikari
