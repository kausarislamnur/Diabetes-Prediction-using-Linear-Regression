# Diabetes Prediction using Linear Regression

## 📌 Project Overview
project predicts **diabetes** using **Linear Regression** on the Pima Indians Diabetes Dataset.  
model is trained on patient medical records (e.g., glucose, insulin, BMI, age) and predicts whether the patient is likely to have diabetes (binary outcome: `0` or `1`).  

Although **Linear Regression** is generally used for regression tasks, in this project it is adapted for classification by rounding predictions to `0` or `1`.

---

## 🛠️ Preprocessing Steps
1. Replaced zero values in key medical features with the **column mean**:
   - `Glucose`
   - `BloodPressure`
   - `SkinThickness`
   - `Insulin`
   - `BMI`
2. Replaced the **first row’s glucose value** with the **maximum glucose value** from the dataset.
3. For patients with the **minimum age**, their glucose values were replaced with the **minimum glucose value** from the dataset.

---

## 📊 Model Training
- **Algorithm Used:** Linear Regression  
- **Target Variable:** `Outcome` (0 = Non-diabetic, 1 = Diabetic)  
- **Prediction Strategy:** Predictions were rounded to the nearest integer (0 or 1).  

---

## 📈 Evaluation Metrics
 model performance was measured using the following metrics:

- **Accuracy:**  
  \[
  Accuracy = \frac{TP + TN}{TP + TN + FP + FN}
  \]

- **Precision:**  
  \[
  Precision = \frac{TP}{TP + FP}
  \]

- **Recall (Sensitivity):**  
  \[
  Recall = \frac{TP}{TP + FN}
  \]

- **F1-Score:**  
  \[
  F1 = 2 \times \frac{Precision \times Recall}{Precision + Recall}
  \]

- **Confusion Matrix:**  
  A 2×2 matrix showing **True Positives (TP), True Negatives (TN), False Positives (FP), False Negatives (FN)**.

---

## 📂 Repository Structure
