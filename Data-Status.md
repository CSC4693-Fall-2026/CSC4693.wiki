## Purpose

The purpose of this page is to keep an active record of the current state of the data. This is also a place to note issues with the data regarding source, collection method, and any important notes regarding how the data is.

Please update the date whenever you add to this page.

# Faculty (11/16/26)

## Shape and Schema of the Faculty Data

The dataset we have built for the faculty salary contains the following columns:

**UC**

| Column    | Type | Description |
| -------- | ------- | ------- |
| year  | INT    |  The reporting year of the record (currently ranging from 2013 to 2024).   |
| campus | STR     | The specific university campus (e.g., "santa cruz", "berkeley", etc.).    |
| system | STR | The specific university system {UC} |
| original_title |  STR  | Faculties listed staff title *Unique to UC* |
| title  |  STR  |  Faculties title split into {tenure_track, lecturer}  |
| original_department |  STR  | Raw faculty department data. |
| department |  STR  | Standardized faculty department bucket. (see below) |
| base_pay | INT | Base faculty salary. |
| gross_pay | INT | Total faculty compensation. |
| overtime_pay | INT | Overtime compensation. |
| other_pay | INT | Additional stipends, bonuses, or other compensation. |
| uid    | INT | Unique identifier for each faculty   |

**CSU**

| Column | Type | Description |
| -- | -- | -- |
| year | INT | The reporting year of the record. |
| campus | STR | The specific university campus or school name. |
| system | STR | The specific university system {CSU} |
| title | STR | Title adapted from Transparent CA & scrapped data {tenure_track, lecturer} |
| original_department | STR | Raw department data as originally reported. |
| department | STR | Standardized department bucket. |
| base_pay | INT | Base salary compensation. |
| gross_pay | INT | Total compensation received (gross pay). |
| overtime_pay | INT | Overtime compensation. |
| other_pay | INT | Additional pay, stipends, bonuses, or other compensation. |
| uid | INT | Unique identifier for each faculty |

Raw data can be found at the following [Google Drive](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link)

## Data Cleaning and Filtering Overview

The faculty pipeline combines our UC & CSU salary records (covering 2013-2024) into comparable datasets. 

UC salary and department information comes from a California Public Records Act (CPRA) filed on 9/16/26. CSU salary information comes from Transparent California, while scraped university directories supply department, campus, and some academic-title information.

The pipelines both use filters on title and department to identify instructional faculty {tenure_track, lecturer} and exclude non instructional and medial roles. Departments are then grouped into *10* buckets as shown above. *Unmatched get put into Other*

## Pipeline Walkthrough

### UC Pipeline

1. **Load and standardize raw data.** Read in the raw excel workbooks data, lowercase columns names, trim white space, and standardize numeric fields.

2. **Identify likely instructional records.** Search the combined title and department text for professor, lecturer, adjunct, and instructor abbreviations

3. **Classify titles and departments.** Assign roles, remove clinical titles, apply department bucketing logic.

4. **Export final.** Keep as tenure_track or lecturer, preserve the detailed UC title as original_title, add system = UC, replace names with generated identifiers, and save the cleaned parquet.


### CSU Pipeline

1. **Load and standardize payroll data.** Combine Transparent California CSVs, extract the reporting year from each filename, standardize text and financial fields, and remove records without names.

2. **Clean names and remove duplicates.** Normalize names, remove middle initials and suffixes, and handle “Last, First” formatting. Remove duplicate payroll records using year, normalized name, and job title.

3. **Join payroll to scraped directories.** Exclude payroll records classified as staff, then match the remaining records to scraped directory entries using names. The directory supplies campus, department, and academic-title information. Remove exact duplicate joined rows.

4. **Apply department and employment filters.** Assign department buckets and remove medical matches. Remove non educational titles. Remove supplemental teaching-pay roles, including summer-session, extension, and additional-employment records.

5. **Classify titles, clean, and export.** Determine `tenure_track` or `lecturer`, prioritizing the Transparent California title and using the scraped title as a fallback. Standardize campus labels, add `system = CSU`, replace names with generated identifiers, and save the cleaned parquet.

## Methodology Notes & Issues

- **Title categories are proxies.** `tenure_track` is a project-defined grouping based on title patterns, not verified tenure status. It includes some appointments that may be adjunct, visiting, or otherwise outside a strict tenure-track definition.

- **CSU matching uses names only.** The current join checks normalized first and last names, without checking campus or reporting year. Shared names can produce incorrect or multiple matches.

