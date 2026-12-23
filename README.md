# HR Data Analysis & Employee Turnover Prediction

## Overview
This project combines exploratory data analysis in **Power BI** with a **Machine Learning** model in **Python** to understand employee attrition and predict turnover risk. 

Using a dataset of **1,470 employees**, the dashboard tracks workforce demographics, job satisfaction, compensation, and overtime patterns, while integrating a Random Forest classifier directly into Power BI to flag employees at risk of leaving.

---

## Key Numbers & Insights from the Dashboard
- **Total Workforce**: 1,470 employees — **882 Male (60%)** and **588 Female (40%)**.
- **Department Distribution**: Research & Development (**961**), Sales (**446**), and Human Resources (**63**).
- **Overall Attrition**: **237 employees** left the company (**16.1%** turnover rate).
- **Attrition by Department**:
  - **Research & Development**: 133 departures (56.12% of total attrition)
  - **Sales**: 92 departures (38.82% of total attrition)
  - **Human Resources**: 12 departures (5.06% of total attrition)
- **Retention Drivers**: Interactive filters (*Quitter l'Entreprise*) allow comparing retained vs. departed employees across age distribution, monthly income by job role, years at the company, years since last promotion, overtime rate, and satisfaction scores.

---

## Dashboard Pages
The Power BI report is organized into 5 views:

1. **Cover Page (*Gestion du Turnover*)**: Title screen introducing the HR analytics report.
2. **Demographics & Satisfaction**: Overview of headcount, gender split, age distribution, marital status, department size, and relationship vs. job satisfaction levels.
3. **Compensation, Tenure & Engagement**: Breakdown of monthly income by job role and age, headcount by tenure (`YearsAtCompany`), overtime percentage by department and role, and job involvement levels.
4. **Attrition Deep Dive**: Focused analysis of the 237 departed employees by department, commute distance (`DistanceFromHome`), environment/job satisfaction, and years since last promotion.
5. **Turnover Prediction (*Prédiction du Turnover des Employés*)**: Python visual embedded inside Power BI displaying the predicted attrition distribution (`0 = No`, `1 = Yes`) with **84% model accuracy**.

---

## Machine Learning Integration (Python in Power BI)
To go beyond descriptive reporting, a predictive script was embedded directly inside Power BI using `pandas`, `scikit-learn`, `matplotlib`, and `seaborn`:

- **Preprocessing**: Categorical variables (`Gender`, `MaritalStatus`, `JobRole`, `Department`, `OverTime`) and the target (`Attrition`) were encoded using `LabelEncoder`.
- **Features Used (11)**: `Age`, `Gender`, `MaritalStatus`, `JobRole`, `Department`, `JobInvolvement`, `JobSatisfaction`, `MonthlyIncome`, `YearsAtCompany`, `RelationshipSatisfaction`, and `OverTime`.
- **Model & Validation**: Trained a `RandomForestClassifier` (`random_state=42`) using an **80/20 train-test split**.
- **Result**: Achieved **84% accuracy (`0.84`)** on the test set and plotted the predicted turnover distribution directly on the final report page.

---

## Tools & Skills
- **Power BI**: Power Query (data cleaning & transformation), Data Modeling, DAX measures, interactive slicers, and custom page navigation.
- **Python**: `pandas`, `scikit-learn` (Random Forest), `matplotlib`, `seaborn`.

---

## Screenshots

### Cover Page
![Cover Page](cover.png)

### Demographics & Satisfaction
![Demographics & Satisfaction](demographics.png)

### Compensation, Tenure & Engagement
![Compensation & Tenure](compensation.png)

### Attrition Analysis
![Attrition Analysis](attrition.png)

### Turnover Prediction (Python Visual)
![Turnover Prediction](prediction.png)

