# Sales Data Automation Dashboard

A sales lead data processing and Power BI reporting project that uses Excel/Power Query transformations, validation rules, processed datasets, and interactive dashboard reporting.

## Overview
This project transforms raw lead data into processed, validated datasets using Excel and Power Query. It validates company names, phone numbers, email addresses, and locations against standardized reference files and predefined rules. The cleaned dataset is then visualized using Power BI, providing insights into data quality, regional distribution, and lead sources.

## Project Workflow

Raw Sales Lead Data
        ↓
Reference / Validation Data
        ↓
Excel / Power Query Processing
        ↓
Processed Dataset
        ↓
Power BI Dashboard

## Data Sources
The source files are located in the `Master Excel File/` directory:

| File | Purpose |
|------|---------|
| `RAW_DATA.csv` | Raw sales lead data (10,000 records) |
| `INDUSTRY_LOOKUP.csv` | Industry reference data |
| `STATE_LOOKUP.csv` | State/reference mapping data |
| `VALIDATION_RULES.csv` | Validation rules containing regex patterns for phone, email, and ZIP code formatting, and a list of valid state codes |

## Data Processing & Validation
Data processing is performed in Excel/Power Query to standardize and validate the raw input data. Features include:
- Standardization of company names, addresses, and industries
- Formatting of phone numbers
- Detection of duplicate records
- Assigning geographical information based on state lookups
- Evaluating missing fields

## Data Quality Framework
The project implements a data quality assessment system resulting in a numeric score and status category for each record:
- **Data Quality Score:** Evaluated based on missing fields and adherence to formatting rules (on a 100-point scale).
- **Validation Status:** Records are categorized into tiers such as `PREMIUM`, `APPROVED`, `REVIEW_REQUIRED`, and `NEEDS_CLEANUP`.
- **Cleanliness Report:** Summarizes data hygiene issues encountered per record.

## Processed Data
The results of the data-cleaning and validation workflow are stored in `Processed_Data.xlsx`, which contains the following key sheets:

### ProcessRawData
Contains the validated dataset with fields including, but not limited to:
- `Lead_ID`, `Company_Name`, `Contact_Person`, `Phone_Number`, `Email_Address`
- Data Quality indicators (`Data_Quality_Score`, `Validation_Status`, `Cleanliness_Report`)
- Processing metadata (`Import_Date`, `Process_DateTime`, `Account_Manager`)
- Duplicate detection flags (`Is_Duplicate`, `Duplicate_Reason`)

### ErrorLogging
Logs errors encountered during processing. Key fields include:
- Original record information
- `Error_Categories`, `Error_Severity`, `Cleanup_Priority`
- `Fixability_Assessment`, `Recommended_Actions`, `Business_Impact`

## Power BI Dashboard
The `Sales_Dashboard.pbix` file visualizes the processed dataset. It connects to the transformed data to provide reporting capabilities related to the sales leads, focusing on data quality, distributions, and other key business insights.

## Key Metrics / Results
Based on the current output data in `Processed_Data.xlsx`:
- **Total Records Processed:** 8,088
- **Mean Data Quality Score:** ~97.38
- **Validation Tiers:** The majority of processed records achieve `PREMIUM` (7,174) or `APPROVED` (751) status.
- **Tracked Errors:** 5,036 instances logged in the ErrorLogging dataset.

## Tools & Technologies
- Microsoft Excel
- Power Query
- Power BI

## Repository Structure

```text
sales-data-automation-dashboard/
│
├── Master Excel File/
│   ├── INDUSTRY_LOOKUP.csv
│   ├── RAW_DATA.csv
│   ├── STATE_LOOKUP.csv
│   └── VALIDATION_RULES.csv
│
├── Processed_Data.xlsx
├── Sales_Dashboard.pbix
└── README.md
```