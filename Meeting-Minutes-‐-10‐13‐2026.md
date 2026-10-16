# 10/13 Meeting Notes:

## Grace Group

- Weston, Kaitlyn, McCay, Kaitlyn, Pranaav.
- Grace.
  - Looked at data for faculty pay database, CSU, and UC.
  - What major has the highest and lowest paid faculty.
  - Business highest - Finance, economics, accounting.
  - Law, public admin, comp sci, engineering .
  - Lowest: education, English, language .
  - Looked at records.
    - Single faculty records.
    - Sac State, San Diego, Pomona, department 50% single .
  - Fuzzy matching to make department buckets.
    - One solidified to go through to CSU to get more through scraping methods.
    - Pierce: size of buckets, benefits if similar size.
    - McCay: they differ greatly, Medicine .
- Lots of false positives and false negatives.
- Deterministic .
  - Pierce: we should make sure for grouping that they are within an order of magnitude of each other .
- Problems with number .
- Weston.
  - Looked into Data Validation by examining faculty and department counts and the distributions.
  - Worked with McCay's bucket to see how distribution and counts change.
  - Drilled into CSU Channel Islands CS Department and CSU Bakersfield Anthropology Department.
  - Looked into other missing data and quality issues.
- MCCay.
  - Document the dataset, how to get data from raw .
  - Pierce: ingestion phase .
    - (focus on getting down to canonical raw data).
- Pretransformed but clean, no joining.
  - Build transforms on raw data, based on source of truth .
  - Golden source of data, normalized so that everything can rely on it .
  - Clear SQL .
  - Decouples from source errors.
- Never dealing with clean data .
- Snapchat 2% error rate.
- Don’t chase down divergence.
- Error bounds are.
  - Why it's immaterial.
- Kaitlyn .
  - Did some cleaning on the student data.
    - Remove unneeded column.
    - Mapped every unique program and mapped to McCay buckets.
    - Looked in UC data as well.
    - 5 big stats for every bucket every year for UC faculty dataset.
- Distributions.
  - Did the same for all of the student data for each school .
  - Cases where salaries decrease with time for students.
  - How many students per department were counted in the median .
  - Counting unique programs per bucket.
  - Pierce: all these charts should be reproducible on the golden chart?.
- Giving student data as means or median? (median).
- Dilemma: we can’t recompute aggregation layers; can’t reconstruct a median .
  - Lots of assumptions .
  - Can’t aggregate medians .
  - Medians are the 50th percentile and not averageable .
    - Also did steel thread .
- All Cal Poly CS department.
  - First time we scraped; did big catalog; there were no lecturers .
  - Base Pay Mean: 90779.77307692307.
  - Base Pay Median: 98138.21.
  - Base Pay Standard Deviation: 44688.32009469125.
  - Base Pay 25th Percentile: 36768.67.
  - Base Pay 75th Percentile: 129122.22 .
  - Cal Poly SLO, Computer Science, 1 year: 111141.0.
  - Cal Poly SLO, Computer Science, 4 year: 154784.0.
  - Cal Poly SLO, Computer Science, 4 year: 235241.0 .
    - Weston: should we include lectures?.
- McCay: only full-time .
- Pierce: don’t want to exclude any of this .
  - Who's doing the teaching? Literally.
  - How many students get taught, then make .
  - What is the university paying out, then make.
  - Different rates across departments and positions.
  - Don't want to lose faculty .
- Sam: job titles are the same across CSUs.
- Sean: teaching contribution .
- McCay: 877 distinct titles.
- Pierce: Because this is all state government and unionized .
  - Can we use salary schedule.
  - Collective bargaining, report salary, computer salaries.
  - Contain all three .

## Nicks Group

- Rishan.
  - Clean up parquet to get more matches.
  - Name schema incorrect (first name last name ordering).
  - 700 new matches.
- Sam .
  - Looking at the data.
  - A bit of hopeful news: just upload to Google Drive, more or less, the final dataset.
    - More cleaning and scraping needed; data unmatched.
  - We’re in the dark about what we’re looking into.
    - Part-time vs full-time.
- Sean.
  - Caught up on the minutes.
  - Used UC pay records and clean records.
  - Time series data.
  - Filter down dataset .
  - Ran into issues with department lining up.
  - Raw dollars, not adjusting for inflation.
  - Created a visual of the increase in faculty pay over time.
  - Nick did the work for student pay .
  - Pierce: CSU?.
    - Don’t have that data.
  - Sam: small improvement from last week.
    - No longer scanning all majors (top 100).
    - Based on the CSU majors .

Nick: cleaning up GitHub Repo

McCay: cleaning up documentation

## Groups

- The janitors.
  - McCay, Nick, Kaitlyn, Rishan.
  - Clean up GitHub, Documentation, standardize Parquet Generation, “Golden” schemas.
- Examining CSU salary ranges and building estimates from variance.
  - Weston, Grace.
- Working towards golden, completes dataset, decide what to include (full vs part time) and general clean up. Look and make equally sized buckets.
  - Same and Sean.
- Look at statistical methods for combining medians for student data. Looking into how these methods would impact buckets..
  - Leila, Yahir.