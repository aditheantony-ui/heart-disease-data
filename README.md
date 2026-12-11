# Heart Disease UCI Dataset - Data Preprocessing Using Excel

## Project Overview

This project focuses on preprocessing the Heart Disease UCI Dataset using Microsoft Excel. The objective was to clean the dataset by handling missing values, removing duplicate records, correcting invalid values, and preparing the data for further analysis.

---

## Dataset Features

| Column Name | Description |
|------------|-------------|
| id | Patient Identifier |
| age | Age of Patient |
| sex | Gender of Patient |
| dataset | Source Dataset |
| cp | Chest Pain Type |
| trestbps | Resting Blood Pressure |
| chol | Serum Cholesterol |
| fbs | Fasting Blood Sugar |
| restecg | Resting Electrocardiographic Results |
| thalach | Maximum Heart Rate Achieved |
| exang | Exercise Induced Angina |
| oldpeak | ST Depression Induced by Exercise Relative to Rest |
| slope | Slope of Peak Exercise ST Segment |
| ca | Number of Major Vessels Colored by Fluoroscopy |
| thal | Thalassemia Status |
| num | Heart Disease Diagnosis |

---

# Data Preprocessing Performed

## 1. Duplicate Record Handling

Duplicate records were identified and removed using Excel's Remove Duplicates feature.

---

## 2. Missing Value Handling

### Numerical Columns

Median imputation was used for numerical attributes.

| Column | Method |
|----------|----------|
| trestbps | Missing values replaced using Median (130) |
| chol | Missing values replaced using Median (223) |
| thalach | Missing values replaced using Median (140) |
| oldpeak | Missing values replaced using Median |
| ca | Missing values replaced using Median |

### Categorical Columns

Mode imputation was used for categorical attributes.

| Column | Mode Used |
|----------|----------|
| fbs | FALSE |
| restecg | normal |
| exang | FALSE |
| slope | flat |
| thal | normal |

---

## 3. Invalid Value Processing

### Resting Blood Pressure (trestbps)

- Missing values replaced using Median (130)
- Invalid zero values replaced using Median (130)

### Cholesterol (chol)

- Missing values replaced using Median (223)
- Invalid zero values replaced using Median (223)

---

## 4. Valid Zero Values Retained

The following columns contain valid zero values and were not modified:

| Column |
|----------|
| ca |
| oldpeak |
| num |

---

## 5. Data Quality Checks

The dataset was reviewed for:

- Missing values
- Duplicate records
- Invalid values
- Numerical consistency
- Categorical consistency

---

## Excel Functions Used

### Median

```excel
=MEDIAN(range)
```

### Count Categorical Values

```excel
=COUNTIF(range,"value")
```

### Count TRUE Values

```excel
=COUNTIF(range,TRUE)
```

### Count FALSE Values

```excel
=COUNTIF(range,FALSE)
```

---

## Summary of Cleaning Actions

| Column | Action Performed |
|----------|----------|
| trestbps | Median Imputation |
| chol | Median Imputation |
| fbs | Mode Imputation |
| restecg | Mode Imputation |
| thalach | Median Imputation |
| exang | Mode Imputation |
| slope | Mode Imputation |
| ca | Median Imputation |
| oldpeak | Median Imputation |
| thal | Mode Imputation |

---

## Tools Used

- Microsoft Excel

---

## Result

The Heart Disease UCI Dataset was successfully preprocessed by:

- Removing duplicate records
- Handling missing values
- Replacing invalid values
- Applying median imputation to numerical variables
- Applying mode imputation to categorical variables
- Preparing the dataset for further analysis and visualization

The cleaned dataset is ready for data analytics and reporting.
