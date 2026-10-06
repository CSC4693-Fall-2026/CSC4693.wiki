# Questions We Have 🧐
 # Re-Ordered and Categorized

## Data Validation, Outliers & External Benchmarks

* What programs have enough student and faculty data to make a fair comparison? (Yahir)
* What are the outliers, and can they be explained across the dataset? (Weston)
* What other aggregated datasets/summaries exist in this space? Do the results generally agree or disagree? Why? (Weston)

**To answer these questions we need:**

* **Faculty** departments, campus, counts, salaries.
* **Student** departments, campus, counts, salaries.
* **Other** External data sources for aggregates (GCC, TC, College Scorecard, etc)

## Baseline Questions

* What does typical compensation look like across the different fields for faculty? (Yahir)
* How do graduate earnings change after graduation? (Yahir)
* How do the distributions of salaries look across majors, universities, and student/faculty status? (Weston)
* What are the salary gaps and summary statictics across varying levels of splits (major, university, system, etc)? (Weston)

**To answer these questions we need:**

* **Faculty** departments, campus, Job Titles, counts, salaries.
* **Student** departments, campus, counts, salaries.
* **Other** summary statistics

## System Comparisons 

* Do salary differences between graduates from different colleges change depending on their major, the success or reputation of the college, or other factors? What is the relationship between college, major, and post-graduation salary? (Jillian)

**To answer these questions we need:**

* **Faculty** 
* **Student** campus, salaries, counts
* **Other** summary statistics (for CSU vs UC campuses)

## Trajectories & Paths

* How do salaries compare between different college majors? Does the difference in salary correlate with differences in industries and career opportunities? (Jillian)
* What does the trajectories of faculty salaries vs alumni salaries compare over their tenure by department? (McCay)
* Is it have been more lucrative to be a Teacher or an Industry by department? (McCay)
* For a given program, how many students go back to research/academia? (Weston)
* Do salaries for college graduates and teachers accurately correlate with inflation rates, or is the gap between their earnings getting larger over time? (Jillian)

**To answer these questions we need:**

* **Faculty** 
* **Student** 
* **Other** 

## Relational Analysis

* Do higher-paid faculty cohorts (Comparing CSUs & UCs by department) correlate with steeper salarie trajectories for their alums at the say 5, 10 year marks? (McCay)
* What are student/faculty correlated with? What are the statistically significant and insignificant predictors of faculty salary? (Weston)
* Depending on whether you might do Teaching or Industry, how long till you pay off your degree? (Cost of attendance data data) (McCay)

**To answer these questions we need:**

* **Faculty** campus, salaries, departments, location, counts, department sizes
* **Student** 
* **Other** 

---


# Appendix Categories

### Foundational things, what can we do with the raw data
* What is the median xyzabc
  * faculty & graduate salaries (1, 5, 10 years)
    * can split by department, location, campuses, age groups, salary brackets?
* What is the annual increase for xyzabc
  * inflation/cost of living
  * graduate & faculty earnings
    * by campus, location, department
  * Tuition prices?
* Where is the plateau for Faculty, where is it for Students?
* What tenure are the biggest jumps
* What department has the most or biggest xyzabc
  * Graduate vs. faculty earnings gap (lowest, highest)
* Distributions of stuff

### UC vs CSU
* What is the difference between CSU prof vs UC prof Year 1 in the same department
* Do pay gaps change overtime and if so how between these systems for professors
* Lowest paid departments, Highest paid departments bt system.

### Academia vs Industry
* What's the gap
* All the things we've already been asking

### Department vs Department
* How is retention in these departments
* Do higher earning departments produce higher earning students

### Timeline Dynamics (a bit harder)
* How have things changed overtime
* Inflation Adjust and all that stuff, whats a professors pay like between 2011 and 2024. Idk if this is in our projects mission statement
* What cohort got it the best, or got it the worst.

