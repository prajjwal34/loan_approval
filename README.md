# 🏦 Loan Approval Prediction | Machine Learning

A Machine Learning project that predicts loan approval outcomes using applicant information and classification algorithms.

## 📌 Project Overview

The Loan Approval Prediction project aims to predict whether a loan application is likely to be approved or rejected based on applicant-related information.

The project involves data analysis, data cleaning, preprocessing, exploratory data analysis (EDA), and experimentation with multiple classification algorithms.

After testing different classification models, **Naive Bayes** was selected as the final model, achieving an accuracy of over 80%.

The project also includes a web application with frontend and backend developed using assistance from **Antigravity AI**, integrating the machine learning model for loan predictions.

## 🎯 Project Objectives

- Analyze loan applicant data.
- Perform Exploratory Data Analysis (EDA).
- Clean and preprocess the dataset.
- Identify patterns and relationships in the data.
- Train and test multiple classification models.
- Compare classification model performance.
- Select an appropriate machine learning model.
- Integrate the final model into a web application.

## 🛠️ Technologies & Libraries

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas |
| Data Visualization | Seaborn |
| Machine Learning | Scikit-learn |
| Classification Models | Logistic Regression, KNN, Naive Bayes |
| Frontend Development | Antigravity AI |
| Backend Development | Antigravity AI |

## 📊 Project Workflow

1. **Dataset Collection:** Used a Loan Approval dataset for model development.
2. **Exploratory Data Analysis:** Explored data distributions, patterns, and relationships.
3. **Data Cleaning:** Prepared the dataset and handled data quality issues.
4. **Data Preprocessing:** Prepared features for machine learning algorithms.
5. **Model Training:** Implemented multiple classification algorithms.
6. **Model Comparison:** Compared the performance of different models.
7. **Model Selection:** Selected Naive Bayes as the final classification model.
8. **Application Development:** Developed the frontend and backend with Antigravity AI assistance.
9. **Model Integration:** Connected the machine learning model with the application.

## 🤖 Machine Learning Models

The following classification algorithms were tested:

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Naive Bayes

**Final Selected Model: Naive Bayes**

Naive Bayes is a probabilistic classification algorithm based on Bayes' Theorem. It predicts outcomes by calculating 
probabilities using the available input features.

### Why Naive Bayes?

- Probability-based classification.
- Computationally efficient.
- Suitable for classification tasks.
- Simple and effective model for prediction.

## 📈 Model Performance

| Evaluation Parameter | Result |
|---|---|
| Final Model | Naive Bayes |
| Accuracy | 80%+ |
| Problem Type | Binary Classification | 

### Model Performance Comparison

| Evaluation Metric | Logistic Regression | KNN | Naive Bayes |
|---|---:|---:|---:|
| Accuracy | 86.50% | 76.00% | 86.50% |
| Precision | 78.33% | 62.75% | 80.36% |
| Recall | 77.05% | 52.46% | 73.77% |
| F1-Score | 77.69% | 57.14% | 76.92% |

### Confusion Matrix Comparison

| Model | TN | FP | FN | TP |
|---|---:|---:|---:|---:|
| Logistic Regression | 126 | 13 | 14 | 47 |
| KNN | 120 | 19 | 29 | 32 |
| Naive Bayes | 128 | 11 | 16 | 45 |

### Final Model Selection: Naive Bayes

After evaluating all three classification algorithms, Naive Bayes was selected as the final model.

**Reasons for Selection:**

- Achieved 86.50% accuracy.
- Obtained the highest precision of 80.36%.
- Recorded the lowest number of false positives (11).
- Demonstrated competitive overall classification performance.

Logistic Regression also achieved 86.50% accuracy and a slightly higher F1-score and recall. Naive Bayes was preferred based on its higher precision and lower false-positive count.

The final selection reflects the project's preference for precision among the evaluated models.

*Accuracy is reported as an approximate result. Refer to the model evaluation notebook for the exact score.*

## 🖥️ Web Application

The project includes a web application with frontend and backend developed using Antigravity AI.

Application components:

- User-friendly interface.
- Loan application input form.
- Backend integration.
- Machine Learning-based prediction.
- Loan approval prediction results.

## 🚀 Future Improvements

- Experiment with additional classification algorithms.
- Perform hyperparameter tuning.
- Improve model performance.
- Add model explainability.
- Deploy the application online.

## ⚠️ Disclaimer

This project is developed for educational and demonstration purposes. Predictions should not be considered actual financial
or loan approval decisions.

---
