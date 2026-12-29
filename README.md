# Task 1- Data Cleaning and Preprocessing: Customer Personality Analysis

## Overview
This project cleans and prepares the Customer Personality Analysis dataset from Kaggle for analysis. All work was done in Microsoft Excel.

| | Rows | Columns |
|---|---|---|
| Raw data | 2,240 | 29 |
| Cleaned data | 2,236 | 27 |

## Cleaning Steps
### 1. Duplicate check
Checked the data using Remove Duplicates in Excel. No duplicate rows were found, so no rows were removed.

### 2. Invalid birth years
Removed 3 rows with birth years 1893, 1899 and 1900. These customers would have been 114 to 121 years old in 2014, which is not realistic. The correct birth years were not available, so the rows were deleted.

### 3. Missing Values 
Found 24 missing values in Income. Kept them blank (null) because the real incomes are unknown. All other columns are complete.

### 4. Invalid income
Removed 1 row with an income of 666,666, which appears to be a placeholder. The next highest income is 162,397. Other high incomes were kept because they are realistic.

### 5. Date format
Converted 1,324 dates stored as text into real dates and applied the dd-mm-yyyy format to the whole column. This allows correct sorting, filtering and date calculations.

### 6. Text standardization
Corrected the Education labels: "Phd" to "PhD" and "2N Cycle" to "2nd Cycle".

### 7. Unnecessary columns
Removed Z_CostContact and Z_Revenue. Each held a single value in every row, so they added no information.

### 8. Column names
Renamed all columns to lowercase with underscores for consistency and easier use in SQL.

## Files
- `marketing_campaign_raw.xlsx`: original dataset
- `cleaned_marketing_campaign.xlsx`: cleaned dataset

## Tools
Microsoft Excel
