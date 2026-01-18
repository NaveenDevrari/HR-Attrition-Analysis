📊 HR Attrition Analysis using Python & Power BI
📌 Project Overview

Employee attrition is a critical challenge for organizations, directly impacting productivity, hiring costs, and workforce stability.
This project analyzes employee attrition patterns using Python for data analysis and Power BI for interactive visualization, with the goal of identifying key factors contributing to employee turnover and supporting data-driven HR decision-making.

🎯 Objective

The primary objectives of this project are:

To analyze employee attrition trends across demographic, financial, and work-related factors

To identify key drivers of attrition such as income, overtime, tenure, and department

To build an interactive Power BI dashboard that enables HR stakeholders to explore attrition insights dynamically

🗂 Dataset

Source: IBM HR Analytics Employee Attrition Dataset (Kaggle)

Records: 1,470 employees

Key Features:
Age, Department, JobRole, MonthlyIncome, OverTime, YearsAtCompany, JobSatisfaction, WorkLifeBalance, Attrition

🛠 Tools & Technologies

Python: Pandas, NumPy, Matplotlib, Seaborn

Jupyter Notebook: Data cleaning, EDA, feature engineering

Power BI: Dashboard development, DAX measures, data modeling

Excel: Initial data inspection (optional)

🔄 Project Workflow
1️⃣ Data Preparation & Cleaning (Python)

Extracted and loaded raw HR data

Checked and handled missing values

Validated data types and consistency

Removed unnecessary columns for analysis

2️⃣ Exploratory Data Analysis (EDA)

Analyzed attrition distribution across departments and demographics

Studied relationships between attrition and income, overtime, and tenure

Used visualizations to uncover early patterns and anomalies

3️⃣ Feature Engineering

Created derived features:

AgeGroup (e.g., 18–25, 26–35, etc.)

IncomeGroup (Low, Medium, High, Very High)

Prepared a clean, analysis-ready dataset

4️⃣ Data Export

Exported processed dataset for Power BI visualization

5️⃣ Power BI Dashboard Development

Created DAX measures:

Total Employees

Attrition Count

Attrition Rate (%)

Average Monthly Income

Designed interactive visuals with slicers for:

Department

AgeGroup

JobRole

IncomeGroup

OverTime

📊 Dashboard Features
🔹 Key KPIs

Total Employees

Attrition Count

Attrition Rate (%)

Average Monthly Income

🔹 Visual Insights

Attrition distribution by Income Group

Department-wise attrition analysis

Attrition trends by Years at Company

Impact of OverTime on attrition using 100% stacked charts

🔹 Design Principles

Consistent color semantics:

🔵 Blue → Retained employees

🔴 Red → Attrition risk

Clean layout focused on executive-level decision-making

Interactive slicers for dynamic analysis

📈 Key Insights

Overall attrition rate is approximately 16%

Employees in lower income groups experience significantly higher attrition

OverTime is strongly associated with increased attrition risk

Most attrition occurs within the early years of employment

Research & Development and Sales departments contribute the highest attrition counts

📌 Outcome & Business Value

This project delivers a single-page executive HR dashboard that enables:

Quick identification of high-risk employee segments

Better workforce planning and retention strategies

Data-driven decision-making for HR leadership

📁 Project Structure
HR-Attrition-Analysis/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebook/
│   └── hr_attrition_analysis.ipynb
│
├── powerbi/
│   └── hr_attrition_dashboard.pbix
│
├── README.md

🚀 How to Use

Open the Jupyter Notebook to review data cleaning and analysis steps

Load the Power BI .pbix file to explore the interactive dashboard

Use slicers to analyze attrition patterns across different employee segments

🧠 Skills Demonstrated

Data cleaning and preprocessing

Exploratory Data Analysis (EDA)

Feature engineering

DAX measures and Power BI modeling

Business-focused data storytelling

Dashboard design and visualization best practices

📬 Conclusion

This project demonstrates the end-to-end workflow of a data analyst — from raw data exploration to delivering actionable insights through a professional Power BI dashboard.
It reflects strong analytical thinking, correct use of metrics, and effective visual communication aligned with real-world HR analytics requirements.

## 📊 Power BI Dashboard

![HR Attrition Dashboard](images/dashboard.png)
