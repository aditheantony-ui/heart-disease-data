
# Heart Disease Analysis - Data Preprocessing and Interactive Power BI Dashboard

## Project Overview

This project focuses on performing end-to-end data analytics on the Heart Disease UCI Dataset using Microsoft Excel and Microsoft Power BI.

The project consists of two major phases:

1. Data Preprocessing Using Microsoft Excel: Cleaning and preparing the raw healthcare dataset by identifying missing values, removing duplicate records, correcting invalid values, and performing data quality checks.
2. Interactive Dashboard Development Using Power BI: Developing an interactive dashboard with KPI cards, charts, slicers, visual-level filters, and drill-down functionality to analyze heart disease patterns and patient characteristics.

The primary objective is to transform raw healthcare data into a structured dataset and generate meaningful insights through data analysis and visualization.

---

## Dataset Information

The Heart Disease UCI Dataset contains patient medical information collected from four different datasets:

- Cleveland
- Hungary
- Switzerland
- VA Long Beach

### Dataset Attributes

| Column Name | Description | Data Type |
|---|---|---|
| id | Unique Patient Identifier | Numerical |
| age | Age of Patient | Numerical |
| sex | Gender of Patient | Categorical |
| dataset | Source Dataset | Categorical |
| cp | Chest Pain Type | Categorical |
| trestbps | Resting Blood Pressure | Numerical |
| chol | Serum Cholesterol | Numerical |
| fbs | Fasting Blood Sugar | Categorical |
| restecg | Resting Electrocardiographic Results | Categorical |
| thalch | Maximum Heart Rate Achieved | Numerical |
| exang | Exercise-Induced Angina | Categorical |
| oldpeak | ST Depression Induced by Exercise Relative to Rest | Numerical |
| slope | Slope of Peak Exercise ST Segment | Categorical |
| ca | Number of Major Vessels Colored by Fluoroscopy | Numerical |
| thal | Thalassemia Status | Categorical |
| num | Heart Disease Diagnosis Severity | Numerical |

---

# PART 1: DATA PREPROCESSING USING MICROSOFT EXCEL

## 1. Data Inspection

Initially, the raw dataset was imported into Microsoft Excel and examined to understand its structure and identify data quality issues.

The following checks were performed:

- Understanding dataset structure and column names.
- Identifying numerical and categorical attributes.
- Checking missing values.
- Identifying duplicate records.
- Detecting invalid values.
- Reviewing numerical and categorical consistency.

## 2. Duplicate Record Handling

Duplicate records were identified and removed to prevent repeated entries from affecting the analysis.

### Method Used

1. Selected the dataset in Microsoft Excel.
2. Navigated to the Data tab.
3. Selected the Remove Duplicates feature.
4. Selected the relevant columns.
5. Removed duplicate records.

## 3. Missing Value Identification and Handling

Missing values were identified across numerical and categorical columns.

Two statistical techniques were used for missing value treatment:

- Median Imputation for numerical columns.
- Mode Imputation for categorical columns.

### 3.1 Numerical Missing Value Handling

Median imputation was used to replace missing numerical values.

The median was selected because it is less affected by extreme values compared with the mean.

| Column | Imputation Method | Replacement Value |
|---|---|---|
| trestbps | Median | 130 |
| chol | Median | 223 |
| thalch | Median | Calculated Median |
| oldpeak | Median | Calculated Median |
| ca | Median | Calculated Median |

Excel Formula:

```excel
=MEDIAN(range)
```

The median was calculated for each numerical column, and missing values were replaced using the corresponding median.

### 3.2 Categorical Missing Value Handling

Mode imputation was applied to categorical columns.

The most frequently occurring category was identified and used to replace missing values.

| Column | Imputation Method | Mode |
|---|---|---|
| fbs | Mode | FALSE |
| restecg | Mode | normal |
| exang | Mode | FALSE |
| slope | Mode | flat |
| thal | Mode | normal |

Excel Formulas:

Count categorical values:

```excel
=COUNTIF(range,"value")
```

Count TRUE values:

```excel
=COUNTIF(range,TRUE)
```

Count FALSE values:

```excel
=COUNTIF(range,FALSE)
```

The frequency of each category was counted to identify the most frequently occurring value.

## 4. Invalid Value Identification and Treatment

Certain numerical columns contained zero values that were treated as invalid or missing based on the dataset context.

### 4.1 Resting Blood Pressure (trestbps)

- Identified zero values.
- Treated zero as an invalid measurement.
- Replaced invalid zero values with the median value of 130.
- Missing values were also replaced using median imputation.

