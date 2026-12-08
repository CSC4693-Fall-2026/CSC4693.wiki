Class notes 10/20

Janitors: data, repository, and documentation

- **Work and findings:** The group split work across the repository, Wiki, and Google Drive. Kaitlyn organized raw files, processing notebooks, and Parquet datasets, including CSU and UC faculty data spanning **2013–2024**. She also documented file contents, sources, creators, and row counts. The proposed repository restructuring is still on a separate branch, pending a merge to main.
- **Data issues:** Kaitlyn is still missing some scrapers. The CSU and UC salary files have comparable columns but slightly different names and remain separate. Some proposed temporary output directories may need to be restored; their contents would not be committed.
- **Pierce’s feedback:** Keep separate ingestion where useful, but normalize and combine CSU and UC data for downstream reporting. Then build a compact, wide dataset with **one row per university–department pair**, joining student and faculty metrics for the final visuals.

Weston and Grace: CSU salary ranges and modeling

- **Work and findings:** The group matched faculty records to CSU salary schedules and plotted individual base pay against the published ranges. Excluding CSU Los Angeles, campuses had **over 90% match rates**; CSU Los Angeles matched **24.5%**, largely because titles were missing. Overall, roughly **50%** of plotted pay points fell within the matched range.
- **Data issues:** “Instructional faculty” required more detailed titles to distinguish ranks. Lecturer titles did not identify ranges A–D, so Grace used range A as a default; lecturer matching remained poor. Some schedule ranges lacked numeric bounds. The plots also compare calendar-year pay with academic-year contracts, which may help explain some outliers but was not confirmed.
- **Modeling:** Weston explored Bayesian hierarchical regression to estimate pay distributions for university–department combinations with uneven sample sizes. He said its checks were not strong: the modeled upper tail reached about **$600,000 at the 99th percentile**. This was presented as an exploration, not an adopted solution.
- **Pierce’s feedback:** Investigate a representative sample of outliers—especially professors paid well below the schedule—before using a statistical model to address data-quality problems. Check individuals across years and establish why records that *should* match do not. He praised the range visuals and the value of an independent source for cross-checking.

Sean: faculty-role buckets

- **Work and findings:** Sean classified job titles to examine the mix of faculty roles. He counted roughly **5,500 UC titles** and **400 CSU titles**, with many classified as staff. In his UC view, median pay was about **$211,000 for ladder faculty**, **$21,000 for lecturers**, and **$18,000 for TAs and readers**. The role mix may help explain pay differences between departments.
- **Data issues:** The keyword-based buckets need review, particularly a combined clinical/adjunct/in-residence bucket. Part-time status is also difficult to identify. Sean had not yet added this work to the Wiki or changed the code and Parquet files.
- **Pierce’s feedback:** A simplified role-mix chart could be useful in the final paper, likely without student positions. Pierce supported retaining role information earlier in the pipeline so it can be filtered later.

**Statistical methods: combining student earnings medians**

- **Work and findings:** Yahir and Leila compared the **mean of medians, median of medians, and weighted mean** using an approximately week-old bucketed file: **four completion years, 1,200 usable rows, and 10 buckets**. Weighted means were consistently higher because they gave larger cohorts more weight. The gap between methods was about **$16,000 for medicine and health sciences** but about **$1,200 for engineering**; including all credentials widened differences further.
- **Recommendation and limits:** The group recommended **median of medians** as its baseline, with weighted mean as a possible secondary view. Yahir noted that student earnings were available as medians, not individual earnings or means.
- **Pierce’s feedback:** Show the underlying medians in a jitter plot by department across CSUs and UCs, and be transparent about whichever summary is displayed. He also raised faculty-pay-to-graduate-pay ratios as a later analysis.

Class decisions and next steps

- **Golden data:** Combine CSU and UC records only after reconciling column meanings. Build the university–department roll-up with student earnings, faculty pay, and role-mix measures for report visuals. The group will discuss the exact columns on Slack; preserving job-title/category information upstream was specifically raised.
- **Student coverage:** Kaitlyn flagged that student data appears to run only through **2024** and proposed expanding it to the years covered by the CSU and UC data.
- **Roles and outliers:** Sean plans to add a role column, adjust the processing code, regenerate affected outputs, update notebooks and the Wiki, and audit ambiguous buckets. A separate group will sample salary-schedule outliers and investigate their records.
- **Timing:** No firm deliverable deadline was set. Sean expected his refactor to extend into **next week**. Pierce said he thought the class might have enough to return to building the report in **about two weeks,** an estimate, not a deadline.

New groups

- **Kaitlyn’s golden-data group**
  - **Members:** Kaitlyn, Leila, Sid, Sam, Rishan
  - **Task:** Extend student-data coverage, combine and normalize CSU/UC data, and build the university–department roll-up.
- **Grace’s outlier group**
  - **Members:** Grace, Weston, Jillian. Possibly others??
  - **Task:** Investigate a sample of faculty-pay outliers against CSU salary schedules.
- **Sean’s department-bucketing group**
  - **Members:** Sean and Pranav and possibly others?? I forgor
  - **Task:** Add role data to the pipeline and audit the job-role buckets.