# Task 1: Data Cleaning and Preprocessing

## Objective
Clean and prepare a raw dataset so that it is ready for analysis.

## Dataset
Customer Personality Analysis (Kaggle). It contains customer details, spending, purchases and campaign responses.

## Tool used
Microsoft Excel

## Problems found and changes made

| Problem | What I did | Affected |
|---|---|---|
| Duplicate rows | Checked with Remove Duplicates | None found |
| Unrealistic birth years (1893, 1899, 1900) | Deleted the rows | 3 rows |
| Invalid income (666,666) | Deleted the row | 1 row |
| Dates stored as text | Converted to real dates in dd-mm-yyyy format | 1,324 cells in the raw file |
| Inconsistent Education values | Changed `Phd` to `PhD` and `2N Cycle` to `2nd Cycle` | 686 rows in the final data |
| Columns with only one value (`Z_CostContact`, `Z_Revenue`) | Deleted the columns | 2 columns |
| Inconsistent column names | Renamed to lowercase with underscores | All columns |

## Result

| | Rows | Columns |
|---|---|---|
| Before | 2,240 | 29 |
| After | 2,236 | 27 |

## Notes
- I used the median for missing incomes because very high incomes affect the average more.
- I kept incomes of about 154,000 to 162,000 because they are high but possible.
- 182 rows match an earlier row in everything except the ID. I kept them because their IDs are different.

## Files
- `marketing_campaign_raw.xlsx`: original dataset
- `cleaned_marketing_campaign.xlsx`: cleaned dataset

## What I learned
- How to find and handle missing values, duplicates and invalid values
- How to convert text dates into real dates in Excel
- Why each change should be checked and recorded
