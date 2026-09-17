# September 15th Meeting Notes:

- Summit on Oct 3 or 4th?
- After next sprint completes, we are going to take a break for a week and do a retrospective/peer feedback
- Next meeting will be Pierce training us how to write good peer feedback
- We are going to be graded on quality of our peer feedback that we give, not the peer feedback that we get

## Client Hook and Mockup Group:
- Hook Presented: "Did your professors teach you to out earn them?"
- Click through slides to compare how new grads compare to professor salary over time, this would be the interactive part of our website
  - This would not just be a picture, it would be a fun, clickable part that users need to go through to get the information
- Have a Why? section that includes data and everything that we came up with in this project
- Do we think that this headline is interesting?
  - Overall consensus: yes it is good, and we can improve it as we get more interesting insights from data (salary gaps between majors, etc.)
- Pierce critique: graphics are more of infographic things, where the picture is the capture. Does not do a great job of visually conveying the information. Great visual storytelling is less about graphic design aspect, more about conveying a more dense data story into a graphic that can make sense for people
  - Potential group for really good examples of data journalism
  - Pierce will send out a few examples in Slack
  - Make good visualization by removing a lot of "chart junk", get down to essence of it and the story you are trying to tell

## Faculty Data Group:
- Faculty Data Parquet: https://drive.google.com/drive/folders/1_LP8jV4hufEbHZGXeVdRZ-It0lh1VJyD?usp=drive_link
- Report: https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Faculty-Data-%E2%80%90-Week-3
- Transparent California is what they mainly focused on, data from 2011-2024
- Biggest issue when cleaning the dataset was no IDs
  - Common names, missing department fields, and other missing data is a hurdle to overcome
- Ideal schema for the faculty-data in the GitHub
- Started going to pull individual CSU/UC and joined them onto the Transparent California dataset to get department information
  - Still ran into department joining
- We need to come up with how to scrape the faculty data
- Cal Poly proof of concept in the GitHub
- McCay signed up for Transparent California to try to get more information
- Practice good documentation in GH Wiki so we can swap around groups
- The gcc dataset is anonymous, anyway that we could make it not anonymous?

## Graduate Pay group:
- GH Branch: https://github.com/CSC4693-Fall-2026/CSC4693/tree/Student-Data
- College Scorecard is main datasource: isolate by bachelors and postgrad degrees
- Deciding on key to join on is still up in the air
- A lot of privacy suppression
- Renaming happened, so we need to clean up the dataset for this to solve
- Data structured more by department and college whereas faculty group more individual based

## Steel Thread Group:
- Report: https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Steel-Thread-Report
- Worked with same datasets as other groups
- Did a proof of concept for Cal Poly graduates and faculty
- Is not a lot of public data that has all the features that we want, we will need to build it
- Got median salaries of majors
  - Other pay column has negatives?
- When doing aggregate statistic, have n, so we are consistent (ex: n > 10)
- Put it into a distribution and other exploratory graphs to get quick insights
- Used program name field to do an outer join: have some good visuals
- Community Colleges have less data. We may need to drop this, because it is a feeder into the UC/CSU system anyways.
- Potentially filter down to bachelors and masters
- Why is Business an outlier?
  - Ex: Cash cow master programs, redirected back to faculty pay
- Faculty pay looks to be over student pay when aggregated by department
- Scaling what was done manually for this small sample is going to be a big issue that we need to address (ex: cleaning majors and depts)

## For next week:

### Biggest risks/unknowns:
- No robust solution to faculty pay data that has complete information for what we want to do
- Curious to know if there is other data for student pay, right now we might be too reliant on the College Scorecard source
- Joining the datasets to make the full dataset has a lot of little inconsistencies that will be a big problem to address

### Groups (we will now form groups, Pierce is backing off):
- **Faculty Data (McCay, Pranav, Kaitlyn, Rishan)**
  - Getting datasets joined better, more robust
- **Investigation into Data Journalism (Weston, Grace, Nicholas, Leila)**
  - Different methods that have come out for effective Data Journalism presentation
- **Steel Thread Group (Sean, Sid, James)**
  - Work on refining ways to join the faculty and graduate dataset, especially as we scale up
- **Documentation Group (Sam, Yahir)**
  - Gather what we have so far, and put it all in one place
  - Makes switching groups easier
- Jillian joins either Steel thread or Documentation Group