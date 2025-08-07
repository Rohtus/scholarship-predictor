# 🎓 Scholarship & Tuition Risk Prediction

This project was developed overnight as a challenge to test and showcase practical machine learning skills applied to a real-world education scenario.  
The goal? Use student data to:

1. ✅ Predict which enrolled students are ideal candidates for receiving a scholarship.
2. ⚠️ Predict which students are at risk of **falling behind on tuition payments**.

The solution includes data analysis, model comparison, recall optimization, and SHAP value explanations — all within a single pipeline.

---

## 🧠 Motivation

Imagine an online university with thousands of students. It wants to:
- Offer scholarships to **deserving students**.
- Prevent financial loss by **identifying early signals** of tuition risk.

A smart ML pipeline can make these decisions **strategic, scalable, and fair** — instead of random or biased.

---

## 📁 Files Included

| File | Description |
|------|-------------|
| `project.ipynb` | Full notebook with data exploration, model training, evaluation, and insights. |
| `README.md` | This file – explaining the project purpose and structure. |
| `filtered_students.csv` | List of enrolled students **without scholarships**, recommended to receive one. |
| `shap_summary.png` | SHAP value plot showing most important features in tuition risk. |
| `tuition_risk_predictions.csv` | Model predictions for students likely to fall into debt. |

---

## 📊 Dataset Info

The dataset includes **student demographic, academic, and behavioral data**, such as:
- Application method
- Admission grades
- Curricular activity
- Financial status (debtor / fees up to date)
- Scholarship holder status
- Parents' education & occupation
- Macroeconomic context (unemployment, inflation, GDP)

No personal or identifying information was used.

---

## ⚙️ ML Models Used

Three models were trained and compared for performance:

- **Logistic Regression**
- **Random Forest**
- **XGBoost**

Each model was evaluated using:
- Confusion matrix
- Classification report (precision, recall, F1-score)
- Threshold tuning to maximize recall
- SHAP analysis for explainabil
