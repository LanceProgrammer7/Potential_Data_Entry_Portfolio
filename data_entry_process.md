# Customer Orders Data Cleaning

## Project overview
This project demonstrates basic data-entry review and data cleaning using a fictional customer-orders dataset. The original and cleaned CSV files are included for comparison.

## Files
- `after_sample.csv` — sample source data with inconsistent formatting and data-quality issues.
- `before_sample.csv` — cleaned records with consistent column names, dates, and values.

## Cleaning performed
- Trimmed extra spaces from customer names.
- Standardized email addresses to lowercase.
- Converted dates to the `YYYY-MM-DD` format.
- Removed the duplicate order (1006).
- Removed the row with a quantity of zero (order 1004).
- Standardized city capitalization.
- Converted currency values to numbers and added `line_total` (`quantity × unit_price`).

## Data notes
All records are fictional and created for portfolio demonstration. Blank email and city values were left blank rather than guessed. The record with a blank city was retained.

## Tools
CSV files can be viewed in spreadsheet software such as Excel or Google Sheets.
