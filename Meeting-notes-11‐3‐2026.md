## Visualization pipeline group (Sam, Sid, Nicholas, Kaitlyn)

- Worked on generating visuals with the press of one button
- Sam worked on how roles are distributed, published visuals on Tableau.
  - Ladder faculty median pay ended up being very similar across schools and across departments
  - Looking at role pay over time, lecture and ladder faculty counts increased over the past few years, Sam thinks pay increase didn't reflect this increase.
  - Also noted one-time boom in lecture counts in 2022.
  - Tableau links:
    - [https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayPerCampus/Campus-Role?publish=yes](https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayPerCampus/Campus-Role?publish=yes)
    - [https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayPerDept/Dept-Role?publish=yes](https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayPerDept/Dept-Role?publish=yes)
    - [https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayOverTime/Role-Time?publish=yes](https://public.tableau.com/app/profile/sam.phan/viz/Week10-RoleDistPayOverTime/Role-Time?publish=yes)
- Sid worked on visualizing faculty vs graduate earning visuals
  - Still working on publishing
  - Found that there is more correlation between these two than we initially thought
  - Rishan: Proposed getting one year earning across each year
- Nicholas looked at pay over time for graduates
  - Looked at pay growth across departments and schools
  - Spelling differences created two business and economics datapoints
  - Lucas: We ideally would have all workbooks/sheets on one Tableau Cloud space. Idea is to have all visuals refresh if the golden dataset is refreshed.
  - He points out that Tableau doesn't have a Parquet connector. Need a way to do this to make data access from Tableau easier for generating visuals.
  - Links:
    - [https://public.tableau.com/views/1_year_vs_5_year/Sheet1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link](https://public.tableau.com/views/1_year_vs_5_year/Sheet1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)
    - [https://public.tableau.com/app/profile/nicholas.carboni/viz/Book2Mostprogramspaymorefiveyearsoutthantheydidafteroneyear_/Sheet1?publish=yes](https://public.tableau.com/app/profile/nicholas.carboni/viz/Book2Mostprogramspaymorefiveyearsoutthantheydidafteroneyear_/Sheet1?publish=yes)
- Kaitlyn:
  - Displayed average/median pays across campus and depatments for UC's and CSU's
  - Also explored department pay across years for UC's and CSU's separately.
  - Lucas: Main goal again, is to consolidate all dashboards and workbooks in one Tableau space
  - Links:
    - [https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentYearBasePay/Dashboard3?publish=yes](https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentYearBasePay/Dashboard3?publish=yes)
    - [https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/DepartmentYearBasePay/Dashboard2?publish=yes](https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/DepartmentYearBasePay/Dashboard2?publish=yes)
    - [https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentYearBasePay/Dashboard1?publish=yes](https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentYearBasePay/Dashboard1?publish=yes)

## Data pipeline one button

- McCay, Pranav, Yahir:
  - [https://github.com/CSC4693-Fall-2026/CSC4693/wiki](https://github.com/CSC4693-Fall-2026/CSC4693/wiki)
  - Matched field names across faculty and student data pipelines, matched schema.

1. Download zip from Drive,
2. Put it in the repo
3. Get the dependencies
4. run each of the USE_THIS notebooks.

## Data investigation

- Focused on folding in CSU and UC's (mainly CSU)
- Grace: Used golden datasets from Drive.
  - Noticed bucketing for new roles from Transparent California.
  - Thinks it would be beneficial if the golden dataset preserved original TC roles.
  - Folded in using min and max of academic year and 12 month pay to get the average.
  - Looked into outliers that Weston and her identified (some schools missing lecturers, missing associate/assistant professor titles).
  - Some professor's names start with `Dr.__` and they weren't preserved in the joins, due to their first names being assigned as "Dr."
  - Most of the lecturers from Bakersfield and Northridge aren't in our dataset.
- Weston:
  - Took classes of professors (lecturer, assistant, associate, etc.) and looked at base pay and possible departures, reflected by sudden or much lower base pays for a given year.
  - Looked at repeated/duplicate records, found a good chunk of associate profs and other people account for a lot of the zeroes in pay field.
  - Grace: Also found that some profs were present in as different entries in Transparent California under supplemental pay, the sum of this and base pay would be more reflective of total pay.
  - Highlights scraping issues pointed out by visualizing expected vs actual professor count by title across all CSU's.
  - 19% of outliers are duplicate related.
  - 8% are possible departures, and the rest are neither.

## Graduate dataset (Rishan, Leila, Jillian)

- Rishan looked at how many points were valid within the dataset
  - Looked at privacy suppressed points within each UC and CSU
  - Made a visual of how many entries per school were privacy suppressed.
  - Discussed if we should take the 1, 4, 5, 7 years.
- Jillian: Her idea was to use buckets to condense information
  - Thinks we could do 1 year and 4-5 year from a graduating class and 7 year IF we have that data.
    - 2018–19 cohort: 1-year and 4-year earnings
    - 2019–20 cohort: 1-year and 5-year earnings
    - 2021–22 cohort: 1-year earnings
    - 2017–18 cohort: 5-year earnings
    - 2015–16 cohort: 4-, 5-, and 7-year earnings
- Rishan: All of 2022 is empty. He looked at what the Scorecard Parquet earnings give us across the years they were measured from 2017-2023 (without 2022)
- Pierce: He'd rather we focus on 1 and 5 year for the class of 2017-2018
- McCay & Grace: Decide that Scraped Job role and TC role in the golden dataset

## Sean: College Scorecard data

- Thought that we are skewing student data heavily by only looking at Title IV students.
- Dove into who counted as a Title IV student, and how much of each campus was actually covered. UCLA, UCB, etc have very low percentage of students covered by Title IV.
- Found a study by Andrew Foote from Census Bureau comparing earning outcome differences between all graduates and Title IV graduates.
  - Link: [https://www.census.gov/library/working-papers/2021/adrm/CES-WP-21-19.html](https://www.census.gov/library/working-papers/2021/adrm/CES-WP-21-19.html)
- Analyzed how much these disparities skew earnings
  - Students who get aid tend to make less than other graduates
- Cross checked against the CSU labor market
  - This wasn't very fruitful due to data collection discrepancies.

## New groups

### Faculty dataset cleaning

- Cutting out clinical stuff, refactoring buckets to be more cohesive and narrow, like not having education and law people in the same camp.
- Members: McCay, Pranav, Sam, Leila

### Salary focused faculty dataset audit

- Fixing low hanging fruit and reporting the rest of the issues. And work on imputation.
- Members: Weston, Grace, Sean, Kaitlyn

### Consolidating all visuals

- Figuring out Parquet connector, putting all visuals in one place and in the final product.
- Members: Nicholas, Sid, Rishan, Jillian