# 🏦 Credit Scoring PD Model (Probability of Default)

This project develops a **credit scoring model** to predict the **probability of default (PD)** using customer data. The model applies **Logistic Regression** to classify whether a customer is likely to default on a loan.

## 🎯 Objective
- Preprocess and analyze customer credit data  
- Engineer a binary target variable (`score`: 1 = Poor credit, 0 = Standard/Good credit)  
- Build and evaluate a Logistic Regression model  
- Provide insights for risk management and decision-making  

## 📂 Project Structure
- `Logistic_regression_task.ipynb` → Main notebook containing preprocessing, EDA, modeling, and evaluation  
- `data/credit_score.csv` → Dataset (not included here for privacy reasons)  
- `README.md` → Project description  

## 🛠️ Tools and Libraries
- Python 3  
- pandas, numpy (data processing)  
- matplotlib, seaborn (visualization)  
- scikit-learn (Logistic Regression, model evaluation metrics)  

## 🔎 Data Preprocessing
- Dropped irrelevant columns (`ID`, `CustomerID`, `Name`, `SSN`, `TypeofLoan`)  
- Created binary target variable `score` based on `CreditScore`:  
  - `Poor` → 1 (default)  
  - `Standard` or `Good` → 0 (non-default)  
- Handled categorical variables and missing values  

## 📈 Modeling & Evaluation
- **Model:** Logistic Regression  
- **Metrics Used:**  
  - Confusion Matrix  
  - Classification Report (Precision, Recall, F1-score)  
  - ROC Curve and AUC Score  

Results showed that the Logistic Regression model performed reasonably well in predicting default probability, providing valuable insights for **credit risk assessment**.  

## 🚀 How to Run
Clone the repository:
```bash
git clone https://github.com/username/credit-scoring-pd-model.git
