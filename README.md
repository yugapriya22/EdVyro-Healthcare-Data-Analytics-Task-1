# Healthcare Data Governance and Cleaning

**Internship:** EdVyro  
**Domain:** Data Analytics – Healthcare / Pharmacy  
**Task:** Task 1

## Project Overview

This project focuses on healthcare data governance, privacy-aware field classification, data validation, and cleaning using Python.

## Objectives

- Classify dataset fields based on privacy sensitivity.
- Document why the sample is de-identified.
- Validate data types, ranges, missing values, and duplicate PatientIDs.
- Apply cleaning rules without inventing clinical values.

## Tools Used

- Python
- Pandas
- NumPy
- Google Colab

## Dataset Description

The sample dataset contains 10 patient records and 10 fields, including demographic and clinical information.

## Methodology

1. Loaded and inspected the dataset.
2. Classified fields into pseudonymous identifier, demographic, and clinical categories.
3. Checked data types, missing values, and duplicate PatientIDs.
4. Applied validation rules for age, dosage, treatment duration, readmission status, and blood pressure format.
5. Exported the cleaned dataset and supporting documentation.

## Validation Results

| Check | Result |
|---|---:|
| Total Records | 10 |
| Total Columns | 10 |
| Missing Values | 0 |
| Duplicate PatientIDs | 0 |
| Invalid Age Values | 0 |
| Invalid Dosage Values | 0 |
| Invalid Treatment Duration | 0 |
| Invalid Readmission Values | 0 |
| Invalid Blood Pressure Formats | 0 |

## Deliverables

- Python Notebook
- Cleaned Patient Records
- Data Dictionary
- Exception Log
- Validation Summary

## Conclusion

The dataset passed all implemented validation checks. No corrections were required because no invalid records were identified. Original clinical values were preserved without inventing or assuming missing information.
