# Task 1: Excel Data Cleaning and Formatting

## Overview
This task focuses on cleaning and standardizing a real-world dataset using Microsoft Excel 2007.  
The **Netflix Movies and TV Shows** dataset was used to practice professional data preparation workflows.

## Dataset
- Source: Netflix Movies and TV Shows (Kaggle)
- Rows: ~8,800
- Format: CSV

## Tools Used
- Microsoft Excel 2007

## Cleaning Steps Performed
1. Preserved raw data in a separate file
2. Identified missing values using filters and conditional formatting
3. Standardized text fields using helper columns and the `TRIM()` function
4. Converted and validated date formats to `yyyy-mm-dd`
5. Ensured numeric consistency for release year
6. Removed duplicates safely using `show_id` as the key
7. Created a final cleaned dataset with data quality notes

## Files Included
```
data/
├── Raw_Data.xlsx
├── Cleaned_dataset.xlsx
└── cleaned_dataset.csv

## Key Learnings
- Importance of separating raw and processed data
- Safe transformation using helper columns
- Handling Excel 2007 formatting limitations
- Documenting data quality issues for transparency

## Final Output
A clean, structured dataset ready for analysis and visualization.
