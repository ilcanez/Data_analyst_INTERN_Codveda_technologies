# 📊 Codveda Technologies — Data Analytics Internship

This repository contains all tasks completed during my **Data Analysis Internship** at **Codveda Technologies** (March – April 2026).

The project focuses on end-to-end data analytics using a **Telecom Customer Churn Dataset** — covering data cleaning, exploratory analysis, machine learning modeling, and interactive dashboard development.

---

## 👤 Intern Details

| | |
|---|---|
| **Name** | Muhammad Rafli Maulana |
| **Position** | Data Analysis Intern |
| **Company** | Codveda Technologies |
| **Duration** | 03 March 2026 – 03 April 2026 |
| **Mode** | Remote |

---

## 📁 Repository Structure

```
├── level_1/
│   ├── dataset/
│   │   └── churn-bigml-20.csv
│   ├── data clean/
│   │   └── churn_cleaned.csv
│   └── Level1_Task1_2_Data_Cleaning_EDA.ipynb
│
├── level_2/
│   ├── Level_2_Task_1_Regression_Analysis.ipynb
│   └── Level_2_Task_3_Clustering_Analysis_KMeans.ipynb
│
├── level_3/
│   ├── Level_3_Task_1_Classification.ipynb
│   ├── Codveda_dashboard.pbix
│   └── Level_3_Task_2_Dashboard/
│       └── Codveda_Dashboard.pdf
│
└── README.md
```

---

## 📌 Dataset

**Telecom Customer Churn Dataset**
- 667 rows × 20 features
- Target variable: `churn` (binary: 0 = No Churn, 1 = Churn)
- Source: BigML Sample Dataset

---

## 🗂️ Task Overview

### 🔵 Level 1 — Basic

#### Task 1: Data Cleaning & Preprocessing
- Loaded dataset using Pandas
- Checked and confirmed no missing values or duplicates
- Standardized inconsistent data formats:
  - Converted `area_code` from integer to categorical (object)
  - Encoded `international_plan` and `voice_mail_plan` from Yes/No to 1/0
  - Converted `churn` from boolean to integer
- Exported cleaned dataset as `churn_cleaned.csv`

#### Task 2: Exploratory Data Analysis (EDA)
- Calculated summary statistics (mean, median, mode, std)
- Key findings:
  - Only **14.24%** of customers churned → imbalanced dataset
  - **customer_service_calls** max = 8, but 75% of customers only called ≤ 2 times → potential churn indicator
  - Charge features have **perfect correlation (1.0)** with their respective minutes features → data redundancy
- Visualized distributions using histograms, boxplots, and scatter plots
- Generated correlation heatmap

**Tools:** Python, Pandas, Matplotlib, Seaborn

---

### 🟡 Level 2 — Intermediate

#### Task 1: Regression Analysis
- Built a Linear Regression model to predict `total_day_charge`
- Discovered **data leakage**: `total_day_charge` is mathematically derived from `total_day_minutes` (fixed rate $0.17/min)
- Initial model achieved near-perfect R² — but was misleading due to leakage
- After removing leakage feature: R² dropped to **0.013**, confirming low predictive power of remaining features
- **Key lesson:** Always investigate suspiciously high model performance

**Tools:** Python, Scikit-learn, Pandas

#### Task 3: Clustering Analysis (K-Means)
- Standardized features using `StandardScaler`
- Determined optimal clusters using **Elbow Method** → k = 5
- Identified 5 customer segments:

| Cluster | Segment | Key Characteristic |
|---------|---------|-------------------|
| 0 | International Users | All have international plan |
| 1 | Low Usage Users | Lowest usage & complaint rate |
| 2 | High Complaint Users | Avg 3.07 CS calls — highest churn risk |
| 3 | Voicemail Users | All have voicemail plan |
| 4 | High Usage Users | Highest usage across all time periods |

**Tools:** Python, Scikit-learn, Matplotlib, Seaborn

---

### 🔴 Level 3 — Advanced

#### Task 1: Predictive Modeling (Classification)
- **Target:** Predict customer churn (binary classification)
- Preprocessing: dropped redundant charge columns, One-Hot Encoded `state`, encoded `area_code`, applied `StandardScaler`, used `stratify=y` for imbalanced data
- Trained 3 models and evaluated using Accuracy, Precision, Recall, F1-Score:

| Model | Accuracy | Precision | Recall | F1-Score |
|-------|----------|-----------|--------|----------|
| Logistic Regression | 87.3% | 0.60 | 0.32 | 0.41 |
| **Decision Tree** | **94.0%** | **0.87** | **0.68** | **0.76** |
| Random Forest | 91.8% | 1.00 | 0.42 | 0.59 |

- **Decision Tree** selected as best model based on F1-score
- Applied **GridSearchCV** for hyperparameter tuning → tuned model scored lower (F1: 0.63) due to CV optimization on small dataset

**Tools:** Python, Scikit-learn, Pandas, Matplotlib

#### Task 2: Dashboard (Power BI)
- Built interactive 2-page dashboard using Power BI
- **Page 1 — Overview:** KPI cards (Total Customers, Total Churn, Churn Rate), Churn Distribution, Churn by Customer Segment, Avg Complaints by Segment
- **Page 2 — Customer Segmentation:** Customer Count by Segment, Usage Patterns Line Chart, Churn by State Map
- Interactive slicers: Filter by Segment, Filter by Churn Status

**Tools:** Power BI

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black)

---

## 🔗 Connect

- **LinkedIn:** [Muhammad Rafli Maulana](https://www.linkedin.com/in/raflimaulana065/)
- **Email:** raflimaulana065@gmail.com

---

*This project was completed as part of the Codveda Technologies Data Analytics Internship Program.*
*#CodvedaInternship #CodvedaTech #DataAnalytics*
