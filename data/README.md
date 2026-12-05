# Data Sources and Acquisition Instructions

This project uses publicly available healthcare datasets from the Agency for Healthcare Research and Quality (AHRQ) and the Centers for Medicare & Medicaid Services (CMS).

The datasets are analyzed independently to examine individual healthcare expenditure and hospital financial outcomes.

## Medical Expenditure Panel Survey (MEPS)

**Dataset:** 2022 Full-Year Consolidated Data File (HC-243)

**Source:** Agency for Healthcare Research and Quality (AHRQ)

**Official website:** https://meps.ahrq.gov/mepsweb/

### Data Preparation

- Obtain the 2022 Full-Year Consolidated Data File (HC-243).
- Convert the source dataset to Excel format if necessary.
- Preserve the original variable names and data values.
- Save the file as `h243.xlsx`.
- Place the file in the local `data/` directory.

## CMS Hospital Provider Cost Report

**Dataset:** Hospital Provider Cost Report, 2023

**Source:** Centers for Medicare & Medicaid Services (CMS)

**Official website:** https://www.cms.gov/data-research/statistics-trends-and-reports/cost-reports

**CMS Data Portal:** https://data.cms.gov/

### Data Preparation

- Obtain the Hospital Provider Cost Report dataset for the specified reporting year.
- Preserve the original column names and data values.
- Save the file as `Hospital_Provider_Cost_Report_2023.csv`.
- Place the file in the local `data/` directory.

## Expected Local Directory Structure

```text
data/
├── README.md
├── h243.xlsx
├── Hospital_Provider_Cost_Report_2023.csv
└── local_outputs/
```

The `local_outputs/` directory is used for generated analytical outputs.

## Data Processing

All analytical data processing is implemented within the [Healthcare Analytics Notebook](../notebooks/healthcare_analytics.ipynb), including:

- Data ingestion and exploratory analysis
- Data cleaning and missing-value treatment
- Feature engineering and selection
- Numerical scaling and categorical encoding
- Target transformation
- Training and testing data partitioning
- Regression and clustering preparation

No additional manual analytical preprocessing is required before executing the notebook, provided the input files match the expected source versions and schema.

## Data Storage and Responsible Use

Raw datasets are not included in this GitHub repository due to their size and responsible data management considerations.

Raw input files, intermediate datasets, and generated row-level analytical outputs should remain in the local environment and should not be committed to GitHub.

Users should review applicable data-use terms and documentation before using or redistributing any records.

## Reproducibility

To reproduce the analysis:

- Obtain the original dataset versions.
- Preserve the original column names and data values.
- Install the required Python dependencies.
- Place both datasets in the local `data/` directory.
- Execute the healthcare analytics notebook.

Consistent source data and compatible software dependencies are necessary to reproduce the reported analytical results.
