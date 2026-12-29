# Task 1- Data Cleaning and Preprocessing: Customer Personality Analysis

## Overview
This project cleans and prepares the Customer Personality Analysis dataset from Kaggle for analysis. All work was done in Microsoft Excel.

| | Rows | Columns |
|---|---|---|
| Raw data | 2,240 | 29 |
| Cleaned data | 2,236 | 27 |

## Cleaning Steps

### 1. Duplicate check
Duplicate records can inflate totals and counts. No duplicate rows were found. 182 rows match an earlier row in every column except the ID, and these were kept because each has a unique customer ID.

### 2. Invalid birth years
Removed 3 rows with birth years 1893, 1899 and 1900. The records cover 2012 to 2014, so these customers would have been over 110 years old. The correct values could not be verified.

### 3. Invalid income
Removed 1 row with an income of 666,666, which appears to be a placeholder. The next highest income is 162,397. Other high incomes were kept because they are realistic.

### 4. Date format
Converted 1,324 dates stored as text into real dates and applied the dd-mm-yyyy format to the whole column. This allows correct sorting, filtering and date calculations.

### 5. Text standardization
Corrected the Education labels: "Phd" to "PhD" and "2N Cycle" to "2nd Cycle".

### 6. Unnecessary columns
Removed Z_CostContact and Z_Revenue. Each held a single value in every row, so they added no information.

### 7. Column names
Renamed all columns to lowercase with underscores for consistency and easier use in SQL.

## Files
- `marketing_campaign_raw.xlsx`: original dataset
- `cleaned_marketing_campaign.xlsx`: cleaned dataset

## Tools
Microsoft Excel