### Economics of the degrees
* Opportunity cost stuff
* Can we predict stuff
* What would happen to budgets if we paid teachers xyz in abc department compared to xyz school/system.

---

**Yahir**
- High Level
  - How does the relationship between faculty compensation and graduate earnings differ across the different majors in California? (Business vs CS etc)
    - Maybe finding ratios for each major, plotting them out ?
  - How does that relationship differ among UCs and CSUs?
    - Ratios of the UC vs CSUs, whats the difference

- Low Level
  - How do graduate earnings change after graduation?
    - the 1, 5, 10 year differences
  - What does typical compensation look like across the different fields for faculty?
    - faculty earnings in different fields, across UC and CSUs, comparing them
  - What programs have enough student and faculty data to compare fairly?
    - don't want to compare data that is small

**Weston**
* High Level
     * What are student/faculty correlated with? What are the statistically significant and insignificant predictors of faculty salary?
     * What other aggregated datasets/summaries exist in this space? Do the results generally agree or disagree? Why?
     * How do the distributions of salaries look across majors, universities, and student/faculty status?
     * For a given program, how many students go back to research/academia? 
* Low Level
     * What are the salary gaps and summary statistics across varying levels of splits (major, university, system, etc.)?
     *  What are the outliers, and can they be explained across the data set?

**Jillian**
* Do salaries for college graduates and teachers accurately correlate with inflation rates, or is the gap between their earnings getting larger over time?
* How do salaries compare between different college majors? Does the difference in salary correlate with differences in industries and career opportunities?
* Do salary differences between graduates from different colleges change depending on their major, the success or reputation of the college, or other factors? What is the relationship between college, major, and post-graduation salary?

**McCay**

**Simple Questions:**

<ins>def tenure</ins>: the length of time someone holds a job or office
* For **faculty** this is how long they've been working at their university.
* For **students** this is how long they've been in their career.

---

Dear traveler, what does the trajectory of faculty salaries vs alumni salaries compare over their tenure, broken down by department?

**To answer this question we need:** 

* Faculty: Department, Base Salary, Year, Tenure.
* Student: (Feild of study =? Department), Earnings at whatever years we can get

Dearest traveler, I see you have UCs and CSU systems alone; what does the compensation gap between them at say 1, 5, and 10 years???

**To answer this question we need:** 

* Faculty: Campus, Year, Tenure, Base Salary

My dear tranveler, when I grow old and weary would it have been more lucrative to be a Teacher bound to the book or an Industry worker bound to the 9-5? Also by department cause im still having trouble picking my major? :D

**To answer this question we need:** 

* Faculty: Year-10 Salaries (median), Deaprtment
* Student: Year-10 Salaries (median), Department

**What do the people want to know?? (harder questions)**

I have a question, now I may be *reaching* however, I was wondering do higher-paid faculty cohorts (Comparing CSUs & UCs by department) correlate with steeper salarie trajectories for their alums at the say 5, 10 year marks?

**To answer this question we need:** 

* Avg Faculty Salary by department/(system or campus maybe even), Student 5 year and 10 year post degree earnings by Dept/System

Jee wizz this school stuff is super expensive, depending on what track I go, teaching or industry, when will I pay off this degree??

**To answer this question we need:** 

* We would want total earnings overtime (probably inflation adjusted) and we would want how much the degrees cost overall probably from schools COAs.

---

# Re-Ordered and Categorized

## Data Validation, Outliers & External Benchmarks

* What programs have enough student and faculty data to make a fair comparison? (Yahir)
* What are the outliers, and can they be explained across the dataset? (Weston)
* What other aggregated datasets/summaries exist in this space? Do the results generally agree or disagree? Why? (Weston)

**To answer these questions we need:**

* **Faculty** departments, campus, counts, salaries.
* **Student** departments, campus, counts, salaries.
* **Other** External data sources for aggregates (GCC, TC, College Scorecard, etc)

## Baseline Questions

