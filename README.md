# Three Essays on Contracting Out in Education and School District Outcomes

Data cleaning and analysis code for my doctoral dissertation (Ph.D., Public Management and Policy,
Andrew Young School of Policy Studies, Georgia State University, August 2026).

The dissertation studies contracting out in K-12 education through three essays:

| Essay | Question | Data | Method |
|---|---|---|---|
| 1 (Chapter 2) | How does charter school competition affect the financial condition of Georgia school districts? | Georgia districts, 2015-2019 | Instrumental variables (2SLS) with district and year fixed effects |
| 2 (Chapter 3) | Does contracting out affect school districts' cost of borrowing? | National panel of general obligation bonds, 2011-2019 | Heckman two-step selection model |
| 3 (Chapter 4) | Did Georgia's charter system reform improve district outcomes? | 172 Georgia districts, 2004-2014 | Staggered synthetic difference-in-differences |

## What is in this repository

This is the research code as I wrote and used it, in R Markdown (data collection, cleaning, descriptive analysis)
and Stata (models). The scripts are long working files: they include exploratory checks and notes to myself.

```
shared/                         building blocks used by more than one essay
  Web_Scraping.Rmd              downloads: GaDOE and GOSA files, Census ACS, BLS and BEA APIs
  Data_Cleaning_District.Rmd    district-level data: NCES (CCD, F-33), GOSA, test scores, district IDs, charter-system status
  Data_Cleaning_School.Rmd      school-level data
  Chapter 2_CPI.Rmd             CPI deflator

essay1_charter_competition/
  Data_Cleaning_Chapter2.Rmd    cleaning for Essay 1: charter share, covariates, fiscal variables
  Data_Cleaning_Essay1.Rmd      tidier rewrite of the charter-share part (in progress)
  Chapter2_Data_Analysis.Rmd    final assembly, instruments, need-capacity measures, export to Stata
  stata_2sls.do                 2SLS models

essay2_borrowing_costs/
  Chapter3_DataCleaning.Rmd     bond, rating and district data; issuer-to-district matching
  Chapter3_Analysis.Rmd         descriptive statistics and analysis
  mannual_heckman_panel.do      Heckman two-step models
  xtheckmanfe_chapter3.do       panel selection model

essay3_charter_systems/
  Essay3_DataCleaning.Rmd       test scores (CRCT), attendance, graduation, covariates, final panel
  Essay3_Descriptive.Rmd        descriptive statistics and figures
```

## How the scripts connect

- `shared/Web_Scraping.Rmd` and `shared/Data_Cleaning_District.Rmd` run first. They save intermediate files
  (district IDs, NCES, GOSA, BEA, BLS, ACS) that the essay scripts read.
- Essay 1: `Data_Cleaning_Chapter2.Rmd` -> `Chapter2_Data_Analysis.Rmd` -> `stata_2sls.do`
- Essay 2: `Chapter3_DataCleaning.Rmd` -> `Chapter3_Analysis.Rmd` and the two `.do` files
- Essay 3: `Data_Cleaning_District.Rmd` -> `Essay3_DataCleaning.Rmd` -> `Essay3_Descriptive.Rmd`

## Data

No data are included in this repository.

- **Public sources:** NCES Common Core of Data and F-33 finance survey (including ELSI exports), Georgia
  Department of Education, Governor's Office of Student Achievement (GOSA), Census ACS and SAIPE,
  Stanford Education Data Archive, BEA regional accounts, BLS (CPI, LAUS, QCEW).
- **Licensed sources (Essay 2):** Mergent municipal bond data, IPREO, and Moody's ratings. These cannot be shared.

## Running the code

- File paths in the scripts point to folders on my own computers and need to be changed to run elsewhere.
- API keys are not stored in the scripts. They are read from environment variables
  (`CENSUS_API_KEY`, `BLS_API_KEY`, `BEA_API_KEY`), which can be set in `.Renviron`.
- Main R packages: tidyverse, data.table, readxl, haven, sf, tidycensus, fixest.
  Stata packages: ivreg2, ivreghdfe, reghdfe, weakiv, xtheckmanfe, estout.

## Contact

Eun Joo Kwon
