# CSC 4693 (Fall 2026): Faculty vs. Graduate Compensation

> **Hook:** *"DID YOUR PROFESSORS TEACH YOU TO OUT-EARN THEM?"*  
> **Title:** **An Investigation into the Income Disparities Between New-Grads and Faculty**

Welcome to the central hub for the CSC 4693 capstone project. Our goal is to analyze and compare faculty compensation against post-graduation student earnings across academic departments in California public universities (UC and CSU systems).

---

## Quick Links

* **Wiki & Policies:** [[How to Use the Wiki|Using-Wiki]] | [[AI Policy|AI-Policy]] | [[Meeting Minutes|Meeting-Minutes]]
* **Project Deliverables:** [Living Project Outline (SharePoint)](https://cpslo-my.sharepoint.com/:w:/g/personal/rbaweja_calpoly_edu/IQAs57NSzPAiSridoCDHpF6UAfZFq6WHwLPHHkIT3_tG0N4?e=sH9bFZ)
* **Design & Roadmap:** [[Project Roadmap & Research Questions|Project-Roadmap]] | [[Data Journalism & Viz Research|Report-and-Viz-Research]]

---

### How to Get the Data

All raw datasets, intermediate outputs, and cleaned parquet files live on the Google Drive:
* **[CSC 4693 Google Drive Folder](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link)** *(Request access if needed)*

### Golden Datasets (`USE THIS DATA`)
If you are building visualizations, running statistical tests, or drafting the report, **use the files in the `USE THIS DATA` folder first**:

| File Name | System / Scope | Rows | Source Pipeline | Key Columns |
| :--- | :--- | :---: | :--- | :--- |
| **`Cleaned_uc_salaries_with_buckets_2013-2024.parquet`** | UC Faculty (2013–2024) | 246,254 | `UC_Pipeline.ipynb` | `Year`, `Campus`, `First_name`, `Last_name`, `Title_name`, `Original_Department`, `Department` (bucket), `Base_pay`, `Gross_pay`, `Overtime_pay`, `Other_pay` |
| **`csu_depbucket_cleaned_joined_pay_2013-2024.parquet`** | CSU Faculty (2013–2024) | 72,066 | `CSU_Pipeline.ipynb` | `year_transparentCA`, `school`, `name`, `title`, `original_department`, `department` (bucket), `total_pay`, `base_pay`, `overtime_pay`, `other_pay` |
| **`Student-earnings-with-buckets.parquet`** | CSU & UC Grads (2024 Scorecard) | 4,407 | `Student_pipeline.ipynb` | `Institution`, `Program`, `department` (bucket), `earn_mdn_1yr`, `earn_mdn_4yr`, `earn_mdn_5yr`, `earn_count_1yr`, `earn_count_4yr`, `earn_count_5yr` |

---

### Condensed Google Drive Map

To see the full structure: [[Full Data Dictionary & Drive Documentation|Data-Dictionary]].

```text
CSC4693 (Google Drive Root)
├── USE THIS DATA/                                      <-- START HERE (Golden Datasets)
│   ├── Cleaned_uc_salaries_with_buckets_2013-2024.parquet      (UC Faculty + Buckets)
│   ├── csu_depbucket_cleaned_joined_pay_2013-2024.parquet      (CSU Faculty + Buckets)
│   └── Student-earnings-with-buckets.parquet                   (Grad Earnings + Buckets)
│
├── Faculty Data/
│   ├── CSU Data/
│   │   ├── Separate CSU Data/
│   │   ├── csu_bucket_pay_stats_by_year_campus_2013-2024.parquet
│   │   ├── csu_cleaned_joined_pay_2013-2024.parquet
│   │   ├── transparent_california_filtered_csu_salaries_2013-2024.parquet
│   │   └── transparent_california_no_dup_filtered_csu_salaries_2013-2024.parquet
│   │
│   ├── UC Data/
│   │   ├── Uc-faculty_2013-2024.parquet
│   │   ├── Uc_bucket_pay_stats_by_year_campus.parquet
│   │   └── Uc_faculty_timeseries.parquet
│   │
│   └── Old Data/
│
├── Student Data/
│   ├── student_pay_stats.parquet
│   ├── student_earnings_timeseries.parquet
│   ├── Student-earnings.parquet
│   └── earning_buckets.csv
│
└── Raw data files/
    └── all_csu_scraped_data_combined.parquet
```

---

### Repository Structure

* todo
│
├── data/
│   └── scrapes/
│       └── Raw downloaded and scraped source data
│
├── processing/
│   ├── join/
│   │   ├── parquet_improvements.py
│   │   └── Scripts for joining datasets together
│   │
│   ├── student/
│   │   └── Data processing for student-related datasets
│   │
│   └── faculty/
│       ├── csu/
│       │   └── CSU-specific processing files
│       │
│       └── uc/
│           └── UC-specific processing files
│
├── exploration/
│   ├── student/
│   │   └── Exploratory analysis of student data
│   │
│   └── faculty/
│       └── Exploratory analysis of faculty data
│
├── viz/
│   ├── output/
│   │   └── Generated charts, figures, and visual outputs
│   │
│   └── scripts/
│       └── Code used to create visualizations
│
└── tests/
    └── Tests for data-processing and analysis scripts</span></code></pre><h2><span>Folder Overview</span></h2>
Folder | Purpose
-- | --
data/ | Stores raw source data and scraped files.
processing/join/ | Combines datasets; includes parquet_improvements.py.
processing/student/ | Cleans and prepares student-related data.
processing/faculty/ | Cleans and prepares faculty data, organized by CSU and UC sources.
exploration/ | Contains exploratory analysis for student and faculty datasets.
viz/ | Contains visualization scripts and their generated outputs.
tests/ | Contains tests for the project’s scripts.
::

</body></html><!--EndFragment-->
</body>
</html>






