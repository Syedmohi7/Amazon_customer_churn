# 🛒 Amazon Customer Churn Prediction
### 🤖 Machine Learning | 📊 Exploratory Data Analysis | 🔍 SHAP Explainability

A Machine Learning project focused on predicting customer churn, identifying customers at risk of leaving, and generating actionable insights to improve customer retention.

This project explores customer behavioral, transactional, engagement, and satisfaction data to understand churn patterns and benchmark multiple classification algorithms.

---

## 🎯 Project Objective

Customer churn is a major challenge for businesses because losing existing customers directly impacts revenue and long-term growth.

This project uses historical customer behavior to identify potential churn risks before customers disengage. It combines Exploratory Data Analysis, Machine Learning classification, model benchmarking, and SHAP explainability to transform customer data into meaningful business insights.

**Main Objective:** Predict customers likely to churn within the next 90 days and identify the behavioral factors influencing their decisions.

---

## 🔄 Project Workflow

The project follows a structured Machine Learning pipeline:

1. 📥 Data Loading and Exploration
2. 🧹 Data Quality Assessment
3. 📊 Exploratory Data Analysis (EDA)
4. 📈 Feature Distribution and Correlation Analysis
5. 🔍 Multicollinearity Analysis using VIF
6. ⚙️ Data Preprocessing and Feature Engineering
7. ✂️ Train-Test Split
8. 🤖 Machine Learning Model Training
9. 📏 Model Performance Evaluation
10. 🧠 SHAP Explainability and Feature Importance
11. 💡 Customer Retention Strategy Recommendations

---

## 📊 Exploratory Data Analysis (EDA)

Performed detailed analysis to understand customer behavior and identify early churn indicators.

**Key Activities:**

- Missing value and duplicate checks
- Churn class distribution analysis
- Numerical feature statistics and skewness analysis
- Churn vs. non-churn distribution comparisons
- Correlation matrix visualization
- Multicollinearity detection using Variance Inflation Factor (VIF)
- Feature-level mean comparison
- Boxplot analysis of important churn predictors

---

## 📁 Dataset Features

The analysis uses customer behavioral and transactional variables grouped into the following categories:

| Feature Category | Variables |
|---|---|
| 🛍️ Customer Activity | `orders_4w`, `spend_4w`, `sessions_4w` |
| 🎯 Customer Engagement | `pct_orders_with_coupon_4w`, `avg_discount_pct_4w` |
| 📦 Customer Experience | `returns_12w`, `tickets_12w` |
| ⭐ Customer Satisfaction | `avg_csat_12w` |
| 🕒 Customer Recency | `days_since_last_order` |
| 👥 Customer Attributes | `city_tier`, `acquisition_channel` |
| 💎 Customer Loyalty | `prime_active_flag` |

**🎯 Target Variable:** `churn_90d`

The target represents customer churn within a 90-day period.

---

## 🤖 Machine Learning Algorithms

Nine classification algorithms were benchmarked using a consistent train-test evaluation approach.

| Algorithm | Model Category |
|---|---|
| Logistic Regression | Linear Classification |
| Decision Tree | Tree-Based Learning |
| Random Forest | Ensemble Learning |
| Gradient Boosting | Boosting |
| AdaBoost | Boosting |
| XGBoost | Advanced Boosting |
| LightGBM | Gradient Boosting |
| CatBoost | Advanced Boosting |
| Support Vector Machine (SVM) | Kernel-Based Learning |

---

## 📏 Model Evaluation Metrics

Models were evaluated using the following performance metrics:

- **ROC-AUC:** Measures the model's ability to distinguish churn and non-churn customers.
- **Accuracy:** Measures overall prediction correctness.
- **Precision:** Measures how reliable positive churn predictions are.
- **Recall:** Measures how effectively the model identifies actual churn customers.
- **F1-Score:** Balances precision and recall.
- **Confusion Matrix:** Evaluates correct and incorrect classifications.

---

## 🏆 Model Benchmark Results

Performance on the held-out test dataset:

| Model | Test AUC | Accuracy | Precision | Recall |
|---|---:|---:|---:|---:|
| 🥇 CatBoost | **0.714** | **0.670** | 0.644 | 0.510 |
| Logistic Regression | 0.713 | 0.670 | 0.644 | 0.511 |
| Gradient Boosting | 0.713 | 0.669 | 0.644 | 0.506 |
| XGBoost | 0.712 | 0.669 | 0.642 | 0.510 |
| LightGBM | 0.711 | 0.668 | 0.643 | 0.503 |
| Random Forest | 0.710 | 0.667 | 0.642 | 0.502 |
| AdaBoost | 0.703 | 0.657 | 0.666 | 0.396 |
| Decision Tree | 0.699 | 0.658 | 0.624 | 0.503 |
| SVM | 0.698 | 0.669 | 0.655 | 0.480 |

### 🥇 Selected Model: CatBoost

CatBoost achieved the highest test ROC-AUC of **0.714** among the nine evaluated algorithms.

**Performance Summary:**

