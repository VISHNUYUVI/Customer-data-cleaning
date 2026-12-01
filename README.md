# Customer Data Cleaning Portfolio

A practice data-cleaning project that demonstrates a structured Excel workflow for standardizing, validating, and documenting a customer dataset.

## Project overview

The source file contains 100 customer records with intentionally introduced quality issues. The goal was to deliver a consistent, reviewable dataset without inventing missing information or changing values that need business confirmation.

## Tools used

- Microsoft Excel-compatible workbook
- CSV data preparation

## Deliverables

- `Raw_Data.csv` — original practice dataset, unchanged
- `Cleaned_Customer_Data.xlsx` — polished workbook with Summary, Cleaned Data, Raw Data, and Cleaning Log sheets
- `Cleaning_Report.md` — detailed methodology and results
- Before-and-after previews for quick review

## Results

| Item | Result |
|---|---:|
| Source records | 100 |
| Cleaned records | 100 |
| Duplicate customer IDs found | 0 |
| Names standardized | 10 |
| Phone numbers standardized | 100 |
| Dates standardized | 100 |
| Missing emails retained and flagged | 8 |
| Missing cities retained and flagged | 4 |
| Missing statuses set to `Unknown` | 30 |
| Negative order values retained and flagged | 2 |

## Before and after

### Before: source data

![Raw data preview](before-raw-data.png)

### After: cleaned data

![Cleaned data preview](after-cleaned-data.png)

## Cleaning approach

1. Standardized customer names to title case.
2. Reformatted valid 10-digit phone numbers as `+91 XXXXX XXXXX`.
3. Standardized city capitalization and common variants.
4. Converted dates from mixed separators to `YYYY-MM-DD`.
5. Marked missing statuses as `Unknown`.
6. Retained missing emails and cities because a reliable replacement was unavailable.
7. Kept negative order values and flagged them for review because they may be valid returns or credits.

## Note

This is a self-created practice project. It contains no real client data.