### 4.2 Cholesterol (chol)

- Identified zero values.
- Treated zero as an invalid cholesterol measurement for this preprocessing exercise.
- Replaced invalid zero values with the median value of 223.
- Missing values were also replaced using median imputation.

## 5. Valid Zero Values Retained

Not all zero values represent missing or invalid information.

The following columns contained meaningful zero values and were retained without modification.

| Column | Reason for Retaining Zero |
|---|---|
| ca | Zero indicates no major vessels colored by fluoroscopy. |
| oldpeak | Zero indicates no measured ST depression. |
| num | Zero represents the absence of diagnosed heart disease in the dataset's severity coding. |

This step helped prevent valid zero values from being incorrectly modified.

## 6. Data Quality Validation

After completing the preprocessing steps, the dataset was reviewed to ensure consistency.

The following data quality checks were performed:

- Missing value verification.
- Duplicate record verification.
- Invalid zero value verification.
- Numerical data consistency.
- Categorical value consistency.
- Validation of imputed values.
- Review of valid zero values.

### Summary of Data Cleaning Operations

| Column | Cleaning Action |
|---|---|
| trestbps | Median Imputation and Invalid Zero Replacement |
| chol | Median Imputation and Invalid Zero Replacement |
| thalch | Median Imputation |
| oldpeak | Median Imputation |
| ca | Median Imputation |
| fbs | Mode Imputation |
| restecg | Mode Imputation |
| exang | Mode Imputation |
| slope | Mode Imputation |
| thal | Mode Imputation |
| Duplicate Records | Removed |

---

# PART 2: INTERACTIVE DASHBOARD DEVELOPMENT USING POWER BI

## 7. Dashboard Overview

After completing data preprocessing, the cleaned dataset was used to develop an interactive Heart Disease Analysis Dashboard using Microsoft Power BI Desktop.

The dashboard was designed to explore:

- Patient demographics.
- Heart disease severity.
- Cholesterol levels.
- Resting blood pressure.
- Chest pain categories.
- Exercise-induced angina.
- Cardiac health indicators.

The dashboard includes KPI cards, multiple visualizations, interactive slicers, visual-level filters, and drill-down functionality.

## 8. KPI Cards

Three KPI cards were created to display important summary metrics.

| KPI | Description | Dashboard Value |
|---|---|---:|
| Total Patients | Total number of patient records | 920 |
| Average Cholesterol | Average cholesterol level | 241.60 |
| Average Heart Rate | Average maximum heart rate achieved | 137.69 |

These KPI cards provide a quick overview of the dataset and help users understand important healthcare metrics.

## 9. Dashboard Visualizations

### 9.1 Chest Pain Type Distribution

Visual Type: Pie Chart

Column Used: cp

Objective:

- Analyze the distribution of different chest pain categories.
- Compare the number of patients across chest pain types.
- Identify the most frequently occurring chest pain category.

Observation:

Asymptomatic chest pain represents the largest category in the dataset.

### 9.2 Cleveland Cholesterol Trend by Age

Visual Type: Line Chart

Columns Used:

- age
- chol
- dataset

Objective:

- Analyze average cholesterol levels across different age groups.
- Understand how cholesterol values vary with patient age.
- Focus on the Cleveland dataset for this visualization.

Filter Applied:

A visual-level filter was applied using the dataset column to display Cleveland dataset records only.

### 9.3 Exercise-Induced Angina Distribution

Visual Type: Donut Chart

Column Used: exang

Objective:

- Analyze the distribution of patients with and without exercise-induced angina.
- Compare TRUE and FALSE categories.
- Understand the distribution of exercise-related cardiac symptoms.

### 9.4 Heart Disease Severity by Gender

Visual Type: Stacked Column Chart

Columns Used:

- sex
- num

Objective:

- Compare heart disease severity between male and female patients.
- Analyze the distribution of different diagnosis severity levels.
- Understand how patient records are distributed across gender categories.

### 9.5 Thal and Slope Analysis

Visual Type: Stacked Bar Chart

Columns Used:

- thal
- slope

Objective:

- Analyze the relationship between Thalassemia categories and ST segment slope.
- Compare the distribution of different categories.
- Explore detailed cardiac indicators through hierarchical analysis.

### 9.6 Blood Pressure Trend by Age

Visual Type: Area Chart

Columns Used:

- age
- trestbps

Objective:

- Analyze resting blood pressure trends across different age groups.
- Observe variations in blood pressure measurements.
- Explore the relationship between patient age and resting blood pressure.