- **CSU information is not historically aligned.** CSU directory departments and titles are attached to historical payroll records without matching the directory snapshot to each reporting year. They may not reflect an employee’s earlier appointment.

- **Medical staff have been excluded** Our projects scope does not account for medical teaching staff.

- **Pay is not adjusted for employment intensity.** Part-time, partial-year, and zero-base-pay records are included. The pipelines do not annualize salaries, adjust for full-time equivalency, or adjust for inflation.



## Department Buckets

These are the department buckets we are using.

* Science & Mathematics
    * Currently accounts for **(206 uc + 79 csu departments)**
* Social Sciences & Communication
    * Currently accounts for **(145 uc + 181 csu departments)**
* Engineering
    * Currently accounts for **(105 uc + 60 csu departments)**
* Education
    * Currently accounts for **(37 uc + 82 csu departments)**
* Business, Economics & Finance
    * Currently accounts for **(32 uc + 69 csu departments)**
* Computer Science
    * Currently accounts for **(29 uc + 46 csu departments)**
* Architecture & Environmental Design
    * Currently accounts for **(26 uc + 29 csu departments)**
* Humanities & Languages
    * Currently accounts for **(210 uc + 190 csu departments)**
* Agriculture, Food & Animal
    * Currently accounts for **(21 uc + 23 csu departments)**
* Public Administration & Law
    * Currently accounts for **(21 uc + 14 csu departments)**

To see what filters are used review the data pipeline.

## Golden data counts

| Dataset | Final records | Reporting years |
| --- | ---: | --- |
| UC | 191,726 | 2013–2024 |
| CSU | 98,653 | 2013–2024 |
| **Total** | **290,379** | **2013–2024** |


# Student (11/02/26)

**The following is AI Generated Based off of the current student Pipeline**

## Shape and Schema of the Student Data

The student pipeline builds program-level graduate earnings data for the UC and CSU systems, assigns department buckets, and calculates earnings summaries by institution and department.

The following files are generated by `data-pipline/USE_THIS_Student_pipeline.ipynb` and saved in `data/processed/`. Shapes below were verified against the current local outputs on 11/02/26.

| File | Rows | Columns | Description |
| -------- | ------- | ------- | ------- |
| `student-earnings-intermediate.parquet` | 4,504 | 19 | Selected and cleaned Scorecard records before department bucketing. |
| `golden-student-earnings-with-buckets.parquet` | 4,504 | 20 | Program-level earnings with department buckets. Use this file to filter by credential level or inspect missing values. |
| `golden-student-pay-stats.parquet` | 325 | 17 | Summary statistics grouped by institution and department. |

**Program-Level Earnings**

File: `data/processed/golden-student-earnings-with-buckets.parquet`

Each row represents an institution, four-digit CIP program code, and credential level. The current file contains 2,700 CSU records and 1,804 UC records across 33 institutions.

| Column    | Type | Description |
| -------- | ------- | ------- |
| unitid | INT | IPEDS institution identifier. |
| institution | STR | Institution name from the Scorecard field-of-study file. |
| system | STR | University system: `UC` or `CSU`. |
| city | STR | Institution city from the Scorecard institution file. |
| state | STR | Institution state from the Scorecard institution file. |
| undergrad_enrollment | FLOAT | Institution-level undergraduate enrollment from `UGDS`. May be missing. |
| cipcode | STR | Four-digit Classification of Instructional Programs code, stored as text to preserve leading zeroes. |
| program | STR | Field-of-study description from `CIPDESC`. |
| credlev | INT | Credential-level code. See the credential-level table below. |
| completions | FLOAT | IPEDS completion count from `IPEDSCOUNT1`. This is separate from the earnings-cohort counts. May be missing. |
| earn_mdn_1yr | FLOAT | Median annual earnings one year after completion among the eligible earnings cohort. |
| earn_mdn_4yr | FLOAT | Median annual earnings four years after completion among the eligible earnings cohort. |
| earn_mdn_5yr | FLOAT | Median annual earnings five years after completion among the eligible earnings cohort. |
| earn_count_1yr | FLOAT | Number of individuals working and not enrolled in the one-year earnings cohort, from `EARN_COUNT_WNE_1YR`. |
| earn_count_4yr | FLOAT | Number of individuals working and not enrolled in the four-year earnings cohort, from `EARN_COUNT_WNE_4YR`. |
| earn_count_5yr | FLOAT | Number of individuals working and not enrolled in the five-year earnings cohort, from `EARN_COUNT_WNE_5YR`. |
| status_1yr | CATEGORY | Availability of one-year median earnings: `usable`, `suppressed`, or `not_reported`. |
| status_4yr | CATEGORY | Availability of four-year median earnings: `usable`, `suppressed`, or `not_reported`. |
| status_5yr | CATEGORY | Availability of five-year median earnings: `usable`, `suppressed`, or `not_reported`. |
| department | STR | Department bucket assigned using `earning_buckets.csv`. Unmatched programs have a missing value. |

