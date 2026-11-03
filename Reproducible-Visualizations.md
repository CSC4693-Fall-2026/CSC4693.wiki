## Nick
<img width="1043" height="583" alt="Screenshot 2026-11-03 at 2 31 25 AM" src="https://github.com/user-attachments/assets/4e91521d-020d-45ea-8729-7ba37ea7094c" />
<img width="1069" height="600" alt="Screenshot 2026-11-03 at 2 31 17 AM" src="https://github.com/user-attachments/assets/6d77e14c-c500-4347-b64f-dc5b1afe4f84" />
.twbx files pushed to github, pr open -- should be fully packaged workbook files

### Takeaways
- learning curve steeprer than expected
  - relations and unions are hard
  - data still not perfect, e.g. institution != campus name, requiring to create calculated fields
- need to determine how to connect to our parquets
  - tableau doesn't have a connector by default
  - there are workarounds, via S3 or DuckDB, worth exploring?

### Future Work 
| Picture             | We have                                                                                                                                                                 | We don't have                                                                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Scrollable map      | 5-year program pay for 33 UC and CSU campuses. One Cal Poly faculty pay number. A campus-and-department comparison, which is broader than a major.                      | Map locations. Private colleges. A bachelor's cut. Major names that match, and faculty benefits.                                                                                   |
| Scroll gap story    | A coarser Cal Poly version: department bucket instead of major, gross pay instead of pay plus benefits. Computer Science is one bucket where graduates earn more.       | One row per catalog major with both pay numbers. Pay plus benefits. A bachelor's cut. The old source files are gone.                                                               |
| CSU vs UC animation | Pay at 1, 4, and 5 years, and a program count. UC vs CSU can be told from the school name.                                                                              | A bachelor's cut, so the rebuilt numbers will not match the page. No faculty pay.                                                                                                  |
| Dot pay by major    | Faculty mean and spread for Cal Poly departments that already match a major name, such as Computer Science or English. A student median for the same department bucket. | A spread of graduate pay. A crosswalk from catalog major to faculty department to student program. Faculty benefits.                                                               |
| Role mix            | Year, campus, role, department, gross pay, and full name for both CSU and UC. This one can be rebuilt.                                                                  | Separate first and last names. A bar color for some job types, including trainee, medical resident, and student workers. No student pay. This chart does not use the student file. |

