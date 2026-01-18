# 🏡 House Price Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting house prices using machine learning regression models. Multiple models were trained and evaluated to identify the best-performing approach for accurate house price estimation. The project demonstrates a complete ML workflow including model comparison, evaluation, and final model selection.

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn  
- XGBoost  
- Matplotlib  

---

## 📂 Dataset
The dataset contains housing-related features such as location, median income, housing age, and population statistics. These features are used to predict the median house value.

---

## 🤖 Models Implemented
- Linear Regression  
- Random Forest Regressor  
- XGBoost Regressor  

---

## 📊 Model Evaluation Metrics
The models were evaluated using:
- **Root Mean Squared Error (RMSE)**
- **R² Score**

| Model | Performance |
|------|------------|
| Linear Regression | Lower accuracy |
| Random Forest (Top 5 Features) | RMSE ≈ 58,293 |
| **XGBoost (Final Model)** | **RMSE ≈ 53,763** |

---

## 🔍 Feature Importance
Feature importance analysis was performed using Random Forest to identify the most influential features affecting house prices. Key features included:
- Median Income  
- Location-based features  
- Housing Median Age  
- Population per Household  

This analysis helped improve interpretability and understanding of the data.

---

## ✅ Final Model Selection
Based on evaluation results, **XGBoost Regressor** was selected as the final model due to its superior performance and lower prediction error.

---

## 🧠 Key Learnings
- Comparing multiple models is essential for reliable model selection
- Accuracy and interpretability serve different purposes in ML
- RMSE provides an intuitive understanding of prediction error
- Feature reduction improves simplicity but may increase error

---

## 🚀 Future Improvements
- Hyperparameter tuning using GridSearchCV
- Cross-validation for robustness
- Model explainability using SHAP
- Deployment using Streamlit

---

## 📬 Author
**Neha**  
AI & Data Science Student  
Interested in Machine Learning, Data Analytics, and Data Visualization
