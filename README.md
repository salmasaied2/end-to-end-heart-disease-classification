
***

# Heart Disease Classification: An End-to-End Machine Learning Framework

##  Project Overview
This project focuses on building a robust, production-ready binary classification model to predict the presence of heart disease in patients based on clinical parameters. In the healthcare domain, predictive accuracy is not enough; the model must be reliable, interpretable, and optimized for high sensitivity (Recall) to ensure no potential cases are missed.

This repository demonstrates a complete Data Science pipeline—from raw data exploration and preprocessing to hyperparameter optimization and model interpretability.

##  The Problem & Goal
* **Problem:** Cardiovascular diseases are the leading cause of death globally. Early detection is critical.
* **Goal:** Given clinical data (e.g., age, cholesterol, chest pain type), can we predict if a patient has heart disease?
* **Business/Clinical Metric:** Our primary target is to achieve a high **Recall** (Sensitivity) while maintaining a high **AUC (Area Under the Curve)** to ensure the model distinguishes effectively between classes.

##  Data Dictionary
The dataset contains 14 clinical features used to determine the `target` (0 = no disease, 1 = disease).

| Feature | Description |
| :--- | :--- |
| **age** | Age in years |
| **sex** | (1 = male; 0 = female) |
| **cp** | Chest pain type (0-3) |
| **trestbps** | Resting blood pressure |
| **chol** | Serum cholesterol in mg/dl |
| **fbs** | Fasting blood sugar > 120 mg/dl (1 = true; 0 = false) |
| **restecg** | Resting electrocardiographic results |
| **thalach** | Maximum heart rate achieved |
| **exang** | Exercise induced angina (1 = yes; 0 = no) |
| **oldpeak** | ST depression induced by exercise relative to rest |
| **slope** | The slope of the peak exercise ST segment |
| **ca** | Number of major vessels (0-3) colored by flourosopy |
| **thal** | Thalassemia (1-3) |
| **target** | Have disease or not (1=yes, 0=no) |

## Project Roadmap
The project is structured into logical modules within the Jupyter Notebook:

### 1. Exploratory Data Analysis (EDA)
Exploring the data to find patterns and correlations:
* Visualizing target distribution (checking for class imbalance).
* Correlation matrices to understand feature interactions.
* Analyzing gender and age distributions relative to heart disease.

### 2. Model Selection & Training
* **Baseline Model:** Logistic Regression (chosen for its interpretability and efficiency in binary classification).
* **Scaling & Transformation:** Ensuring data is in the correct format for the estimator.

### 3. Hyperparameter Tuning
Optimizing the model using **GridSearchCV**:
* Tuning parameters like `C` (regularization strength) and `solver`.
* Using **Cross-Validation** to ensure the model generalizes well to unseen data.

### 4. Advanced Evaluation
Going beyond simple accuracy to measure real-world performance:
* **ROC Curve & AUC Score:** Measuring the trade-off between True Positive Rate and False Positive Rate.
* **Confusion Matrix:** Identifying Type I (False Positive) and Type II (False Negative) errors.
* **Classification Report:** Detailing Precision, Recall, and F1-score.
* **Cross-Validated Metrics:** Calculating Accuracy, Precision, Recall, and F1 using a 5-fold CV to ensure robustness.

### 5. Feature Importance
Extracting the "Why" behind the predictions. By analyzing the model coefficients, we identify which clinical factors (like Chest Pain Type or Slope) are the strongest predictors of heart disease.



Key Findings & Results
The final tuned model achieved the following performance on the test set:
AUC Score: `0.93` (Excellent discriminatory power).
Recall (Class 1): `~92%` (The model successfully identifies 92% of heart disease patients).
Overall Accuracy: `~89%`.
Key Predictors: Chest pain type (`cp`) and maximum heart rate (`thalach`) showed a strong positive correlation with heart disease.
