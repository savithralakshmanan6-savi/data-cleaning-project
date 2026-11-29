# Data Cleaning & Structural Validation

Cleaned a messy sales dataset using Microsoft Excel.

## Problems found and fixes
- Duplicate rows: removed with Data > Remove Duplicates
- Bracket stock codes in Client names: removed with Find & Replace
- Capital letters and spaces in Client and Contact: fixed with PROPER and TRIM
- Department and Region joined by "_": split with Text to Columns
- Blank Payment values: filled with "Unknown"
- Rows with missing Revenue/Profit that could not be recalculated: removed
- Date format: changed to yyyy-mm-dd

## Files
- cleaned_sales.xlsx: cleaned data