| Evaluation Metric | Score |
|---|---:|
| Training AUC | 0.717 |
| Testing AUC | 0.714 |
| Training Accuracy | 0.668 |
| Testing Accuracy | 0.670 |

The small difference between training and testing AUC indicates consistent performance on the evaluated datasets.

---

## 🔍 SHAP Explainability

SHAP (SHapley Additive exPlanations) was used to interpret the selected model and understand the contribution of individual features to churn predictions.

### 📌 Top Customer Churn Drivers

The analysis identified the following important churn predictors:

1. 🕒 Days Since Last Order
2. ⭐ Customer Satisfaction (CSAT)
3. 📦 Product Returns
4. 🎧 Support Tickets Filed
5. 💰 Recent Spend
6. 💎 Prime Membership
7. 🛍️ Recent Orders
8. 📱 Customer Sessions

### 💡 Key Behavioral Insights

- **Customer Inactivity:** Longer periods without purchases are strongly associated with increased churn risk.
- **Customer Satisfaction:** Lower satisfaction scores indicate a greater likelihood of customer disengagement.
- **Product Returns:** Frequent returns can indicate dissatisfaction with products or services.
- **Support Tickets:** Higher support-related issues can signal customer experience problems.
- **Declining Spending:** Reduced spending and order frequency can act as early warning signals.

---

## 💼 Business Recommendations

Based on the model findings and SHAP analysis, the following retention strategies are proposed:

| Strategy | Recommended Action |
|---|---|
| 🚨 Early Churn Detection | Monitor customer inactivity and trigger alerts. |
| 📩 Re-Engagement Campaigns | Send personalized win-back messages and offers. |
| 🎧 Support Improvement | Resolve customer issues and improve satisfaction. |
| 💎 Loyalty Program Expansion | Strengthen Prime membership incentives. |
| 🎯 Personalized Promotions | Offer tailored discounts to relevant customer segments. |

---

## 🛠️ Technologies & Libraries

The following technologies and Python libraries were used throughout the project.

| Category | Technologies |
|---|---|
| 💻 Programming Language | Python |
| 📂 Data Processing | Pandas, NumPy, Apache Spark |
| 📊 Data Visualization | Matplotlib, Seaborn |
| 📐 Statistical Analysis | SciPy, Statsmodels |
| 🤖 Machine Learning | Scikit-learn |
| 🚀 Boosting Algorithms | XGBoost, LightGBM, CatBoost |
| 🧠 Model Explainability | SHAP |
| ☁️ Development Environment | Databricks |

---

## 📂 Project Structure

```text
Amazon-Customer-Churn-Prediction/
│
├── 📄 01_EDA.py
│
├── 📄 02_Classification_Models.py
│
├── 📄 03_Boosting_Models.py
│
├── 📄 04_SVM_Model.py
│
├── 📁 reports/
│   └── 📕 Amazon-Customer-Churn-Prediction.pdf
│
└── 📄 README.md
```

---

## 🚀 How to Run the Project

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Amazon-Customer-Churn-Prediction.git
```

### 2️⃣ Install Dependencies

```bash
pip install numpy pandas matplotlib seaborn scipy statsmodels scikit-learn xgboost lightgbm catboost shap
```

### 3️⃣ Configure the Dataset

The original implementation uses a Databricks Spark table:

```python
TARGET_SCHEMA = "workspace.amazon"
TARGET_TABLE = "amazon_cust"
TARGET_COL = "churn_90d"

df = spark.table(
    f"{TARGET_SCHEMA}.{TARGET_TABLE}"
).toPandas()
```

Configure the corresponding dataset and Spark environment before execution.

### 4️⃣ Execute the Scripts

Run the scripts in the following order:

| Step | Script | Description |
|---|---|---|
| 1 | `01_EDA.py` | Exploratory Data Analysis |
| 2 | `02_Classification_Models.py` | Classification Models |
| 3 | `03_Boosting_Models.py` | Boosting Algorithms |
| 4 | `04_SVM_Model.py` | Support Vector Machine |

**📝 Note:** The original dataset and Databricks workspace are not included in this repository. Access to the corresponding data source is required to reproduce the results. SHAP analysis and its findings are documented in the project report.

---

## 📌 Key Takeaways

- 📊 Explored customer behavioral patterns and churn indicators.
- 🤖 Compared nine Machine Learning classification algorithms.
- 🏆 Identified CatBoost as the highest-AUC model in the benchmark.
- 🔍 Used SHAP to interpret important churn predictors.
- 💡 Translated Machine Learning findings into actionable customer retention strategies.

---

## 🎯 Project Outcome

This project demonstrates how Machine Learning and Explainable AI can help businesses move from reactive customer management to proactive churn detection and data-driven retention planning.

By identifying at-risk customers and understanding the behavioral factors behind churn, businesses can develop targeted strategies to improve customer engagement, strengthen loyalty, and protect long-term revenue.

---

### 👨‍💻 Author

**Developed as a Machine Learning and Data Science project.**

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

**Thank you for visiting!** 🚀
