# Student earnings data report

These are my first notes from running the updated student notebook. The cohort and inflation details still need a closer look.

The notebook finished and made three parquet files in `data/processed/`:

- `student-earnings-intermediate.parquet` has 4,706 rows.
- `golden-student-earnings-with-buckets.parquet` has 4,706 rows.
- `golden-student-pay-stats.parquet` has 326 institution and department summaries.

I used the two Field of Study CSVs, the institution CSV, `CW2024_prelim.xlsx`, and `earning_buckets.csv`. The input files and parquet outputs are ignored by Git, so these are local files.

## What the data looks like so far

Rishan found that about 63% of the earnings data is privacy-suppressed. one-year data, 2,617 of 4,210 values are suppressed (62.16%). There are 1,593 values available. For the five-year data, 3,009 of 4,684 are suppressed (64.24%), leaving 1,675 available. Together, that is 5,626 suppressed values out of 8,894 (63.26%).

The files have 4,188 institution, program, and credential records in common. There are also 496 records with no matching one-year row and 22 with no matching five-year row. Those are missing rows, not privacy suppression. The join didn't create any duplicate institution, field, and credential keys.

The department lookup didn't match 13 of the 4,706 records. Those rows are still in the bucketed file, but they don't appear in the department summaries because the department is blank.

These are program records, not individual students. The notebook summarizes the program-level medians, and does not weight them by student count. The median available one-year value was $38,566 before the notebook's adjustment and $46,743.49 after it. The five-year median was $75,412.

## Stuff we need to check

We agreed to use `EARN_MDN_HI_1YR` from `FieldOfStudyData1718_1819_PP.csv` and `EARN_MDN_5YR` from `FieldOfStudyData2122_2223_PP.csv` for the 2017–18 comparison. I used those fields in the run. The rows don't have a graduation-year column, so I still need to check the College Scorecard data dictionary to make sure the two fields cover the cohort we think they do.

The notebook also converts the one-year value from 2020 dollars to 2024 dollars and keeps the original column. It uses a CPI-U inflation factor of 1.212039, this matched the CPI values from [BLS annual averages](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexannualandsemiannual_table.htm). College Scorecard says earnings are already adjusted for inflation, though, so I want to confirm the dollar-year for these exact fields before relying on the adjusted comparison. [College Scorecard documentation](https://collegescorecard.ed.gov/files/FieldOfStudyDataDocumentation.pdf)

The earnings data are linked to federal student aid records. They leave out people who were enrolled or didn't work during the measurement year, so they don't represent every graduate. Also, with this much suppression, our summaries only cover the programs with reported values.

## Files and rerunning the notebook

The notebook already looks for the input files in `data/raw/`. I think we should keep the large CSVs and Excel file there and leave them out of Git. It would help to keep a small note with the Scorecard release, where the files came from, and when we downloaded them, so we can find the same versions later. That's my suggestion for now, not something the group has agreed on.

To run it again, put the five input files in `data/raw/`, open `data-pipline/Student_Pipeline.ipynb` in Jupyter, and click **Run All**. Install the packages in `requirements.txt` first if that environment doesn't have them.

I still need to check the cohort map and dollar-year basis, look at the 13 department names that didn't match, and decide how we want to explain the suppression in the final report. This is just a starting point.
