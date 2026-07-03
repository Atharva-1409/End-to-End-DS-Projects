# AQI Prediction using Machine Learning

## 📌 Overview

This project predicts the **Air Quality Index (AQI)** using environmental and air pollutant parameters. It demonstrates a complete machine learning workflow, including data preprocessing, exploratory data analysis (EDA), model training, evaluation, and model deployment using a Pickle (.pkl) file.

---

## 🎯 Objective

To develop a machine learning model capable of predicting AQI based on pollutant concentrations and environmental features.

---

## 📂 Dataset

The dataset contains air quality observations with features such as:

- City
- Station Name
- Station ID
- CO
- NO₂
- O₃
- PM10
- PM2.5
- SO₂
- AQI Sub-indices
- Dominant Pollutant
- Date Information
- Season

**Target Variable**
- AQI

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

---

## 📊 Project Workflow

- Data Loading
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Label Encoding
- Train-Test Split
- Model Training
- Model Evaluation
- Feature Importance
- Save Trained Model (.pkl)
- Predict AQI for New Data

---

## 🤖 Machine Learning Models

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor

---

## 📈 Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 💾 Saved Files

- `aqi_prediction_model.pkl`
- `label_encoders.pkl`

---

## 🚀 Prediction

The saved model can predict AQI for new air quality measurements without retraining.

---

## 📚 Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
```

---

## 👨‍💻 Author

Atharva Sable