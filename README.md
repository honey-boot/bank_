# Bank Marketing Classification

## 📌 Overview
This project predicts whether a customer will subscribe to a term deposit using the Bank Marketing dataset.

## ⚙️ Workflow
1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Encoding categorical features
4. Train-test split
5. Handle imbalance (if needed)
6. Train multiple classification models:
   - Logistic Regression
   - Random Forest
   - Gradient Boosting
   - Decision Tree
   - SVM
   - KNN
7. Hyperparameter tuning (RandomizedSearchCV)
8. Model comparison (Accuracy, Precision, Recall, F1-score)

## 🚀 Best Model
- Tuned **Random Forest Classifier**  
- Best F1-score: XX%  

## 📊 Results
| Model                | Accuracy | Precision | Recall | F1-score |
|-----------------------|----------|-----------|--------|----------|
| Random Forest (tuned) | 0.83     | 0.81      | 0.85   | 0.83     |
| Gradient Boosting     | 0.82     | 0.80      | 0.83   | 0.81     |

## 🛠️ Installation
```bash
git clone https://github.com/yourusername/Bank-Marketing-Classification.git
cd Bank-Marketing-Classification
pip install -r requirements.txt
