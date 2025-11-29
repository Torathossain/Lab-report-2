# ID-CSE412-223E2-LabReport01: Diabetes Prediction using Linear Regression

## 🎯 Assignment Overview

This repository contains the necessary files and code for **Lab Report 01** in **CSE 412 (Machine Learning/Data Mining)**. The objective of this assignment was to apply a sequence of specific preprocessing techniques to a diabetes dataset, followed by the implementation and evaluation of a **Linear Regression** model for the binary classification task of predicting Diabetes **Outcome** (1 or 0).

## 🗃️ Repository Contents

| File Name | Description |
| :--- | :--- |
| `linear_regression_diabetes.py` | The main Python script containing data loading, all specified preprocessing steps, model training, prediction, and evaluation. |
| `diabetes.csv` | The raw dataset used for this experiment (Pima Indians Diabetes Dataset). |
| `linear_regression_metrics.csv` | Output file containing the calculated evaluation metrics (Accuracy, Precision, Recall, F1-Score). |
| `README.md` | This file, providing an overview of the assignment and methodology. |

---

## 💻 Methodology: Preprocessing Steps

The following mandatory preprocessing steps were implemented in the Python script:

1.  **Imputation of Zero Values:**
    * Zero values in the following biologically-relevant features were replaced:
        * **Mean:** `Glucose`, `BloodPressure`
        * **Median:** `SkinThickness`, `Insulin`, `BMI`
2.  **Specific Glucose Manipulations:**
    * The `Glucose` value in the **first row** of the dataset was explicitly replaced with the **maximum value** found in the entire `Glucose` column.
    * For all records where the `Age` feature was the **lowest** in the dataset, their `Glucose` values were replaced with the **minimum value** found in the entire `Glucose` column.

---

## 🧠 Modeling and Evaluation

### Model Implementation
* **Model:** `sklearn.linear_model.LinearRegression`
* **Target:** Binary `Outcome` (1 = Diabetic, 0 = Non-Diabetic).
* **Classification:** Since Linear Regression outputs continuous values, the predictions were converted to a binary classification output by **rounding them to the nearest integer** (0 or 1).

### Results (Test Set)

| Metric | Value |
| :--- | :--- |
| **Accuracy** | [Insert your calculated Accuracy, e.g., **0.7403**] |
| **Precision** | [Insert your calculated Precision, e.g., **0.6389**] |
| **Recall** | [Insert your calculated Recall, e.g., **0.5750**] |
| **F1-Score** | [Insert your calculated F1-Score, e.g., **0.6053**] |

### Confusion Matrix

The confusion matrix for the test set predictions is as follows (Layout: $\begin{pmatrix} \text{TN} & \text{FP} \\ \text{FN} & \text{TP} \end{pmatrix}$):

$$
\text{Confusion Matrix} = \begin{pmatrix}
[\text{TN}] & [\text{FP}] \\
[\text{FN}] & [\text{TP}]
\end{pmatrix}
$$
*Example: $\begin{pmatrix} 125 & 26 \\ 34 & 46 \end{pmatrix}$*

---

## ⚙️ How to Run the Code

1.  **Prerequisites:** Ensure you have Python installed, along with the required libraries (`pandas`, `numpy`, `scikit-learn`).
    ```bash
    pip install pandas numpy scikit-learn
    ```
2.  **Setup:** Place the `diabetes.csv` file and `linear_regression_diabetes.py` script in the same directory.
3.  **Execution:** Run the script from your terminal:
    ```bash
    python linear_regression_diabetes.py
    ```
4.  **Output:** The script will print the evaluation metrics to the console and save the results to `linear_regression_metrics.csv`.

---

## 📝 Lab Report Submission

The final submission is the PDF file, **`[YourID]-CSE412-223E2-LabReport01-LinearRegression.pdf`**, which includes a detailed report of the methodology, theory, and results, along with the equations for all evaluation metrics.
