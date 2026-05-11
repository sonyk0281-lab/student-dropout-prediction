# 🎓 Student Retention Predictor: XGBoost Risk Modeling

*An end-to-end machine learning pipeline designed to identify at-risk students, achieving 84% recall to enable proactive educational counseling.*

## 📌 Business Problem & Objective
**The Challenge:** Educational institutions and EdTech platforms often lose students due to preventable dropouts, impacting both student success and business revenue. 

**The Solution:** This project builds a predictive model to flag students who are exhibiting early warning signs of dropping out. By identifying these students early, counselors can intervene proactively. 

**Metric Optimization:** The model was heavily optimized for **Recall** rather than overall accuracy. In this business context, the cost of missing an at-risk student (False Negative) is significantly higher than the cost of a false alarm (False Positive) where a counselor checks in on a student who is doing fine.

## 📊 Data & Feature Engineering
To capture behavioral patterns, an aggregated dataset was used, focusing on daily and weekly interactions with the learning platform.

**Key Features Engineered:**
* `Login Frequency`: Tracks the velocity of engagement with the portal over a rolling 14-day window.
* `Fee Status`: Binary indicator of financial standing and payment delays.
* `Open Support Tickets`: Indicates technical or administrative friction.
* `Composite Engagement Score`: A weighted metric I engineered by combining 8 distinct user signals, which ultimately lifted the model's AUC from 0.76 to 0.84.

## ⚙️ Model Development & Evaluation
* **Algorithm:** XGBoost (Extreme Gradient Boosting)
* **Hyperparameter Tuning:** Focused on thresholds that maximized recall while maintaining a stable precision floor.
* **Performance:** * **Recall:** 84%
  * **ROC-AUC:** 0.84

## 🛠️ Tech Stack
* **Language:** Python
* **Data Manipulation:** Pandas, NumPy
* **Machine Learning:** Scikit-learn, XGBoost
* **Database/Querying:** SQL
* **Visualization:** Power BI (for stakeholder dashboards), Matplotlib, Seaborn

## 🚀 Future Scope
* Orchestrate the data ingestion and cleaning pipeline using Apache Airflow.
* Migrate the feature storage to a structured Snowflake schema to allow for daily, automated batch-scoring of all active students.# student-dropout-prediction
