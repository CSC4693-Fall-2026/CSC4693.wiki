**Salary focused faculty dataset audit**

- Weston:
  - Fixing data quality issues as they found them
  - three strategies, sampling and verifying by hand, validate via CSU faculty pay schedules, validate via CSU employee profile
  - Outliers from schedules
    - departing from their job early - 25% or greater drop in salary than expected
    - duplicate records
    - scraping issues - wrong titles, no lecturers
  - Expected counts off
- Kaitlyn:
  - parquets were scraped differently, names especially
  - found count of faculty missing from golden data set
  - fixed up all the parquets to be consistent
  - summarized in their report
- Grace:
  - combining the above with transparent california
  - modified joining logic for names, now just on first and last name
  - using transparent california title, assumed to be the most accurate
  - improved professor coverage
  - some remaining issues, missing professors from Fresno State, people w/ two different titles

### Faculty dataset cleaning

- McCay:
  - fixing department bucket issues, cleaning them and making them accurate
  - getting rid of hospital bucket, and moving science roles to their right home
  - new buckets seem to be more balanced (UC vs CSU wise) — should be even better after the data quality groups work
- Sam:
  - cleaning up buckets, specifically the difference between humanities and social science
  - looked at the queries to find what was being sent where
  - for ambiguous departments, see where other schools put them, aligned our bucketing accordingly

### Consolidating all visuals

- Nick:
  - created s3 bucket
  - created IAM user for us to read/write, will share credentials
  - allows for shared tableau workspace, upload data and connect via s3 connector
- Rishan:
  - integrating tableau charts into our future webpage
  - tech stack: typescript site using vite
- Sid:
  - thoughts on plotly
  - discussing tradeoffs of different tools for our final report webpage
- Jillian:
  - exploring google sites, observable
    - observable good at the scrollytelling thing
  - will share both so we can see the format of what it looks like
- Pierce’s thoughts: Use tableau for dynamic dashboards that pull from our data. Plotly more for looking at snapshots of data and statically hosting it.

**New Groups - last week to do data engineering!**

- **fix faculty issues - *Loaded Eeyores***
  - missing lecturers, early departures, duplicate records, role granularity
  - Weston, Grace, McCay, Kaitlyn, Sam
- **student data**
  - 1 3 5 year data compared to faculty data at their respective year
  - Rishan, Yahir
- **scrollytelling visuals, integrating into webpage**
  - be creative, prototyping new visuals
  - Pierce suggests not focusing on lots of charts (breadth) and instead look at the few key things and trying to creatively represent them in a few charts (depth)
  - Nick, Jillian, Sid, Leila