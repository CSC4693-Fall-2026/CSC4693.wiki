**Class notes 10/27**

**Sam and Sid: rollups and visuals**

- Sam worked with Kaitlyn on the rollup data, now two parquets with median pay per department, ready for EDA
- Sid made UC/CSU faculty pay vs. graduate earnings visuals by department, noticed some outliers
- Open question: minimum number of records for a department to be included

**Rishan: College Scorecard**

- Scorecard data is scattered, some cohort years skipped and some past earnings updated later
- Made a table of what’s available, will post to the wiki
- Big limitation: only covers Title IV students (students receiving aid)
- If the Title IV share is similar across schools, it’s just a caveat. If it varies a lot (10% vs 90%), it’s real selection bias
- McCay: student data has never been documented on the wiki, Rishan will add this week’s findings

**Kaitlyn (for Leila): combined faculty dataset**

- Combined all UC and CSU faculty data, 2013 to 2024
- One source wasn’t filtered to professors/lecturers (about 3M rows, included nurses), Kaitlyn reran it
- CSU LA was missing because its titles were all null and got filtered out, fixed and updated in the Drive

**Grace, Weston, Jillian: outliers**

- Grace (humanities): low outliers were mostly people retiring or leaving in 2024, so partial-year pay. 2023 also had new hires. Can check prior records, but not for 2024 new hires
- Weston (social sciences): Bakersfield and Northridge skewed, most sampled outliers were assistant/associate professors misclassified as “Professor” in scraping
- Jillian (science and math): some faculty left mid-year, high outliers mostly had extra roles like dean
- Grace: Bakersfield, Chico, and Northridge consistently have the most outliers, business has the fewest
- Weston found official 2025 CSU faculty counts by campus and rank. Our records are about 67% below across 21 campuses, Bakersfield has zero assistant/associate professors and about 120 extra professors, lecturers heavily underrepresented
- Nicholas scraped department-level counts for eight schools and checked against IPEDS, lined up with Weston’s numbers
- Keep deans in, that’s what they’re actually paid
- Fold this into the golden dataset: a schedule-based salary column and a final computed salary column. Pick a formula and document it
- Keep the final column name constant so visuals always use the right field
- Lecturer ranges (A to D) and “Professor”-only titles: wire in a best guess now, refine later
- Need to know why the count gaps exist before deciding if the data is representative

**McCay, Pranav, Sean: pipeline audit**

- McCay reran the full pipeline from raw data as a “new developer,” made an issues wiki page
- Removing filters grew UC from about 240K to 3.6M rows and doubled CSU, buckets now 3 to 4x bigger with maintenance and other staff mixed in
- Uncategorized grew from about 600 to 5,900 departments
- Current roles only split ladder vs. lecturer, not assistant/associate
- Pipeline makes lots of intermediate parquets, 50+ unclear files in the Drive, notebooks still full of EDA
- Repo structure getting messy, wiki and student docs out of date
- Pierce: drop medical, it’s basically a working hospital with negative base pays and a different question

**New groups**

**Faculty pay columns**  
Members: Weston, Grace  
Task: Add final salary columns to the golden dataset and keep investigating outliers

**Student earnings and Title IV**  
Members: Rishan, Sean, Jillian  
Task: Investigate the Title IV limitation, pick one consistent set of Scorecard years, add a final earnings column

**Golden dataset visuals**  
Members: Sam, Kaitlyn, Sid  
Task: Build EDA and final visuals on the golden dataset that regenerate automatically

**Pipeline reproducibility**  
Members: McCay, Pranav, Nicholas  
Task: Make the pipeline reproduce the golden dataset from raw data