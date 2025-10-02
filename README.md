🩺 Healthcare Data – Disease Risk Prediction & Reporting

This project simulates a real-world healthcare analytics scenario for **MedXCare Analytics**, aiming to **predict patients at high risk of chronic diseases** such as diabetes and heart disease.  
The solution integrates **EDA, machine learning, SQL analysis, and Power BI dashboards** to identify high-risk patients and provide actionable insights for preventive care.

Project Members & Roles
- **Data Engineer** – Devashish Kumar  
- **EDA Specialist** – Hrithik Kumar  
- **ML Modeler** – Satish  
- **SQL Analyst** – Divya Kaushik  
- **BI Developer** – Adithya  
- **Report & Strategy Lead** – Divya Kaushik  

Executive Summary
- Identification of high-risk patients using **Logistic Regression** and **Decision Tree models**.  
- Segmentation of patients by **age, gender, region, and lifestyle factors**.  
- Development of an **interactive Power BI dashboard** for hospital decision-makers.  
- Recommendations for **targeted interventions and preventive healthcare programs**.  

Problem Statement
Healthcare generates vast amounts of **Electronic Health Records (EHRs)**, but much of it remains underutilized for **proactive care**.  
Chronic diseases like **diabetes, heart disease, and obesity-related conditions** are rising globally. Early detection is essential for effective intervention.  

This project aims to:
- Predict patients at high risk of developing chronic diseases using ML techniques.  
- Provide hospitals with a **Power BI dashboard** that visualizes high-risk segments and demographic patterns.  

Tools & Technologies Used
- **Python (pandas, scikit-learn, seaborn)** → Data cleaning, ML model building (Logistic Regression, Decision Tree).  
- **SQL** → Patient segmentation and clustering queries.  
- **Excel** → Data profiling, univariate & bivariate analysis.  
- **Power BI** → Dashboard creation and visualization.  
- **Jupyter / Google Colab** → Coding environment for Python and SQL integration.  

Execution Summary
Step 1: Data Cleaning & Feature Engineering
- Handled missing values using **median/mode imputation**.  
- Normalized features like **BMI, blood pressure, cholesterol**.  
- Engineered new features:  
  - **BMI Category**: Underweight, Normal, Overweight, Obese  
  - **Lifestyle Index**: Combined score from exercise, diet, smoking  

Step 2: Exploratory Data Analysis (EDA)
- Conducted **univariate & bivariate analysis** in Python and Excel.  
- Created visualizations:  
  - Age vs Disease occurrence  
  - Gender-wise disease distribution  
  - Correlation heatmap of lab results  
- Key Observation → **Older age, higher BMI, and poor lifestyle = higher disease risk.**  

Step 3: Machine Learning Modeling
- Data split: **70% training, 30% testing**.  
- Models: Logistic Regression, Decision Tree (with hyperparameter tuning).  
- Metrics:  
  - Accuracy, Precision, Recall  
  - **AUC-ROC** for distinguishing high vs low risk  
- **Important predictors**: Age, BMI, Cholesterol, Exercise frequency.  

Step 4: SQL Analysis
- Connected **Google Colab → MySQL/PostgreSQL**.  
- Queries included:  
  - High-risk patients (Age > 60, High BP, High Cholesterol)  
  - Risk-based segmentation by age groups  
  - Gender-wise health conditions  
  - Lifestyle analysis (BMI, smoking, alcohol consumption)  
- Exported results to **CSV for Power BI**.  

Step 5: Power BI Dashboard
- Designed key visuals:  
  - **Age-Risk Map**: Highlights high-risk age groups  
  - **Disease Heatmap**: Geographic risk distribution  
  - **Risk by Gender & Region**: Interactive filters  
- Walkthrough prepared for hospital management.  

Step 6: Reporting & Strategic Recommendations
- Compiled insights from **EDA, ML, SQL, and Power BI**.  
- Recommendations included:  
  - Targeted screening for high-risk groups  
  - Lifestyle modification campaigns  
  - Proactive monitoring  
  - Ensuring **data privacy & compliance**  

Team Contributions
- **Data Engineer** → Data cleaning, missing values, feature engineering.  
- **EDA Specialist** → Statistical analysis, visualization, insights.  
- **ML Modeler** → Built ML models, tuned hyperparameters, evaluated performance.  
- **SQL Analyst** → Patient segmentation, risk-based queries, CSV export.  
- **BI Developer** → Created Power BI dashboard with interactive filters.  
- **Report & Strategy Lead** → Compiled documentation, summarized findings, prepared recommendations.  


Key Findings
- **Age & BMI** are the most significant predictors of disease risk.  
- High cholesterol and poor lifestyle habits **increase chronic disease probability**.  
- Some regions show **higher prevalence**, guiding targeted healthcare programs.  
- Predictive models effectively flag patients for **early intervention**.  

Challenges & Learnings
Challenges
- Incomplete or inconsistent EHR data  
- Class imbalance in disease occurrences  
- Integrating SQL results into BI dashboards  

Learnings
- Importance of **clean, structured data** for predictive modeling.  
- Value of **end-to-end workflow**: Data → EDA → ML → SQL → BI.  
- Cross-disciplinary collaboration improves project outcomes.  

Recommendations
- Deploy predictive models for **real-time risk flagging**.  
- Launch **awareness campaigns** for high-risk populations.  
- Regularly update EHRs to maintain accuracy.  
- Use Power BI dashboards for **weekly hospital reviews**.  
- Ensure strict compliance with **patient data privacy regulations**.  


## 📊 Visuals & Screenshots

Power BI Dashboard
- Built on **160K patient records**  
- Avg. risk score: **6.31**  
- High-risk patients: **12K (~0.07%)**  
- Key insights:  
  - 50% high-risk from one disease  
  - Females slightly higher risk  
  - Age groups **25–34 & 65+** most vulnerable  

Python Code Supporting the Dashboard
- Libraries: pandas, numpy, seaborn, scikit-learn  
- Dataset loading, cleaning, and missing value handling  
- EDA with correlations & heatmaps  
- Logistic Regression & Decision Tree modeling  
- Evaluation with accuracy, confusion matrix, classification report  
- Feature importance analysis  

Visual EDA
- Patient risk and health trends visualized via plots and heatmaps.  

SQL-Driven Analysis
- Patient segmentation by age, gender, lifestyle factors.  
- High-risk identification using **BMI, age, heart disease history**.  
- Gender-based analysis of major health conditions.  
- Extracted high-risk patient subsets for dashboard usage.  

Conclusion
This project demonstrates how **data engineering, EDA, machine learning, SQL a**
