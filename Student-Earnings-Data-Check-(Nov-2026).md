# Student earnings data report

The notebook made three parquet files in `data/processed/`:

- `student-earnings-intermediate.parquet` has 4,706 rows.
- `golden-student-earnings-with-buckets.parquet` has 4,706 rows.
- `golden-student-pay-stats.parquet` has 326 institution and department summaries.

I verified the local Scorecard inputs matched the November 2 zip: `CW2024_prelim.xlsx`, `FieldOfStudyData1718_1819_PP.csv`, `FieldOfStudyData2122_2223_PP.csv`, and `Most-Recent-Cohorts-Institution.csv`.

## What the data looks like so far

Rishan's estimate that about 63% of the earnings data is privacy-suppressed was close. For the one-year data, 2,617 of 4,210 values are suppressed (62.16%), leaving 1,593 available. For the five-year data, 3,009 of 4,684 are suppressed (64.24%), leaving 1,675 available. Together, that's 5,626 of 8,894 values (63.26%).

The files overlap on 4,188 institution, program, and credential records. Another 496 records have no matching one-year row, and 22 have no matching five-year row. Those are missing rows, not suppressed values. The join didn't create duplicate institution, field, and credential keys.

These are program records, not individual students. The notebook summarizes the program medians without weighting them by student count. The median available one-year value was $38,566 before inflation adjustment and $46,743.49 after adjustment. The five-year median was $75,412.

Suppression is higher overall for UC than CSU. One-year values are suppressed for 55.89% of CSU records and 71.27% of UC records. For five-year values, it's 59.66% for CSU and 71.30% for UC. Bachelor's program rates are much closer, around 36% to 37% in both systems. UC master's and doctoral programs have the highest suppression. For example, 91.68% of UC doctoral five-year values are suppressed.

The department lookup missed 13 records across nine program names. Some look like clear fits for existing buckets, such as Publishing under Humanities & Languages and Basic Skills/Remedial Education under Education. Data Analytics could go under Computer Science or Science & Mathematics. Accounting and Computer Science, and Family and Consumer Economics, need a group decision. None of the 13 records has usable earnings in either year, so mapping them would not change these summary results.

## Stuff we need to check

We chose `EARN_MDN_HI_1YR` from `FieldOfStudyData1718_1819_PP.csv` and `EARN_MDN_5YR` from `FieldOfStudyData2122_2223_PP.csv` for the 2017–18 comparison. The College Scorecard data dictionary says the one-year field covers a pooled AY 2016–17 and AY 2017–18 graduate cohort. It was measured in calendar years 2018 and 2019 and adjusted to 2020 dollars. So the one-year value isn't for the 2017–18 class alone.

The October 2024 data dictionary doesn't map the newer `FieldOfStudyData2122_2223_PP.csv` file. I can't confirm which graduating years the five-year field covers or what dollar-year it uses. That means we can't yet call this a same-cohort comparison. We need a cohort map for the version in the November 2 zip. If it says the two measures cover different pools, we should either find a matching pair or describe them as separate cohorts.

The notebook adjusts the one-year value from 2020 to 2024 dollars with a CPI-U factor of 1.212039. The CPI values match the [BLS annual averages](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm). College Scorecard earnings are already adjusted for inflation, so we need the five-year measure's dollar-year before comparing it with the adjusted one-year value. Keep the original and adjusted one-year columns, and don't adjust a value twice. See the [College Scorecard data dictionary](https://collegescorecard.ed.gov/assets/CollegeScorecardDataDictionary.xlsx) and [field-of-study documentation](https://collegescorecard.ed.gov/files/FieldOfStudyDataDocumentation.pdf).

The earnings data are linked to federal student aid records. They exclude people who were enrolled or didn't work during the measurement year, so they don't represent every graduate. The high suppression also means the summaries cover only the programs with reported values.