---

# PART 3: INTERACTIVE DASHBOARD FEATURES

## 10. Gender Slicer

Implemented a button-style slicer to filter dashboard information based on gender.

Available Selections:

- Female
- Male

Purpose:

Allows users to interactively filter the dashboard and explore patient characteristics and health indicators for different gender categories.

## 11. Drill-Down Functionality

Created a hierarchy using the following fields:

Thal → Slope

Purpose:

- Explore higher-level Thal categories.
- Drill down into detailed Slope categories.
- Understand relationships between different cardiac indicators.
- Provide a more detailed view of the underlying data.

## 12. Visual-Level Filtering

Applied a visual-level filter to the Cleveland Cholesterol Trend by Age chart.

Filter Applied:

- Dataset = Cleveland

Purpose:

To analyze cholesterol trends specifically within the Cleveland dataset without applying the same restriction to the entire dashboard.

## 13. Interactive Visualizations

Configured dashboard visuals to respond to user selections and slicer interactions.

This allows users to explore different patient categories and compare healthcare indicators dynamically.

## 14. KPI-Based Reporting

Used KPI cards to highlight important metrics and provide an overview of the dataset without requiring users to examine individual charts.

---

# PART 4: KEY DATA ANALYSIS INSIGHTS

## 15. Key Insights

Based on the dashboard visualizations, the following observations were identified:

1. Chest Pain Distribution: Asymptomatic chest pain represents the largest category among the available chest pain types.

2. Cholesterol Analysis: Cholesterol levels vary across different age groups in the Cleveland dataset.

3. Exercise-Induced Angina: The donut chart provides a comparison between patients with and without exercise-induced angina.

4. Gender-Based Analysis: Heart disease severity shows variation across male and female patient categories.

5. Thal and Slope Analysis: Combining Thal and Slope categories allows more detailed exploration of cardiac indicators.

6. Blood Pressure Analysis: The area chart helps explore resting blood pressure trends across different age groups.

---

# PART 5: TOOLS AND TECHNOLOGIES USED

## 16. Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Excel | Data Cleaning and Preprocessing |
| Microsoft Power BI Desktop | Interactive Dashboard Development |
| Power Query | Data Transformation |
| Excel Functions | Median and Categorical Frequency Calculations |
| Power BI Visualizations | Data Analysis and Reporting |
| Slicers | Interactive Data Filtering |
| Drill-Down Hierarchies | Detailed Category Analysis |
| KPI Cards | Summary Metric Reporting |

---

# PART 6: PROJECT OUTCOME

## 17. Data Preprocessing Achievements

- Inspected and understood the raw healthcare dataset.
- Identified and removed duplicate records.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using mode imputation.
- Identified and corrected invalid zero values.
- Preserved meaningful zero values in relevant medical attributes.
- Performed data quality checks to improve dataset consistency.

## 18. Power BI Achievements

- Developed an interactive healthcare analytics dashboard.
- Created three KPI cards for important summary metrics.
- Designed six different data visualizations.
- Implemented a gender-based button slicer.
- Applied visual-level filtering.
- Created a Thal and Slope drill-down hierarchy.
- Analyzed patient characteristics and heart disease patterns.
- Presented insights through interactive visualizations.

---

# Conclusion

This project demonstrates an end-to-end data analytics workflow using Microsoft Excel and Power BI.

The preprocessing phase helped prepare the raw healthcare dataset by handling missing values, duplicate records, and invalid measurements.

The Power BI phase transformed the cleaned dataset into an interactive dashboard with KPIs, charts, slicers, filters, and drill-down functionality.

The final dashboard provides an interactive way to explore patient characteristics, cholesterol levels, blood pressure trends, chest pain distribution, exercise-induced angina, and heart disease severity.

Overall, this project demonstrates practical skills in data cleaning, data quality validation, exploratory data analysis, KPI reporting, and interactive dashboard development using Microsoft Excel and Power BI.

---

## Skills Demonstrated

- Data Cleaning
- Data Preprocessing
- Missing Value Treatment
- Median and Mode Imputation
- Duplicate Removal
- Data Quality Validation
- Microsoft Excel
- Microsoft Power BI
- Power Query
- KPI Development
- Data Visualization
- Interactive Dashboard Design
- Slicers and Filters
- Drill-Down Analysis
- Exploratory Data Analysis

---

## Project Details

Project Name: Heart Disease Analysis

Tools: Microsoft Excel, Microsoft Power BI

Domain: Healthcare Data Analytics

Project Type: End-to-End Data Analytics Project
