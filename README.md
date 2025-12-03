# Hospital Mortality Analysis — SQL Exploratory Data Analysis (EDA)
# Project Overview
This project is a dummy EDA case study using SQL to analyze hospital mortality patterns.
The goal is to explore patient characteristics, ICU admission factors, comorbidities, and clinical metrics that may be associated with in-hospital death.

The dataset used is survival_patient_data, containing clinical information such as age, gender, ethnicity, ICU type, length of stay, comorbidities, vitals, and outcomes (survived or died).

The project demonstrates SQL-based analytical skills, especially in:
- Exploratory Data Analysis (EDA)
- Case-based problem solving
- Aggregations & conditional calculations
- Medical/healthcare data interpretation

# Problem Statement
Hospitals often struggle to identify early risk indicators for mortality among ICU patients.
Understanding which demographic, clinical, and behavioral factors contribute most to patient outcomes can help improve resource allocation, early intervention, and ICU management strategies.

This project answers the question:

“What patient factors, clinical metrics, and ICU characteristics show the strongest relationship with hospital mortality?”

# Key EDA Questions
The analysis focuses on four core areas:

1. Patient Demographics
- How many total patients are included in the dataset?
- What is the total number of deaths and the hospital mortality rate?
- Mortality by ethnicity
- Mortality by gender
- Comparison of age patterns (avg & max) for surviving vs deceased patients
- Mortality rates by each age
- Distribution of age in 10-year intervals
- Mortality for age groups: <40, 40–59, 60–79, 80+

2. ICU Admission Patterns
- Which ICU admit sources have the highest death count?
- What is the average age of patients (survived vs died) by ICU admit source?
- Average age & deaths by ICU type
- Top ICU units based on predicted hospital death probability
- Average ICU length of stay for surviving vs deceased patients

3. Clinical Indicators & Vital Signs
- Average weight, BMI, and maximum heart rate of deceased patients
- Average BMI of patients that died based on ethnicity
- BMI category distribution: underweight, normal, overweight, obese
- Death probabilities for obese patients in SICU

4. Comorbidities & Surgery Factors
- How many patients have major comorbidities (AIDS, cirrhosis, diabetes, etc.)?
- Percentage of each comorbidity among patients who died
- Percentage of patients undergoing elective surgery
- Average weight & height of male/female patients who had elective surgery

# SQL Queries
All SQL queries used in this project are included in the /sql/ folder

# Key Insight Summary
