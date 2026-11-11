# Student Data Documentation

## **Selected Source:** College Scorecard
### Data Documentation:
- [Documentation for the specific source within College Scorecard we used](https://collegescorecard.ed.gov/data/data-documentation/)

### Features:
- Provides earnings by institution, field of study, and credential level
- Includes tuition, debt, completion rates, and other college characteristics
- Best suited for standardized comparisons across many schools and majors
- Very accessible (Public downloadable datasets, API, good documentation / data dictionaries)

### Scope:
- California public universities (CSU / UC)
- Graduating Class of 2017-2018
  - We are using their one and five year median salary data

### Data sources used from [College Scorecard All Data Files ZIP](https://collegescorecard.ed.gov/data/):
- `FieldOfStudyData1718_1819_PP.csv`
  - Used for the 1 year median salary data for the class of 2017-2018
- `FieldOfStudyData2122_2223_PP.csv`
  - Used for the 5 year median salary data for the class of 2017-2018

**Note:** The last time that we downloaded this data was on November 10, 2026. At the time, College Scorecard reported that the data had last been updated on November 2, 2026


### Limitations of College Scorecard:
- **Title IV Students**: The dataset only includes students who are considered Title IV students
  - [See Definition for Title IV Students](https://www.congress.gov/crs-product/R43159)

## Rough Schema
- **Rows:** one row per institution x 4-digit CIP program x credential level
- **Columns:**
  - **Institution keys and metadata:**
    - `unitid`
    - `institution`
    - `system` (CSU/UC)
    - `city`
    - `state`
    - `undergrad_enrollment`
  - **Program identifiers:**
    - `cipcode`
    - `program`
    - `credlev`
    - `completions`
  - **Earnings:**
    - `earn_mdn_1yr`
    - `earn_mdn_4yr`
    - `earn_mdn_5yr`
    - `earn_count_1yr`
    - `earn_count_4yr`
    - `earn_count_5yr`
  - **Availability status:** (Scorecard withholds any cell with < 16 people, replaces with PS, different from absent data, but still not used)
    - `status_1yr`
    - `status_4yr`
    - `status_5yr`
    - `suppressed` = Scorecard value was listed as `PS`
    - `not_reported` = no value was reported
    - `usable` = numeric value is available
  - Join Keys:
    - `unitid` is used to join the field-of-study data with institution metadata and the CSU / UC crosswalk
    - Within the final dataset, records are organized by `unitid + cipcode + credlev`
    - CIP codes are kept as text to preserve leading 0s

## Unique Years of Median Salary Data for New Graduates

| CSV Scraped From | Graduating class(es) represented within the CSV |
|---|---|
| 2016 | Class of 2014-2015 -- 1 year after graduating |
| 2017 | Class of 2015-2016 -- 1 year after graduating<br>Class of 2014-2015 -- 2 years after graduating |
| 2018 | Class of 2016-2017 -- 1 year after graduating<br>Class of 2015-2016 -- 2 years after graduating<br>Class of 2014-2015 -- 3 years after graduating |
| 2019 | Class of 2017-2018 -- 1 year after graduating<br>Class of 2015-2016 -- 3 years after graduating<br>Class of 2014-2015 -- 4 years after graduating |
| 2020 | Class of 2018-2019 -- 1 year after graduating<br>Class of 2015-2016 -- 4 years after graduating<br>Class of 2014-2015 -- 5 years after graduating |
| 2021 | Class of 2019-2020 -- 1 year after graduating<br>Class of 2015-2016 -- 5 years after graduating |
| 2022 | Class of 2020-2021 -- 1 year after graduating<br>Class of 2017-2018 -- 4 years after graduating<br>Class of 2016-2017 -- 5 years after graduating<br>Class of 2014-2015 -- 7 years after graduating |
| 2023 | Class of 2021-2022 -- 1 year after graduating<br>Class of 2018-2019 -- 4 years after graduating<br>Class of 2017-2018 -- 5 years after graduating<br>Class of 2015-2016 -- 7 years after graduating |


## UPDATE THIS WHEN YOU GET A CHANCE Parquet file view (sample of 25):

<img width="1293" height="468" alt="Screenshot 2026-09-21 at 11 29 30 AM" src="https://github.com/user-attachments/assets/c0f8d31c-6853-4e1c-987e-444655ab7467" />


### Source History

- **PSEO (Postsecondary Employment Outcomes):**
  - Considered for detailed earnings and employment outcomes
  - NOT USED because California institutions are not included
- **CSU / UC Earnings Data:**
  - Useful for longer-term outcomes (10 year earnings)
  - NOT USED because mostly limited to summary statistics 
- **GSR (Cal Poly Graduate Status Report):**
  - Relevant for Cal Poly specific graduate outcomes
  - Limited to one university and does not support comparisons across UC / CSU schools
  - NOT USED because data is also not accessible
- **College Scorecard:**
  - Selected because it provides standardized institution and program level earnings data 
  - Covers California universities
  - Publicly downloadable and easier to process into a dataset

#### Reasons for not choosing a different source:
- **PSEO:** Does not include California
- **CSU / UC Earnings:** Has 10-year horizons, but only summary statistics (no individual data rows)
- **GSR (Cal Poly):** Limited scope + cannot access