# HR Analytics & Employee Retention Dashboard 📊

## 📌 Project Overview

This project is an end-to-end data analytics solution designed to identify the root causes of employee attrition. By combining Python for data processing and Excel for dynamic visualization, this dashboard provides HR executives with actionable insights into workforce turnover, job satisfaction, and demographic trends.

## 🛠️ Tools & Technologies Used

Python (Pandas, Jupyter Notebook): Used for Exploratory Data Analysis (EDA), data cleaning, dropping zero-variance columns, and feature engineering (creating binary target variables).

Microsoft Excel (Power Query, Pivot Tables): Used to connect to the cleaned CSV, build the mathematical calculation engine, and construct the interactive dashboard.

## 📈 Dashboard Preview

<img width="1886" height="698" alt="DASHBOARD" src="https://github.com/user-attachments/assets/ab485b74-eedc-4339-b45e-3bc6418b9da6" />


## 💡 Key Insights Generated

Departmental Risk: Analyzed attrition rates across departments to identify areas with broken team cultures versus high-volume turnover.

Role-Specific Turnover: Quantified exact headcount losses by Job Role to assist talent acquisition in forecasting hiring needs.

Satisfaction Correlation: Mapped the direct relationship between low Job Satisfaction scores and employee walk-outs.

## ⚙️ The Analytics Pipeline

Raw Data: Sourced from the IBM HR Analytics Employee Attrition dataset.

Data Cleaning (Python): Checked for nulls/duplicates, removed noise (e.g., EmployeeCount, StandardHours), and mapped the Attrition text column to a binary integer (1/0) to enable mathematical aggregations.

Data Modeling (Power Query): Loaded the cleaned CSV into Excel via Power Query to maintain a refreshable data connection.

Data Visualization (Excel): Built a 3-tab architecture (Raw Data, Calculations, Dashboard) using Pivot Tables, Slicers, and optimized charting techniques (removing gridlines, hiding axes, utilizing data labels).

## 📂 Repository Contents

HR_Attrition_Analysis.ipynb - The Jupyter Notebook containing all Python code for data prep.

cleaned_hr_data.csv - The processed dataset ready for visualization.

Dashboard.xlsx - The final interactive Excel dashboard.
