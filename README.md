#  Diabetes Prediction Using Supervised Machine Learning

This project predicts whether a patient is likely to have diabetes based on medical attributes such as glucose level, BMI, insulin levels, pregnancies, and more.

The dataset used comes from **Kaggle** (Diabetes.csv).  
The goal is to compare multiple supervised learning models and choose the best one.

---

##  Objectives

- Perform data cleaning & preprocessing  
- Train multiple supervised ML models  
- Evaluate performance metrics for each model  
- Compare accuracy, confusion matrix & ROC curves  
- Identify the best-performing algorithm

---

##  Dataset

| Column | Description |
|-------|-------------|
| Pregnancies | Number of pregnancies |
| Glucose | Plasma glucose concentration |
| BloodPressure | Diastolic BP |
| SkinThickness | Triceps skin fold thickness |
| Insulin | Insulin level |
| BMI | Body Mass Index |
| DiabetesPedigreeFunction | Genetic influence |
| Age | Age in years |
| Outcome | 1 = Diabetic, 0 = Not diabetic |

Target variable → **Outcome**

---

##  Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Matplotlib
- Seaborn

---

##  Models Implemented

✔ Logistic Regression  
✔ K-Nearest Neighbors  
✔ Decision Tree  
✔ Random Forest  
✔ Support Vector Machine  
✔ Naive Bayes  

Each model includes:

- Accuracy
- Confusion Matrix
- ROC-AUC Score

---

##  Model Comparison (Example Output)

| Model | Accuracy |
|------|---------|
| Logistic Regression | 0.78 |
| KNN | 0.75 |
| Decision Tree | 0.72 |
| Random Forest | 0.83 |
| SVM | 0.80 |
| Naive Bayes | 0.77 |

> These values may differ when you run on your system.

---

##  How to Run

 Clone this repo

```bash
git clone https://github.com/your-username/diabetes-ml
