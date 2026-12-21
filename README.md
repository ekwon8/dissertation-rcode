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

No data are stored in this repository. The tables list each source, what the code takes from it, and the essay
that uses it. Full references are at the end.

### Georgia state sources

| Source | Data | Used for | Essay |
|---|---|---|---|
| Georgia Department of Education (GaDOE) | Criterion-Referenced Competency Tests (CRCT) results by school, grade and subject, 2004-2014 | Share of students meeting the standard in reading and math, grades 3, 5 and 8 | 3 |
| GaDOE | Full-time equivalent (FTE) enrollment by race/ethnicity and gender | Enrollment counts and student composition | 1, 3 |
| GaDOE | List of charter systems and their first contract year | Charter system status by district and year | 1, 3 |
| Governor's Office of Student Achievement (GOSA), downloadable data | Enrollment by subgroup programs; attendance; graduation rate; certified personnel; revenues and expenditures | Student composition (race, English learners, economic disadvantage, disability), attendance and graduation outcomes, district finance | 1, 3 |
| GOSA | Georgia Milestones End-of-Grade Lexile scores, school level, 2015-2019 | District reading performance | 1 |
| GOSA | List of Investing in Educational Excellence (IE2) / Strategic Waivers School Systems | IE2 status by district and year | 1, 3 |
| Annual sales ratio studies (property tax digest), 2010-2019 | Equalized property tax digest by school system | Local tax base | 1 |
| State charter and commission charter school lists, with school locations | State-authorized charter schools and their addresses | State charter enrollment share by district | 1 |

### Federal and national sources

| Source | Data | Used for | Essay |
|---|---|---|---|
| NCES Common Core of Data (CCD), Local Education Agency Universe Survey | District directory, type, enrollment, staff | District list and identifiers; enrollment, teachers, charter schools per district | 1, 2, 3 |
| NCES CCD, Elementary/Secondary Information System (ELSI) table exports | District tables, 2003-04 to 2018-19; school tables | Enrollment, staffing, locale, number of charter schools, charter enrollment share | 1, 2, 3 |
| NCES CCD, School District Finance Survey (F-33) | Revenues, expenditures, debt, capital outlay | Per-pupil finance variables | 1, 2, 3 |
| NCES Education Demographic and Geographic Estimates (EDGE) | Geographic relationship files; Comparable Wage Index for Teachers (CWIFT) | District-to-county links; teacher cost index | 1, 3 |
| NCES Private School Universe Survey | Private schools in Georgia, 2004-2018 | Private schools by district | shared |
| U.S. Census Bureau, American Community Survey 5-year estimates (API) | Education, age, housing, income by school district and county | Community characteristics | 1, 2 |
| U.S. Census Bureau, Small Area Income and Poverty Estimates (SAIPE) | School-age children in poverty by school district | Child poverty rate | 2 |
| U.S. Census Bureau, TIGER/Line boundary files (through the `tigris` package) | Unified school district boundaries, Georgia, 2019 | Assigning school locations to districts | 1 |
| U.S. Census Bureau, 2017 Census of Governments, government units | Names and identifiers of school district governments | Matching bond issuers to districts | 2 |
| U.S. Bureau of Economic Analysis, regional accounts (table CAINC1, API) | County personal income and population, 2004-2019 | Per capita personal income | 3 |
| U.S. Bureau of Labor Statistics (BLS) | Consumer Price Index for All Urban Consumers, annual average | Converting dollars to real terms | 1, 2, 3 |
| BLS Local Area Unemployment Statistics (API) | County unemployment, 2004-2019 | Unemployment rate | shared |
| BLS Quarterly Census of Employment and Wages | County private-sector average weekly wage | Private wage measure | 1 |
| Stanford Education Data Archive (SEDA), versions 5.0 and 6.0 | District test score estimates | District achievement | 2, shared |
| National Neighborhood Data Archive (NaNDA), ICPSR 38506 | County voter registration, turnout and partisanship, 2004-2018 | County voter turnout | 2, shared |

"Shared" means the source is prepared in the `shared/` scripts and is available to all essays.

### Licensed sources (Essay 2)

These were obtained through the Municipal Securities Laboratory at Georgia State University and cannot be shared.

| Source | Data | Used for |
|---|---|---|
| Mergent municipal bond database | Bond and issue characteristics; Moody's ratings and rating history | Bond-level variables, credit ratings |
| Ipreo | True interest cost of new issues | Borrowing cost |
| The Bond Buyer | Bond Buyer 20-Bond General Obligation Index, 2011-2019 | Market interest rate at the time of sale |

## Notes on running the code

- File paths in the scripts point to folders on my own computers and need to be changed to run elsewhere.
- API keys are not stored in the scripts. They are read from environment variables
  (`CENSUS_API_KEY`, `BLS_API_KEY`, `BEA_API_KEY`), which can be set in `.Renviron`.
