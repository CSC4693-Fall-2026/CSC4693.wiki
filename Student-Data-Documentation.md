## **Current Documentation (Updated to Wk3 - Sean, Yahir, Jillian)**

### **Selected Source:** College Scorecard
Features:
- Provides earnings by institution, field of study, and credential level
- Includes tuition, debt, completion rates, and other college characteristics
- Best suited for standardized comparisons across many schools and majors
- Very accessible (Public downloadable datasets, API, good documentation / data dictionaries)

Why not others:
- **PSEO:** Does not include California
- **CSU / UC Earnings:** Has 10-year horizons, but only summary statistics (no individual data rows)
- **GSR (Cal Poly):** Limited scope + cannot access

Scope:
- California public universities (CSU / UC)


## Rough Schema
- Rows: one row per institution x 4-digit CIP program x credential level
- Columns:
  - Institution keys and metadata: UNITID, INSTITUTION, SYSTEM (CSU/UC), city, state, undergrad_enrollment
  - Program identifiers:
    - cipcode, program, credlev, completions
  - Earnings:
    - earn_mdn_1yr
    - earn_mdn_4yr
    - earn_mdn_5yr
    - earn_count_1yr
    - earn_count_4yr
    - earn_count_5yr
  - Availability status: (Scorecard withholds any cell with < 16 people, replaces with PS, different from absent data, but still not used)
    - status_1yr
    - status_4yr
    - status_5yr
  - Join Key:
    - unitid + ... (work in progress / need to find how to join)

## Parquet file view (sample of 25):

<img width="1293" height="468" alt="Screenshot 2026-09-21 at 11 29 30 AM" src="https://github.com/user-attachments/assets/c0f8d31c-6853-4e1c-987e-444655ab7467" />


