## Why we looked at this

We were interested in answering the question of which roles exist in the UC and CSU pay data, and which ones belong in our comparisons? We were also concerned that keeping only professors and lecturers could lose important information.

## Sorting our roles

UC has about 5,600 distinct job titles (2013 to 2024). CSU has about 400 (2024). We then sorted these into 12 UC roles and 8 CSU roles.

Currently using ordered keyword rules on the job title. The first match wins, and anything that matches nothing is staff.

UC 2024:
| Role | People | Median gross pay | Base pay below $35,152 |
| --- | ---: | ---: | ---: |
| Ladder faculty | 10,505 | $211,383 | 1% |
| Clinical / adjunct / in-residence faculty | 12,181 | $247,831 | 13% |
| Lecturers | 6,356 | $20,946 | 63% |
| Recalled emeriti | 1,523 | $35,592 | 53% |
| Teaching assistants, readers, tutors* | 21,494 | $17,706 | 88% |
| Grad student researchers* | 15,728 | $31,464 | 60% |
| Postdocs | 8,379 | $65,268 | 33% |
| Researchers, specialists, librarians | 7,935 | $77,025 | 24% |
| Medical residents | 7,757 | $81,723 | 6% |
| Extension instructors | 4,061 | $5,700 | 100% |
| Undergrad student workers* | 73,499 | $3,473 | 95% |
| Staff | 186,117 | $74,355 | 24% |

CSU 2024:
| Role | People | Median gross pay | Base pay below $35,152 |
| --- | ---: | ---: | ---: |
| Ladder faculty | 12,387 | $118,320 | 9% |
| Lecturers | 22,452 | $19,910 | 68% |
| Supplemental teaching pay* | 12,160 | $0 | 99% |
| Researchers, specialists, librarians | 1,732 | $76,932 | 27% |
| Postdocs / research fellows | 179 | $26,196 | 80% |
| Visiting faculty | 32 | $49,879 | 47% |
| Counselor interns | 70 | $13,237 | 96% |
| Staff | 34,828 | $59,333 | 29% |

The CSU data has no student employees (no TAs, graduate assistants, or student assistants).

## Recommendation for who we should focus on for our comparisons / visualizations

Now that we have the role as an extra field, we can choose the correct group based on the question we are trying to answer. Given the main question is "Did your professors teach you to out-earn them?", we should really be focusing on who has the most impact in teaching a student. From our findings the best match for this would be ladder faculty, which are almost all full time and exist in both systems. We should also include full-time lecturers as they do a large share of the teaching, especially at CSU, where there are about 22,500 lecturers vs 12,400 ladder faculty. (We can get a rough filter for full time by filtering base_pay >= 35152).

## Deliverables

Added a new D3 visualization under viz/scripts/role-mix/. It is a chart of role share by bucket. It toggles between people and pay and has a year slider for 2013 to 2024.

Also updated the three USE_THIS notebooks to incorporate the new role column.