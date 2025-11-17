# 📘 Early Warning System for Student Performance Prediction Using XGBoost Machine Learning Algorithm

# 📌 Project Overview

This project implements a Machine Learning–based Early Warning System (EWS) designed to predict whether a student is likely to pass or fail early within an academic term.
Using the XGBoost algorithm, the system analyzes academic and behavioral data to identify students at high risk and supports teachers in taking timely corrective actions.

# 🎯 Objective

To build an accurate and explainable ML model using XGBoost that predicts student pass/fail outcomes early and helps detect at-risk learners.

# 🧠 Key Features

1. Predicts student outcome: Pass / Fail

2. Supports two prediction modes:

- Early Model (using G1)
- Mid Model (using G1 + G2)

3. Generates risk categories:

- High Risk
- Medium Risk
- Safe

4. Provides SHAP explainability for feature interpretation

5. Saves:

- Confusion matrices
- Evaluation reports
- Feature importance plots
- Model files (.joblib)
- Predictions as CSV

# 📂 Dataset

File: synthetic_students_improved_8000.csv

Contains features like:

- Age, sex
- Study time
- Failures
- Absences
- G1, G2, G3
- Behavioral indicators

A new target column pass is generated:

- 1 = Pass (G3 ≥ 10)
- 0 = Fail (G3 < 10)

# ⚙️ Technologies Used

- Python
- Pandas & NumPy
- Scikit-learn
- XGBoost
- SHAP
- Matplotlib & Seaborn
- Joblib

# 🏗️ Installation & Setup

1. Clone Repository
   git clone https://github.com/Aakarsh2207/MajorProject.git
   cd ews-xgboost

2. Install Dependencies
   pip install -r requirements.txt

3. Add Dataset

Place synthetic_students_improved_8000.csv inside the project root directory.

# ▶️ How to Run the Project

Run Main Script -
jupyter notebook early_warning_system_xgb.ipynb

This will:

- Load & preprocess data
- Train Early model (G1-based)
- Train Mid model (G1+G2-based)
- Evaluate both models
- Generate risk categories
- Save results under ew_results_xgb/

# 📊 Project Workflow

1. Load Dataset
2. Generate Target Variable (pass)
3. One-hot Encoding of Categorical Data
4. Split into Train & Test Sets
5. Train XGBoost Models (Early & Mid)
6. Evaluate Using:

- Accuracy
- F1-score
- ROC-AUC
- Confusion Matrix

7. Explainability with SHAP
8. Risk Label Assignment
9. Save Models & Results

# 📝 Results Summary

1. Mid-term model achieved higher accuracy (~88%–90%) than early model.
2. Key influential features include:

- G1, G2
- Study time
- Absences

3. SHAP plots provide interpretable insights into prediction reasoning.

Output files stored in:
ew_results_xgb/
│── cm_early.png
│── cm_mid.png
│── comparison_metrics.csv
│── mid_test_predictions.csv
│── shap_summary.png
│── xgb_early.joblib
│── xgb_mid.joblib

# 📌 Risk Categories

Based on model probability:
Probability Range Risk Level

- ≤ 0.3 High Risk
- 0.3 – 0.6 Medium Risk
- > 0.6 Safe

# 🛠️ Project Structure

├── early_warning_system_xgb.ipynb
├── synthetic_students_improved_8000.csv
├── ew_results_xgb/
├── README.md

# 🚀 Future Enhancements

- Integrate real-time monitoring
- Add socio-economic & behavioral data
- Develop dashboards
- Provide personalized recommendations

# 👥 Team Members

- Aakarsh Sharma
- Kshitiz Hirwani
- Ashirwad Pradhan
- Ayush Kumar
- Mayank Gupta

# 📄 License

This project is for academic and educational purposes.
