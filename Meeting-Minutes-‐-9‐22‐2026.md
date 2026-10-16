# September 22nd Meeting Notes

## Documentation Group

- had team gather everything that we gathered in past meeting minutes and checked in with every team.
- created getting started page on the WIKI that keeps track of what current teams are doing and what past teams have done, easy to find links on the [[wiki](https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Getting-Started)](https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Getting-Started)
- Made an Google Doc overview of highlights from scientific visualization class.
  - Structure when creating a visualization → audience, expressive of the truth, effective encodings.
- Pierce: reference to challengers explosion.

## Data Journalism Group

- Investigated ways data storytelling is done and the tech stacks of the solutions that we liked that were engaging.
- Presented various data visualizations and articles that told compelling stories with data and tried to emulate them.
- The articles are linked in our wiki..
- Two scrollable visualizations using Scrollama and D3.js.
- Animated visualization of distribution at the department level of faculty vs graduate pay.
- Pierce: concerned we wont have data at the department level for post graduate salaries.
- Pierce: Need to determine a simple compelling story.

## Faculty Group

- Transparent California got back about the data request but said it was $1000 so didn’t use.
- California public records request, got data from UC’s within 24 hours, CSU’s still haven’t gotten back yet.
- Using based pay because it is less volatile than gross pay due to grants.
- Made buckets for departments.
  - Used Cal Poly’s departments and then inspired by Academic pay lab to extend departments, UC’s had many different departments and had to filter.
  - Used data points from 2014 to 2024 since there wasn’t date of hire.
  - Data collection and distilling with SQL statements.
- For CSU’s there was no clean source so they were scraped by hand, couldn’t always fill schema (15 total CSU’s included).
  - Goal is to join on Name.
- All of the raw data is in the Google Drive linked in the Wiki.
- CSU data is not joined into overall faculty dataset yet due to the different schemas for each of the CSU’s, individual parquet’s for each CSU, still need to be cleaned and joined and then join with overall UC dataset.
- Pierce: no need to maintain names, strip that out.
- Keeping it for now to join everyone with all of the department and pay data (to join in metadata).
- Documentation in Wiki is very through if anyone has questions.
- [https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Faculty-Data](https://github.com/CSC4693-Fall-2026/CSC4693/wiki/Faculty-Data).

## Steel Thread

- Developed a script to make some graphs based on CSU’s directories.
- Made a SDSU and Long Beach score card. The scripts usable with the new data.
- Made graphs comparing faculty and graduate pay.
- Trend that Computer Science graduates are out earning faculty. Biology and Economic also in around the same spot.
- Pierce: wouldn’t use an LLM for this type of visualization (static graph) should just use Tableau to have full control and it faster. LLM use allowed, however Tableau is very straight forward, lots of control over it, short learning curve, free to use.
- Joined the cleaned UC data to the college-score card and matched on Campus and Department.
  - Below 10 size for each row.
  - At UC’s graduates are earning less than UC faculty, compared to Cal Poly graduates are earning much closer to faculty pay.
  - UC faculty make more than faulty at CSU’s but same general differential (Computer Science compared to education or business and see the same discrepancies).
- Didn’t update wiki yet but will be updated after the meeting..

## Pierce

Pierce: Academic Pay Lab looks adjacent to the investigation and validates that this is an interesting direction to pursue

Pierce: Would be good to have a baseline data to show high level aggregate information (What do new graduates across the entire united states make, across California, what is faculty pay) Overall trendlines so that we have a sanity check at the end. Want to look at the aggregate buckets to gut check the fine grained results.

## Peer Feedbacks and Retrospective

We are all going to write 2 peer feedbacks and basic notes that will prepare us for a retrospective

### SBI - Situation, Behavior, Impact Feedback Model

Enables you to give feedback that allows the person to better receive it

- Breaks feedback into a clinical description of the situation (No judgement, literally what was the situation).
- Describing the behavior as is, not opinions or judgements.
- Impact is the impact on you as a result of the behavior, not trying to psychologize the person you are giving feedback on. Purely saying what was going on in your head and how that impacted you.

Shouldn’t be particularly long, going to do 2 of them. Make it clear who the feedback was about and then deliver it to the person it was about. Going to be evaluated not on the feedback you receive but on the quality of the feedback that you give. It won’t hurt the other person’s grade if you are critical. Goal is for you to learn how to give good feedback and get good high quality feedback. Getting feedback from peers is very important but most of the time people don’t get it because no one wants to say anything. Are you writing good clinical useful feedback. It should be constructive feedback. Can be any of your interactions with people. Reach out to people outside of class time to deliver feedback, it should be professional constructive feedback.

Retrospective next week. Can answer the questions as bullet points. Want to come up with what you think has been going well, not well, and what are the 2 biggest open questions that we need to figure out about the project to be successful. Do not use an LLM. No being judged on writing ability. Going to use that as a launching point for new sprint work next Tuesday.