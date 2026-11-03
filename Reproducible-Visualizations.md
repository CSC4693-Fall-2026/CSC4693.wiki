## Visualizations
<img width="1043" height="583" alt="Screenshot 2026-11-03 at 2 31 25 AM" src="https://github.com/user-attachments/assets/4e91521d-020d-45ea-8729-7ba37ea7094c" />
<img width="1069" height="600" alt="Screenshot 2026-11-03 at 2 31 17 AM" src="https://github.com/user-attachments/assets/6d77e14c-c500-4347-b64f-dc5b1afe4f84" />
.twbx files pushed to github, pr open -- should be fully packaged workbook files


**Campus/Department Base Pay**

https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentBasePay/Dashboard1?publish=yes

**Department/Year Base Pay** 

https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/DepartmentYearBasePay/Dashboard2?publish=yes

**Campus/Department/Year Base Pay**

https://public.tableau.com/app/profile/kaitlyn.carrillo/viz/CampusDepartmentYearBasePay/Dashboard3?publish=yes

**1 Year vs 5 Year Earnings by Department**

https://public.tableau.com/views/1_year_vs_5_year/Sheet1?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link 

**1 Year vs 5 Year Earnings by Program**

https://public.tableau.com/app/profile/nicholas.carboni/viz/Book2Mostprogramspaymorefiveyearsoutthantheydidafteroneyear_/Sheet1?publish=yes

### Takeaways
- learning curve steeper than expected
  - relations and unions are hard
  - data still not perfect, e.g. institution != campus name, requiring to create calculated fields
- need to determine how to connect to our parquets
  - tableau doesn't have a parquet connector by default
  - there are workarounds, via S3 or DuckDB, worth exploring?

### Future Work 
1. Scrollytelling visuals 


| Visual | Story | Data availability |
|---|---|---|
| **Scrollable map** | Compare graduate and faculty pay across California campuses, then explore gaps by field at Cal Poly. | All 33 UC/CSU campuses supported. Field comparisons available; map needs coordinates. |
| **Scroll gap story** | Show how faculty–graduate pay gaps vary across Cal Poly fields and how averages hide extremes. | Fully supported using 2024 faculty gross pay and weighted five-year graduate earnings by department. |
| **CSU vs UC animation** | Track how graduate earnings diverge between CSU and UC campuses over 1, 4, and 5 years. | Fully supported using count-weighted program medians. Missing years excluded. |
| **Dot pay by major** | Compare individual faculty salaries with graduate earnings within a field. | Faculty salary distributions available; only graduate medians, not individual earnings. |
| **Role mix** | Compare department staffing composition with each role's share of total pay. | Fully supported for UC/CSU, 2013–2024. Job titles may need grouping. |


2. Storing our golden data, connecting to tableau