- Main R packages: tidyverse, data.table, readxl, haven, sf, tidycensus.

## How to cite

The dissertation:

> Kwon, E. J. (2026). *Three essays on contracting out in education and school district outcomes* [Doctoral dissertation, Georgia State University]. ScholarWorks @ Georgia State University. https://scholarworks.gsu.edu/entities/publication/8692991c-33ce-4228-b5eb-5352ead80307

This code:

> Kwon, E. J. (2026). *Dissertation data cleaning code* [Computer software]. GitHub. https://github.com/ekwon8/dissertation-rcode

## References for the data

Clary, W., Gomez-Lopez, I. N., Chenoweth, M., Gypin, L., Clarke, P., Noppert, G., Li, M., & Kollman, K. (2024). *National Neighborhood Data Archive (NaNDA): Voter registration, turnout, and partisanship by county, United States, 2004-2022* (ICPSR 38506; Version V2) [Data set]. Inter-university Consortium for Political and Social Research. https://doi.org/10.3886/ICPSR38506.v2

Georgia Department of Education. (n.d.-a). *Criterion-Referenced Competency Tests (CRCT) results* [Data set].

Georgia Department of Education. (n.d.-b). *Full-time equivalent (FTE) enrollment by ethnicity/race and gender* [Data set]. https://app3.doe.k12.ga.us/ows-bin/owa/fte_pack_ethnicsex.download_sys

Governor's Office of Student Achievement. (n.d.). *Downloadable data* [Data set]. State of Georgia. https://download.gosa.ga.gov/

Ipreo. (n.d.). [Municipal bond new-issue data, including true interest cost] [Data set]. Obtained through the Municipal Securities Laboratory, Georgia State University.

Mergent. (2020). [Municipal bond issue, bond and ratings data] [Data set]. Obtained through the Municipal Securities Laboratory, Georgia State University.

National Center for Education Statistics. (n.d.-a). *Common Core of Data (CCD): Local Education Agency Universe Survey and School District Finance Survey (F-33)* [Data set]. U.S. Department of Education, Institute of Education Sciences. https://nces.ed.gov/

National Center for Education Statistics. (n.d.-b). *Education Demographic and Geographic Estimates (EDGE): Geographic relationship files and Comparable Wage Index for Teachers* [Data set]. U.S. Department of Education, Institute of Education Sciences. https://nces.ed.gov/programs/edge/

National Center for Education Statistics. (n.d.-c). *Elementary/Secondary Information System (ELSI)* [Data set]. U.S. Department of Education, Institute of Education Sciences. https://nces.ed.gov/

National Center for Education Statistics. (n.d.-d). *Private School Universe Survey (PSS)* [Data set]. U.S. Department of Education, Institute of Education Sciences. https://nces.ed.gov/surveys/pss/

Reardon, S. F., Ho, A. D., Shear, B. R., Fahle, E. M., Saliba, J., & Kalogrides, D. (2025). *Stanford Education Data Archive* (Version 6.0) [Data set]. Stanford University. https://doi.org/10.25740/xh833nn4025

The Bond Buyer. (n.d.). *Bond Buyer 20-Bond GO Index* [Data set].

U.S. Bureau of Economic Analysis. (n.d.). *Regional economic accounts: Personal income summary (CAINC1)* [Data set]. https://www.bea.gov/

U.S. Bureau of Labor Statistics. (n.d.-a). *Consumer Price Index for All Urban Consumers (CPI-U)* [Data set]. https://www.bls.gov/

U.S. Bureau of Labor Statistics. (n.d.-b). *Local Area Unemployment Statistics* [Data set]. https://www.bls.gov/lau/tables.htm

U.S. Bureau of Labor Statistics. (n.d.-c). *Quarterly Census of Employment and Wages* [Data set]. https://www.bls.gov/

U.S. Census Bureau. (n.d.-a). *American Community Survey 5-year estimates* [Data set]. https://www.census.gov/

U.S. Census Bureau. (n.d.-b). *Census of Governments, 2017: Government units* [Data set]. https://www.census.gov/

U.S. Census Bureau. (n.d.-c). *Small Area Income and Poverty Estimates (SAIPE)* [Data set]. https://www.census.gov/

U.S. Census Bureau. (2019). *TIGER/Line shapefiles: Unified school districts, Georgia* [Data set]. https://www.census.gov/

Notes: the code reads the 2004-2018 release of the NaNDA file and also Version 5.0 of the Stanford Education Data
Archive. Sources listed without a specific link (the sales ratio studies, charter school lists and the Bond Buyer
index) were obtained as files.

## Contact

Eun Joo Kwon
