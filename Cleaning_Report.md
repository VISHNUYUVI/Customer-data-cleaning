# Customer Data Cleaning Report

## Objective

Prepare a consistent customer dataset for operational use while preserving original meaning and making unresolved items visible for review.

## Source

- File: `Portfolio_Project1_Messy_Customer_Data.csv`
- Input records: 100
- Output records: 100
- Duplicate customer IDs found: 0

## Data-quality findings and treatment

| Field | Finding | Treatment | Records |
|---|---|---|---:|
| CustomerName | Mixed capitalization | Standardized to title case | 10 |
| Phone | Inconsistent spacing and country-code presentation | Standardized to `+91 XXXXX XXXXX` | 100 |
| City | Inconsistent capitalization | Standardized city labels | 5 |
| SignupDate | Mixed date separators | Converted to `YYYY-MM-DD` | 100 |
| Status | Missing values | Set to `Unknown` | 30 |
| Email | Missing values | Retained blank and flagged | 8 |
| City | Missing values | Retained blank and flagged | 4 |
| OrderValue | Negative values | Retained and flagged for business review | 2 |

## Validation results

- All customer IDs are unique.
- All dates are valid and stored in one format.
- All valid phone numbers use one consistent display format.
- City labels use a consistent format where values are available.
- Records needing manual attention appear in the `ReviewFlag` column.

## Important data-handling decisions

No missing email addresses or city values were invented. Negative order values were not converted to positive values because they may represent returns, refunds, or credits. These records remain visible for business confirmation.

## Workbook contents

- **Summary**: key results, distribution of customer status, and review policy.
- **Cleaned Data**: final standardized customer records and review flags.
- **Raw Data**: unmodified source records for traceability.
- **Cleaning Log**: issue-by-issue record of the work performed.

This is a self-created practice project using fictional data. No real client information is included.