Types describe the saved parquet file. The enrollment, completion, and earnings-count columns represent counts, but are stored as floating-point values after the Pandas processing step because they contain missing values.

**Intermediate Earnings Data**

File: `data/processed/student-earnings-intermediate.parquet`

This file has the same columns and meanings as the program-level file above, except that it does not yet contain `department`. The following columns are stored as integers in this intermediate output:

| Column | Type | Description |
| -------- | ------- | ------- |
| undergrad_enrollment | INT | Institution-level undergraduate enrollment. |
| completions | INT | IPEDS completion count from `IPEDSCOUNT1`. |
| earn_count_1yr | INT | One-year earnings-cohort count. |
| earn_count_4yr | INT | Four-year earnings-cohort count. |
| earn_count_5yr | INT | Five-year earnings-cohort count. |

**Institution and Department Earnings Statistics**

File: `data/processed/golden-student-pay-stats.parquet`

Each row represents an institution and department bucket. The statistics summarize the available program-level median earnings within that group. Each program/credential record receives equal weight; the pipeline does not weight these calculations by the number of graduates.

| Column | Type | Description |
| -------- | ------- | ------- |
| Institution | STR | Institution name. Note the capital `I` in this output. |
| department | STR | Department bucket. |
| mean_earn_mdn_1yr | FLOAT | Mean of available one-year program median earnings. |
| median_earn_mdn_1yr | FLOAT | Median of available one-year program median earnings. |
| std_earn_mdn_1yr | FLOAT | Sample standard deviation of available one-year program median earnings. |
| quantile_25_earn_mdn_1yr | FLOAT | 25th percentile of available one-year program median earnings. |
| quantile_75_earn_mdn_1yr | FLOAT | 75th percentile of available one-year program median earnings. |
| mean_earn_mdn_4yr | FLOAT | Mean of available four-year program median earnings. |
| median_earn_mdn_4yr | FLOAT | Median of available four-year program median earnings. |
| std_earn_mdn_4yr | FLOAT | Sample standard deviation of available four-year program median earnings. |
| quantile_25_earn_mdn_4yr | FLOAT | 25th percentile of available four-year program median earnings. |
| quantile_75_earn_mdn_4yr | FLOAT | 75th percentile of available four-year program median earnings. |
| mean_earn_mdn_5yr | FLOAT | Mean of available five-year program median earnings. |
| median_earn_mdn_5yr | FLOAT | Median of available five-year program median earnings. |
| std_earn_mdn_5yr | FLOAT | Sample standard deviation of available five-year program median earnings. |
| quantile_25_earn_mdn_5yr | FLOAT | 25th percentile of available five-year program median earnings. |
| quantile_75_earn_mdn_5yr | FLOAT | 75th percentile of available five-year program median earnings. |

These summaries combine credential levels within each institution and department. For a bachelor's-only comparison, filter `credlev == 3` in the program-level file and recalculate the summaries. A median of program medians cannot be interpreted as the median earnings of all individual graduates in a department.

Missing earnings are excluded separately for each horizon. A group's statistics remain missing when no usable earnings are available. Sample standard deviation is missing when fewer than two usable records are available.

**Department/Major Lookup**

File: `data/raw/earning_buckets.csv`

This input contains 261 unique program labels. The pipeline trims whitespace from program names and performs a many-to-one lookup to assign each record a department bucket.

| Column | Type | Description |
| -------- | ------- | ------- |
| program | STR | Program description used to match the earnings file's `program` column. |
| department | STR | Department bucket assigned to that program. |

**Credential Levels**

These descriptions come from `CREDLEV` and `CREDDESC` in the current raw Scorecard file.

| Code | Credential | Current UC/CSU rows |
| -------- | ------- | ------- |
| 1 | Undergraduate Certificate or Diploma | 66 |
| 2 | Associate's Degree | 0 |
| 3 | Bachelor's Degree | 1,945 |
| 4 | Post-baccalaureate Certificate | 59 |
| 5 | Master's Degree | 1,523 |
| 6 | Doctoral Degree | 547 |
| 7 | First Professional Degree | 56 |
| 8 | Graduate/Professional Certificate | 308 |

## Department/Major Buckets

