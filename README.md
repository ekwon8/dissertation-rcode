# Dissertation data cleaning code

R code that collects, cleans and combines the data for my doctoral dissertation,
*Three Essays on Contracting Out in Education and School District Outcomes*
(Ph.D., Public Management and Policy, Andrew Young School of Policy Studies, Georgia State University, August 2026).

This repository contains data cleaning code only. It has no data, no analysis or model code, and no results.

## What the code builds

| Essay | Topic | Data built by the code |
|---|---|---|
| 1 (Chapter 2) | Charter school competition and the financial condition of Georgia school districts | District-by-year data for Georgia, 2009-2019: charter enrollment shares built from school-level records and school locations, district finance, student composition, and community characteristics |
| 2 (Chapter 3) | Contracting out and school districts' cost of borrowing | National data, 2011-2019: general obligation bond issues matched to school districts by issuer name, joined with district finance, enrollment, achievement and community characteristics |
| 3 (Chapter 4) | Georgia's charter system reform and district outcomes | Panel of 180 Georgia districts, 2004-2014 (1,980 district-years): test pass rates, attendance, graduation, charter system status, enrollment, staffing and finance |

## Files

```
shared/                         used by more than one essay
  Web_Scraping.Rmd              downloads: GaDOE and GOSA files, Census ACS, BLS and BEA APIs
  Data_Cleaning_District.Rmd    district-level data: NCES (CCD, F-33), GOSA, test scores, district IDs, charter system status

essay1_charter_competition/
  Data_Cleaning_Chapter2.Rmd    charter share, covariates and fiscal variables
  Data_Cleaning_Essay1.Rmd      tidier rewrite of the charter-share part (in progress)

essay2_borrowing_costs/
  Chapter3_DataCleaning.Rmd     bond, rating and district data; issuer-to-district matching

essay3_charter_systems/
  Essay3_DataCleaning.Rmd       test scores (CRCT), attendance, graduation, covariates, final panel
```

`shared/Web_Scraping.Rmd` and `shared/Data_Cleaning_District.Rmd` run first. They save intermediate files
(district IDs, NCES, GOSA, BEA, BLS, ACS) that the essay scripts read.

## What the cleaning involves

- Downloading files and calling APIs (GaDOE, GOSA, Census, BLS, BEA)
- Reading and stacking yearly files whose formats and variable names change over time (Excel, CSV, SAS, delimited text)
- Linking identifiers across sources (NCES, Census and state district IDs; counties; school locations)
- Spatial joins of school locations to district boundaries
- Name matching of bond issuers to school districts, including fuzzy matching with manual review
- Reshaping between long and wide panels, building lags and shares, and converting dollars to real terms with the CPI

## Data sources

- **Public:** NCES Common Core of Data and F-33 finance survey (including ELSI exports), Georgia Department of
  Education, Governor's Office of Student Achievement (GOSA), Census ACS and SAIPE, Stanford Education Data Archive,
  BEA regional accounts, BLS (CPI, LAUS, QCEW).
- **Licensed (Essay 2):** Mergent municipal bond data, IPREO, and Moody's ratings. These cannot be shared.

## Notes on running the code

- File paths in the scripts point to folders on my own computers and need to be changed to run elsewhere.
- API keys are not stored in the scripts. They are read from environment variables
  (`CENSUS_API_KEY`, `BLS_API_KEY`, `BEA_API_KEY`), which can be set in `.Renviron`.
- Main R packages: tidyverse, data.table, readxl, haven, sf, tidycensus.

## Contact

Eun Joo Kwon
