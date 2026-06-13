# Environmental Health Risk Assessment Using Machine Learning

## Overview

Environmental conditions and lifestyle habits play a significant role in respiratory health. This project focuses on developing a machine learning-based system that analyzes demographic, behavioral, and environmental factors to estimate an individual's respiratory wellness score.

The objective is to leverage data-driven techniques to identify patterns affecting respiratory health and provide predictive insights that can assist researchers, healthcare professionals, and public health organizations in understanding the impact of environmental exposure on respiratory conditions.

The project implements a complete machine learning workflow including data preprocessing, exploratory data analysis, feature engineering, model development, hyperparameter optimization, and performance evaluation.

---

## Problem Statement

Respiratory disorders are often influenced by a combination of environmental and personal lifestyle factors. Identifying how these variables interact can help in early risk assessment and preventive healthcare planning.

This project aims to build predictive models capable of estimating respiratory wellness indicators using environmental and demographic data, thereby enabling proactive health monitoring and data-driven decision-making.

---

## Project Goals

* Analyze environmental and lifestyle factors affecting respiratory wellness.
* Develop predictive machine learning models for health score estimation.
* Compare the performance of multiple regression algorithms.
* Identify key contributors influencing respiratory health outcomes.
* Create a scalable and reproducible machine learning pipeline.

---

## Dataset Description

The dataset consists of over 1,000 observations containing information related to:

### Personal Information

* Age Group
* Gender
* Geographic Region

### Lifestyle Indicators

* Smoking Status
* Physical Activity Level
* Outdoor Exposure Frequency

### Environmental Conditions

* Relative Humidity
* Temperature
* Atmospheric Pressure
* Wind Speed
* UV Radiation Index

### Target Variable

* Respiratory Wellness Score

---

## Data Preparation

The dataset was cleaned and transformed using the following techniques:

* Removal of redundant and identifier attributes
* Missing value handling
* Duplicate record elimination
* Outlier treatment using Interquartile Range (IQR)
* Categorical feature encoding
* Feature normalization and standardization
* Training and testing dataset generation

---

## Exploratory Data Analysis

Comprehensive exploratory analysis was performed to understand data distributions and relationships among variables.

Key techniques included:

* Descriptive statistics
* Feature distribution visualization
* Correlation analysis
* Outlier detection
* Environmental trend analysis
* Feature importance investigation

---

## Machine Learning Models

The following regression algorithms were trained and evaluated:

### 1. Linear Regression

Baseline statistical model for prediction.

### 2. Decision Tree Regressor

Captures nonlinear relationships through hierarchical decision rules.

### 3. Random Forest Regressor

Ensemble-based model utilizing multiple decision trees.

### 4. K-Nearest Neighbors Regressor

Distance-based predictive model.

### 5. Multi-Layer Perceptron (Neural Network)

Deep learning approach for complex pattern recognition.

---

## Technology Stack

### Programming Language

* Python

### Development Environment

* Google Colab
* Jupyter Notebook

### Libraries

* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## Performance Evaluation

Model performance was assessed using:

* R² Score
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* K-Fold Cross Validation

---

## Experimental Results

| Model                   | R² Score | MAE   | RMSE  |
| ----------------------- | -------- | ----- | ----- |
| Linear Regression       | 0.756    | 1.913 | 2.365 |
| Decision Tree Regressor | 0.921    | 0.505 | 1.346 |
| Random Forest Regressor | 0.935    | 0.629 | 1.219 |
| KNN Regressor           | 0.821    | 1.351 | 2.027 |
| MLP Regressor           | 0.852    | 1.250 | 1.840 |

### Best Performing Model

**Random Forest Regressor**

Performance Metrics:

* R² Score: 0.935
* MAE: 0.629
* RMSE: 1.219

---

## Insights and Observations

* Environmental variables showed strong influence on respiratory wellness.
* Humidity, temperature, and wind speed emerged as significant predictors.
* Ensemble-based learning techniques consistently outperformed simpler regression models.
* Random Forest demonstrated superior predictive accuracy and robustness.

---

## Future Enhancements

* Integration of real-time weather APIs.
* Inclusion of air quality and pollution indices.
* Explainable AI using SHAP and LIME.
* Deployment using Flask, FastAPI, or Streamlit.
* Cloud-based model hosting and monitoring.
* Incorporation of advanced boosting algorithms such as XGBoost, CatBoost, and LightGBM.

---

## Project Structure

```text
Environmental-Health-Risk-Assessment/
│
├── data/
│   └── health_dataset.csv
│
├── notebooks/
│   └── Environmental_Health_Prediction.ipynb
│
├── visualizations/
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── model_performance.png
│
├── reports/
│   └── Final_Report.pdf
│
├── requirements.txt
│
└── README.md
```

---

## Applications

* Public Health Analytics
* Preventive Healthcare Systems
* Environmental Impact Assessment
* Health Monitoring Dashboards
* Data-Driven Healthcare Research

---

## Author

**Your Name**

B.Tech Computer Science and Engineering

National Institute of Technology Uttarakhand

---

## License

This project is developed for educational, academic, and research purposes.
