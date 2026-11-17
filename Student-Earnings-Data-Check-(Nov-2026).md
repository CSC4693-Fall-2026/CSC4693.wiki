# Student earnings data report

I ran the updated notebook and it made three parquet files in `data/processed/`:

- `student-earnings-intermediate.parquet` has 4,706 rows.
- `golden-student-earnings-with-buckets.parquet` has 4,706 rows.
- `golden-student-pay-stats.parquet` has 326 institution and department summaries.

I checked the local inputs against the November 2 zip: `CW2024_prelim.xlsx`, `FieldOfStudyData1718_1819_PP.csv`, `FieldOfStudyData2122_2223_PP.csv`, and `Most-Recent-Cohorts-Institution.csv`. They matched.

## What the data looks like so far

Rishan found that about 63% of the earnings data was privacy-suppressed. I got about the same result from the current files. For the one-year data, 2,617 of 4,210 values are suppressed (62.16%), leaving 1,593 available. For the five-year data, 3,009 of 4,684 are suppressed (64.24%), leaving 1,675 available. Together, that's 5,626 of 8,894 values (63.26%).

The files have 4,188 institution, program, and credential records in common. There are also 496 records with no matching one-year row and 22 with no matching five-year row. Those are missing rows, not privacy suppression. The join didn't create any duplicate institution, field, and credential keys.

These are program records, not individual students. The notebook summarizes the program medians without weighting them by student count. The median available one-year value was $38,566 in 2020 dollars and $46,743.49 after the notebook adjusted it to 2024 dollars. The five-year median was $75,412. Based on Scorecard's inflation rule, that should already be in 2024 dollars.

I also checked the suppression rates by system and degree level. Overall, they're higher for UC than CSU. For one-year values, 55.89% of CSU records and 71.27% of UC records are suppressed. For five-year values, it's 59.66% for CSU and 71.30% for UC. The bachelor's rates are much closer, around 36% to 37% in both systems. UC master's and doctoral programs have the highest rates. For example, 91.68% of UC doctoral five-year values are suppressed.

The department lookup didn't match 13 records across nine program names. Some seem easy to place, like Publishing under Humanities & Languages and Basic Skills/Remedial Education under Education. I'm less sure about Data Analytics, Accounting and Computer Science, and Family and Consumer Economics. None of these 13 records has usable earnings in either year, so sorting out their departments wouldn't change the earnings summaries here.

## Stuff we need to check

We picked `EARN_MDN_HI_1YR` from `FieldOfStudyData1718_1819_PP.csv` and `EARN_MDN_5YR` from `FieldOfStudyData2122_2223_PP.csv` for the 2017–18 comparison. The College Scorecard data dictionary says the one-year field actually combines the 2016–17 and 2017–18 graduating classes. Their earnings were measured in 2018 and 2019 and adjusted to 2020 dollars. So it isn't just the 2017–18 class.

The older cohort map makes it look like the five-year field should cover those same two graduating classes, with earnings measured in 2022 and 2023. But the October 2024 data dictionary doesn't include a map for the newer `FieldOfStudyData2122_2223_PP.csv` file. I still want to see that map before saying for sure that we're comparing the same group over time. If it turns out to be a different group, we should say that in the report or find a better matching pair.

The notebook converts the one-year value from 2020 to 2024 dollars. It uses a CPI-U factor of 1.212039, which matches the [BLS annual averages](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm). [College Scorecard's field-of-study documentation](https://collegescorecard.ed.gov/files/FieldOfStudyDataDocumentation.pdf) says it adjusts earnings to the year after the latest measurement year. So if the five-year earnings were measured in 2022 and 2023, they're already in 2024 dollars. That would put them on the same dollar basis as our adjusted one-year values. I left the original one-year column in the output too, and we shouldn't adjust the five-year value a second time.

The earnings data are linked to federal student aid records. They exclude people who were enrolled or didn't work during the measurement year, so they don't represent every graduate. The high suppression also means the summaries cover only the programs with reported values.

### AI WAS USED TO ORGANIZE MY WALL-OF-TEXT BRAINDUMP INTO A READABLE REPORT