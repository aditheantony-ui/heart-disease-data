# Heart Disease UCI Dataset - Data Preprocessing

## Project Overview
This project focuses on preprocessing the Heart Disease UCI Dataset using Microsoft Excel. The objective was to clean the dataset and prepare it for further analysis and visualization.

## Dataset Information
The dataset contains patient health records and heart disease-related attributes.

## Preprocessing Steps Performed

### 1. Duplicate Records
- Duplicate records were identified and removed from the dataset.

### 2. Missing Value Handling

#### Numerical Columns
Missing values were replaced using the Median value of the respective column.

| Column | Method |
|----------|----------|
| trestbps | Median = 130 |
| chol | Median = 223 |
| thalach | Median = 140 |
| oldpeak | Median |
| ca | Median |

#### Categorical Columns
Missing values were replaced using the Mode (most frequent value).

| Column | Mode |
|----------|----------|
| fbs | FALSE |
| restecg | normal |
| exang | FALSE |
| slope | flat |
| thal | normal |

### 3. Invalid Value Treatment

#### Replaced Invalid Zero Values
The following columns contained invalid zero values which were treated as missing values and replaced using the median:

- trestbps
- chol

#### Valid Zero Values Retained
Zero values were retained in the following columns because they represent valid observations:

- ca
- oldpeak
- num

### 4. Data Validation
- Numerical columns were checked for missing values.
- Categorical columns were checked for missing values and mode imputation was applied.
- Invalid values were corrected.
- Dataset consistency was verified.

## Excel Functions Used

### Median
```excel
=MEDIAN(range)
```

### Mode (Categorical Columns)
```excel
=COUNTIF(range,"value")
```

### Missing Value Imputation
- Numerical columns → Median
- Categorical columns → Mode

## Result

The dataset was successfully preprocessed by:

- Removing duplicate records
- Handling missing values
- Replacing invalid values
- Applying median imputation for numerical attributes
- Applying mode imputation for categorical attributes
- Preparing the dataset for further analysis

## Tools Used

- Microsoft Excel

## Author

Data Preprocessing Project - Heart Disease UCI Dataset