These counts describe unique program labels in `earning_buckets.csv`. They are subject to auditing as the mapping changes. The business count combines the labels with and without a trailing space; the current pipeline still treats those labels as separate groups.

* Engineering
    * Currently accounts for **(30 programs)**
* Computer Science
    * Currently accounts for **(15 programs)**
* Science & Mathematics
    * Currently accounts for **(36 programs)**
* Medicine & Heath Sciences
    * Currently accounts for **(26 programs)**
* Business, Economics & Finance
    * Currently accounts for **(14 programs)**
* Agriculture, Food & Animal
    * Currently accounts for **(24 programs)**
* Architecture & Environmental Design
    * Currently accounts for **(10 programs)**
* Humanities & Languages
    * Currently accounts for **(64 programs)**
* Social Sciences & Communication
    * Currently accounts for **(28 programs)**
* Education & Public Administration
    * Currently accounts for **(14 programs)**

## Issues, Methodology, & Data Collection Notes

**Sources and Processing**

* Raw inputs are distributed through the [project Google Drive](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link). Extract `data.zip` into the repository root and run the [Student Pipeline](https://github.com/CSC4693-Fall-2026/CSC4693/blob/main/data-pipline/USE_THIS_Student_pipeline.ipynb) from `data-pipline/`.
* `Most-Recent-Cohorts-Field-of-Study.csv` supplies program descriptions, credential levels, completion counts, and earnings measures.
* `Most-Recent-Cohorts-Institution.csv` supplies institution city, state, and undergraduate enrollment.
* `CW2024_prelim.xlsx` identifies UC and CSU institutions through the `Crosswalk` sheet. The pipeline joins these institutions to Scorecard using the IPEDS `UNITID`.
* `earning_buckets.csv` supplies the project's program-to-department mapping.

**Title IV Coverage and Interpretation**

* **The Scorecard earnings measures cover graduates who received Title IV federal student aid and were working and not enrolled during the earnings measurement period.** This limits how broadly the results can represent UC and CSU graduates. Graduates who received no Title IV aid, were not working, or were enrolled during the measurement period are outside these earnings cohorts. See the [College Scorecard earnings methodology](https://collegescorecard.ed.gov/assets/InstitutionDataDocumentation.pdf).
* Institution enrollment and IPEDS completion counts describe separate populations. They should not be treated as the number of Title IV graduates contributing to the earnings medians.
* These are annual earnings measures. The processed data do not identify full-time employment, job title, industry, or whether a graduate works in the field they studied.
* The current output includes undergraduate certificates, bachelor's degrees, and graduate credentials. Define the credential levels included in each faculty-to-graduate comparison.
* The `1yr`, `4yr`, and `5yr` suffixes identify years after completion. The processed files do not contain a graduation-cohort year, earnings measurement year, or source-release date. Record those details and the earnings dollar-year definitions from the release documentation before comparing against historical faculty pay. These aggregate files cannot track an individual graduate's earnings growth.

**Missing and Suppressed Data**

The current program-level output has the following median-earnings availability:

| Horizon | Usable | Privacy-suppressed | Not reported |
| -------- | ------- | ------- | ------- |
| 1 year | 1,683 | 2,788 | 33 |
| 4 years | 1,640 | 2,831 | 33 |
| 5 years | 1,653 | 2,818 | 33 |

* The pipeline converts `PS` to a missing numeric value. It treats `NA`, `NULL`, and empty values as missing input. Missing earnings must not be interpreted as zero income.
* The `status_*` columns describe availability of the corresponding median earnings field. They are not employment-status indicators.
* A total of 2,509 records have no usable earnings at any of the three horizons. Summaries describe only the available program medians, so coverage should be reported alongside comparisons.

**Department Mapping Issues**

* Eight records, covering five distinct program labels, have no department match: `Biology/Biotechnology Technologies/Technicians.`, `Family and Consumer Economics and Related Studies.`, `Data Analytics.`, `Publishing.`, and `Alternative and Complementary Medicine and Medical Systems.`
* Unmatched records remain in the program-level output with a missing `department`. The current institution-and-department summary excludes them because its grouping step omits missing department keys.
* The lookup uses `Medicine & Heath Sciences`, while the faculty outputs use `Medicine & Health Sciences`. Normalize this spelling before joining the student and faculty data.
* One program mapping uses `Business, Economics & Finance ` with a trailing space. This affects 69 program-level records and creates separate business groups in the current summary file. The pipeline trims program names but does not trim department labels.
* Department matching uses program descriptions. New or renamed programs require a mapping review; matching by trimmed text does not resolve changes in wording.

