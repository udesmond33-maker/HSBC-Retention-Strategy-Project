# HSBC Customer Churn Prediction
### Machine Learning Project | Ironhack Data Analytics Bootcamp

---

## Business Context

Customer churn is one of the most costly problems in retail banking. Acquiring a new customer costs 5–7x more than retaining an existing one. This project builds a machine learning model that identifies HSBC customers most likely to leave — enabling the retention team to intervene before it happens.

---

## Project Structure

```
HSBC_ML_Retention_Project/
│
├── data/
│   └── Bank Customer Churn Prediction.csv
│
├── HSBC_ML_Retention_Project.ipynb   ← Main notebook
├── hsbc_churn_model.pkl              ← Saved production model
└── README.md
```

---

## Dataset

- **Source:** Kaggle — Bank Customer Churn Prediction
- **Size:** 10,000 customers
- **Markets:** France, Germany, Spain
- **Target variable:** `churn` (1 = churned, 0 = retained)
- **Class split:** 79.6% retained / 20.4% churned

| Feature | Description |
|---|---|
| credit_score | Customer credit score |
| country | France, Germany, Spain |
| gender | Male / Female |
| age | Customer age |
| tenure | Years as an HSBC customer |
| balance | Account balance |
| products_number | Number of HSBC products held |
| credit_card | Has credit card (1/0) |
| active_member | Active in last period (1/0) |
| estimated_salary | Estimated annual salary |

---

## Workflow

```
1. Data Loading & Exploration
2. EDA — Correlation Heatmap + Segment Analysis
3. Feature Engineering — Encoding + Scaling
4. Baseline Model — KNN Classifier
5. Overfitting Analysis — Decision Tree Depth Curve
6. Explainability — Decision Tree Visualisation
7. Ensemble Models — Bagging, Random Forest, Gradient Boosting, AdaBoost
8. Hyperparameter Tuning — Grid Search with 5-fold Cross Validation
9. Final Evaluation — Accuracy, Precision, Recall, F1, Confusion Matrix
10. Model Deployment — Pickle save/load
```

---

## Key Findings

- **Age** is the strongest individual predictor of churn — customers over 45 are significantly more likely to leave
- **Germany** has a disproportionately high churn rate compared to France and Spain
- **Customers with 3–4 products** churn at higher rates than those with 1–2 — suggesting over-selling is a risk
- **Inactive members** are at the highest churn risk regardless of balance or tenure

---

## Model Results

| Model | Accuracy |
|---|---|
| KNN (baseline) | ~XX% |
| Bagging | ~XX% |
| Random Forest (default) | ~XX% |
| Gradient Boosting | ~XX% |
| AdaBoost | ~XX% |
| **Random Forest (tuned)** | **~XX%** |

> Fill in your actual accuracy values after running the notebook.

---

## Business Recommendation

Deploy the saved model (`hsbc_churn_model.pkl`) to score HSBC's customer base monthly. Flag customers with a churn probability above 0.7 for proactive outreach by relationship managers — prioritising:

1. Customers aged 45+ who are inactive
2. Customers holding 3 or more products
3. Customers based in Germany with declining account activity

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/udesmond33-maker/HSBC-Retention-Strategy-Project.git

# 2. Navigate into the folder
cd HSBC-Retention-Strategy-Project

# 3. Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# 4. Open the notebook
jupyter notebook HSBC_ML_Retention_Project.ipynb
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.13 | Core language |
| pandas | Data manipulation |
| numpy | Numerical operations |
| scikit-learn | ML models, preprocessing, evaluation |
| matplotlib / seaborn | Visualisation |
| pickle | Model serialisation |

---

## Author

**Desmond Ugboaja**  
Business Analyst | Data Analytics — Ironhack Bootcamp (June 2026)  
[LinkedIn](https://linkedin.com/in/) | [GitHub](https://github.com/udesmond33-maker)
