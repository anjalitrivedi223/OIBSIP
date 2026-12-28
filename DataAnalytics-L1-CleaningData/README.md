# Cleaning Data: Cafe Sales

## Objective
Turn a messy cafe sales dataset into a clean, analysis-ready dataset.

## Dataset
Cafe Sales - Dirty Data for Cleaning Training (Kaggle): 10,000 rows, 8 columns.

## Tools
Python, pandas, Jupyter (JupyterLite)

## Cleaning Steps
- Replaced "ERROR" and "UNKNOWN" with missing values
- Corrected numeric and date data types
- Recovered values using Total Spent = Quantity x Price Per Unit
- Filled missing Item, Payment Method and Location with "Unknown"
- Removed rows that could not be recovered
- Checked duplicates, value ranges and outliers (IQR)

## Result
Rows: 10,000 to 9,514. Duplicates: 0. Nulls: 0.

## Files
- data_cleaning.ipynb
- dirty_cafe_sales.csv
- cleaned_cafe_sales.csv
