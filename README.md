# Autism Prediction using Machine Learning

A Machine Learning project that predicts the likelihood of Autism Spectrum Disorder (ASD) using classification algorithms and data analysis techniques.

## Project Overview

This project focuses on building a predictive machine learning model for Autism Spectrum Disorder detection using patient-related features. The notebook includes:

* Data loading and preprocessing
* Exploratory Data Analysis (EDA)
* Feature engineering
* Handling missing values and class imbalance
* Model training and evaluation
* Hyperparameter tuning
* Model performance comparison

The project uses multiple machine learning algorithms to identify the best-performing model for autism prediction.

---

## Dataset

The dataset used in this project contains demographic, behavioral, and screening-related information.

### Key preprocessing steps:

* Removed unnecessary columns
* Handled missing values
* Fixed inconsistent country names
* Encoded categorical features
* Addressed class imbalance using SMOTE

---

## Technologies & Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Imbalanced-learn (SMOTE)
* Pickle

---

## Machine Learning Models Used

The following models were trained and evaluated:

1. Decision Tree Classifier
2. Random Forest Classifier
3. XGBoost Classifier

### Cross Validation Accuracy

| Model         | Accuracy |
| ------------- | -------- |
| Decision Tree | 86%      |
| Random Forest | 92%      |
| XGBoost       | 90%      |

### Best Model

The Random Forest Classifier achieved the best performance after hyperparameter tuning.

* Best Cross Validation Accuracy: **93%**

---

## Project Workflow

1. Import Dependencies
2. Load Dataset
3. Data Cleaning
4. Exploratory Data Analysis
5. Feature Encoding
6. Train-Test Split
7. Handle Class Imbalance with SMOTE
8. Train Machine Learning Models
9. Hyperparameter Tuning using RandomizedSearchCV
10. Model Evaluation
11. Save Model using Pickle

---

## Model Evaluation Metrics

The following evaluation metrics were used:

* Accuracy Score
* Confusion Matrix
* Precision
* Recall
* F1 Score
* Cross Validation Accuracy

Final Test Accuracy Achieved: **81.8%**

---

## Repository Structure

```bash
├── Autism_Preidiction_using_machine_Learning.ipynb
├── train.csv
├── README.md
```

---

## Installation & Setup

### Clone the repository

```bash
git clone https://github.com/your-username/autism-prediction-ml.git
cd autism-prediction-ml
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the notebook

```bash
jupyter notebook
```

---

## Future Improvements

* Build a web application using Flask or Streamlit
* Improve feature engineering
* Deploy the model on cloud platforms
* Experiment with deep learning models
---