* What does typical compensation look like across the different fields for faculty? (Yahir)
* How do graduate earnings change after graduation? (Yahir)
* How do the distributions of salaries look across majors, universities, and student/faculty status? (Weston)
* What are the salary gaps and summary statictics across varying levels of splits (major, university, system, etc)? (Weston)

**To answer these questions we need:**

* **Faculty** departments, campus, Job Titles, counts, salaries.
* **Student** departments, campus, counts, salaries.
* **Other** summary statistics

## System Comparisons 

* What is the compensation gap between UCs and CSU systems at 1,5, 10 years? (McCay)
* How does the relationship differ among UCs and CSUs? (Yahir)
* Do salary differences between graduates from different colleges change depending on their major, the success or reputation of the college, or other factors? What is the relationship between college, major, and post-graduation salary? (Jillian)

**To answer these questions we need:**

* **Faculty** campus, university system (UC / CSU), department, salaries, count, job titles
* **Student** campus, university system (UC / CSU), department (CIP code), earnings, years after graduation, counts
* **Other** summary statistics (by campus/systems), possible locations / cost of living

## Trajectories & Paths

* How do salaries compare between different college majors? Does the difference in salary correlate with differences in industries and career opportunities? (Jillian)
* What does the trajectories of faculty salaries vs alumni salaries compare over their tenure by department? (McCay)
* Is it have been more lucrative to be a Teacher or an Industry by department? (McCay)
* For a given program, how many students go back to research/academia? (Weston)
* Do salaries for college graduates and teachers accurately correlate with inflation rates, or is the gap between their earnings getting larger over time? (Jillian)

**To answer these questions we need:**

* **Faculty** department, campus, salaries, job titles, years employed
* **Student** department, campus, earnngs (1,5,10 years), graduation cohort, industry working in, graduate counts
* **Other** inflation, cost of living

## Relational Analysis

* How does the relationship between faculty compensation and graduate earnings differ across the different majors in California? (Business vs CS etc) (Yahir)
* Do higher-paid faculty cohorts (Comparing CSUs & UCs by department) correlate with steeper salarie trajectories for their alums at the say 5, 10 year marks? (McCay)
* What are student/faculty correlated with? What are the statistically significant and insignificant predictors of faculty salary? (Weston)
* Depending on whether you might do Teaching or Industry, how long till you pay off your degree? (Cost of attendance data data) (McCay)

**To answer these questions we need:**

* **Faculty** campus, salaries, departments, location, counts, department sizes
* **Student** campus, system (UC / CSU), department, earnings, graduate cohort, counts
* **Other** tuition costs, inflation, cost of living, external factors?

---


# Appendix Categories

### Foundational things, what can we do with the raw data
* What is the median xyzabc
  * faculty & graduate salaries (1, 5, 10 years)
    * can split by department, location, campuses, age groups, salary brackets?
* What is the annual increase for xyzabc
  * inflation/cost of living
  * graduate & faculty earnings
    * by campus, location, department
  * Tuition prices?
* Where is the plateau for Faculty, where is it for Students?
* What tenure are the biggest jumps
* What department has the most or biggest xyzabc
  * Graduate vs. faculty earnings gap (lowest, highest)
* Distributions of stuff

### UC vs CSU
* What is the difference between CSU prof vs UC prof Year 1 in the same department
* Do pay gaps change overtime and if so how between these systems for professors
* Lowest paid departments, Highest paid departments bt system.

### Academia vs Industry
* What's the gap
* All the things we've already been asking

### Department vs Department
* How is retention in these departments
* Do higher earning departments produce higher earning students

### Timeline Dynamics (a bit harder)
* How have things changed overtime
* Inflation Adjust and all that stuff, whats a professors pay like between 2011 and 2024. Idk if this is in our projects mission statement
* What cohort got it the best, or got it the worst.

### Economics of the degrees
* Opportunity cost stuff
* Can we predict stuff
* What would happen to budgets if we paid teachers xyz in abc department compared to xyz school/system.

 