## Tasks

- [ ] Find adequate graduate and faculty data
- [ ] Wrangle together a small dataset
- [ ] Perform a simple end-to-end analysis
- [ ] Note limitations and problems

---
## Approach

 1. Find a source of faculty earnings that include Cal Poly faculty.
 2. Use Cal Poly's Faculty page to correlate which programs belong to which faculty
 3. Clean and join faculty dataset
 4. Clean graduates dataset
 5. Analyze per-major trends across both datasets
 6. Create accompanying visuals for presentation

---
## Data

For the purposes of this conceptual exploration, we decided on using data from only Cal Poly students and faculty. This helps address the major issue of salary resources lacking major/department data; by working with a small number of individuals, we can manually fill in that information ourselves using Cal Poly's faculty and staff page.

- [College Scorecard Data](https://collegescorecard.ed.gov/data/) (For graduate earnings data)
- [Transparent California (2024)](https://transparentcalifornia.com/salaries/2024/california-state-university) (Contains earnings data for Cal Poly faculty/staff)

--- 
## Dataset

- Graduate data: [Link here](https://github.com/CSC4693-Fall-2026/CSC4693/blob/6-steel-thread/Steel%20Thread/for_analysis/calpoly_scorecard.csv)
- Faculty data: [Link here](https://github.com/CSC4693-Fall-2026/CSC4693/blob/6-steel-thread/Steel%20Thread/for_analysis/calpoly_major_medians.csv)

---
## Analysis

Aggregate earnings across different groups:
- Compare grad/faculty earning ratios across different programs/majors
- Compare grad/faculty earning ratios across different lengths of time post-grad
- Create simple data visualizations (R or Python)

[Colab Notebook](https://colab.research.google.com/drive/1WuF70ro59WnAq0bd9RfRHQT37VoesYbG?usp=sharing)

---

## Limitations

#### Resources
- Few options to pick from for post-secondary employment data that track earnings over multiple years.
- A lot of faculty earnings data omit major/program details or were school-specific

#### Pre-processing

- Transparent California data is very expansive, but does not include major/program features, so we manually had to find this data from the school's specific faculty page to fill in.
- Cleaning data to use a standard list of majors/programs which may slightly differ was tedious ("Chemistry" vs "Chemistry and Biochemistry").
- Plenty of missing/outlier data (Emeritus professors, niche programs)
