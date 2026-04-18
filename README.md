#  ITSM Incident Intelligence System (ML + Forecasting)

##  Overview

ABC Tech handles **22,000–25,000 incident tickets monthly**, but struggles with low customer satisfaction due to delays in handling critical incidents.

This project applies **Machine Learning and Time-Series Forecasting** to improve IT Service Management (ITSM) by:

* Predicting **high-priority incidents (P1 & P2)**
* Forecasting **incident volume for resource planning**
* Enabling **faster and proactive incident handling**

---

##  Key Objectives

*  Identify **critical incidents early** (high recall focus)
*  Forecast **monthly ticket volume**
*  Improve **incident response efficiency**

---

##  Solution Approach

### 1. High-Priority Incident Prediction

* Converted priority into **binary classification (High vs Low)**
* Handled class imbalance using:

  * **SMOTE (oversampling)**
  * **Class weighting**

### 2. Incident Volume Forecasting

* Aggregated data monthly
* Applied **ARIMA (1,1,1)** for time-series forecasting

---

##  Tech Stack

* **Programming:** Python
* **ML Models:** CatBoost Classifier, ARIMA
* **Libraries:** Pandas, NumPy, Scikit-learn, Imbalanced-learn, Statsmodels
* **Visualization:** Matplotlib, Seaborn
* **Techniques:** SMOTE, Feature Engineering, Time-Series Analysis

---

##  Data Preprocessing

* Converted time columns → datetime
* Handled missing values using:

  * Mode (categorical)
  * Median (numerical)
* Removed irrelevant/high-missing columns
* Cleaned numerical inconsistencies (e.g., handle time)

---

##  Feature Engineering

* Created target variable:

  ```python
  High_Priority = 1 if Priority in [1,2] else 0
  ```

* Dropped leakage-prone columns (timestamps, IDs)

* Extracted meaningful numerical features

---

##  Model: CatBoost Classifier

* Selected for:

  * Handling categorical patterns
  * Robust performance on tabular data

### Key Techniques:

* **SMOTE** → handled class imbalance
* **Class Weights** → improved recall for critical incidents
* **Hyperparameter tuning (GridSearchCV)** → evaluated but baseline performed better

---

##  Model Evaluation

* **Priority Metric:** Recall (critical incidents must not be missed)

Metrics used:

* Accuracy
* Precision
* Recall
* F1-score
* ROC-AUC
* Confusion Matrix

Focus: **Maximize recall for high-priority tickets**

---

##  Key Insights

* **Number of Reassignments** is the most important feature
* High-priority incidents often:

  * Get reassigned frequently
  * Have higher urgency + impact

---

##  Time-Series Forecasting (ARIMA)

* Monthly incident trends analyzed
* Forecasted next **6 months**

### Results:

* Predicted stable range: **~6000–6300 incidents/month**
* **MAE ≈ 1395**

 Useful for:

* Workforce planning
* Capacity optimization

---

## Model Export

```python
pickle.dump(model, open("itsm_model.pkl", "wb"))
```

---

##  Business Impact

*  Faster identification of critical incidents
*  Reduced resolution delays
*  Improved resource planning
*  Increased customer satisfaction

---

## Challenges & Decisions

* Severe **class imbalance** → solved using SMOTE + weighting
* Hyperparameter tuning caused **overfitting** → baseline retained
* Trade-off:

  *  Slight drop in precision
  *  Significant improvement in recall

---

##  Conclusion

This project demonstrates how **Machine Learning + Time-Series Forecasting** can enhance ITSM operations by:

* Improving **incident prioritization**
* Enabling **proactive planning**
* Driving **operational efficiency**

---
