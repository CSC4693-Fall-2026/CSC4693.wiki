# Faculty Data Updated 10/16/2026 

Currently accounting for **11** schools and **56,124** faculty

To see current Faculty analysis: [Faculty Analysis Notebook](https://github.com/CSC4693-Fall-2026/CSC4693/blob/Faculty-Data/Faculty/analyze_faculty.ipynb)

## Shape and Schema of the Data

The dataset we are building for the faculty salary contains the following columns.

| Column    | Type | Description |
| -------- | ------- | ------- |
| year  | INT    |  The reporting year of the record (currently ranging from 2013 to 2024).   |
| campus | STR     | The specific university campus (e.g., "santa cruz", "berkeley", etc.).    |
| first_name    | STR    | Faculty member's first name.   |
| last_name  |  STR  | Faculty member's last name.   |
| title_name  |  STR  |  Faculties listed staff title.  |
| department |  STR  | Standardized faculty department bucket. (see below) |
| base_pay | INT | Base faculty salary. |
| gross_pay | INT | Total faculty compensation. |
| overtime_pay | INT | faculty overtime compensation. |
| other_pay | INT | Additional stipends, bonuses, or other compensation. |

Raw data and cleaned parquets can be found at the following [Google Drive](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link)

## Department Buckets

After reviewing the research done by the [Academic Pay Lab](https://www.academicpaylab.org/), looking at the data we had, and using Cal Poly SLOs departments we have come up with the following department buckets.

*Note from the UC data alone there existed over 4000 unique departments so distilling is very necessary.*

* Engineering 
    * Currently accounts for **(191 uc + 65 csu departments)**
* Computer Science
    * Currently accounts for **(80 uc + 61 csu departments)**
* Science & Mathematics
    * Currently accounts for **(478 uc + 78 csu departments)**
* Medicine & Heath Sciences
    * Currently accounts for **(2,329 uc + 55 csu departments)**
* Business, Economics & Finance
    * Currently accounts for **(177 uc + 104 csu departments)**
* Agriculture, Food & Animal
    * Currently accounts for **(63 uc + 35 csu departments)**
* Architecture & Environmental Design
    * Currently accounts for **(118 uc + 39 csu departments)**
* Humanities & Languages
    * Currently accounts for **(457 uc + 230 csu departments)**
* Social Sciences & Communication
    * Currently accounts for **(340 uc + 163 csu departments)**
* Education & Public Administration
    * Currently accounts for **(114 uc + 102 csu departments)**

To see what filters are used review the following python notebook: [Filter & Sort Notebook](https://github.com/CSC4693-Fall-2026/CSC4693/blob/main/Faculty/filter_and_sort.ipynb)

*Uncategorizable or administrative/support units not fitting these educational departments were filtered out in an "Other" category during processing.* 

## Methodology & Data Collection Notes

* All current data from the UC's was obtained via a California Public Records Act (CPRA) filing McCay filed on 9/16/26 as of 9/21/26 the CSUs have not responded. They only had department data for after 2013 hence why we are not doing 2013-2024 as opposed to the records that Transparent California had. 

**Note of Tenure and Hire Year Tracking**

* Because explicit original hire dates were unavailable in the current raw data, faculty tenures are measured starting from **2014**
    * This ensures that "Year 1" salaries reflect and actual initial year of employment observed in the time frame rather than the first observation of an existing employee.
    * The consequence of doing this is we lose a lot of data points on everyone who was hired before 2014. 

### Current work on CSUs 

The current plan for CSU data is to scrape all their websites for [name, department, campus] then join that data via the name and campus onto the existing **Transparent California** data that we already have.
    * The limitation of this is that we will not have data for people whose name is censored or if multiple people with the same name work at the same campus they will be dropped as well. 

#### CSU Faculty Sources
Web scraped faculty information using sources below. You can find parquets in the Google Drive
(Scripts to web scrape were written by Claude, and then verified for accuracy by Rishan)

- San Francisco: https://bulletin.sfsu.edu/faculty/
- Chico: https://catalog.csuchico.edu/faculty-az/#facultytext
- Dominguez Hills: https://catalog.csudh.edu/general-information/faculty/
- Sacramento: https://catalog.csus.edu/faculty-directory/
- East Bay: https://www.csueastbay.edu/directory/profiles/bycollege.html
- Fresno: https://directory.fresnostate.edu/
- San Bernadino: https://www.csusb.edu/campus-directory
- Pomona: https://www.cpp.edu/faculty/index-new.shtml
- Humboldt: https://www.humboldt.edu/its/directory
- Sonoma: https://ldaps.sonoma.edu/fasd/

- CSUN, CSULA, CSULB, CSUCI, and CSUB: [All data scraping links are in the Colab Notebook in the Data Scrapers folder in Faculty](https://github.com/CSC4693-Fall-2026/CSC4693/blob/main/Faculty/data_scrapers/csu_data_scraper-3.ipynb)


## CSU Schema
Below is the schema for the CSUs, they will require some column cleaning before you are able to join. We have tried to indicate ones that will need particular cleaning. Any year that is listed is the start year of the faculty, even if the column names are different. Some parquets have just professors, some have other faculty as well (electricians, librarians, etc.), this will need cleaning once they are all combined. You can likely reuse a lot of the code that we did to clean our UC dataset.

### CSU Schema:

| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  University   |
| major | STR    |  Major or Null|

#### San Francisco State University: 687 entries in sfsu_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  San Francisco State University   |
| start_date  | STR    |  StartYear   |

#### Chico State University: 1468 entries in chico_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName   |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Chico   |
| year  | STR    |  StartYear   |

#### CSU Dominguez Hills
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName of DepartmentName   |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Dominguez Hills   |
| year  | STR    |  StartYear   |

#### CSU Sacramento: 807 entries in sac_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Sacramento   |
| start_date  | STR    |  StartYear   |

#### CSU East Bay
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, East Bay   |

#### CSU Fresno
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName   |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Fresno   |


#### CSU Northridge: 1091 entries
| Column    | Type | How it is formatted in the parquet |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Northridge     |
| major | STR    |  Major or Null|


#### CSU Los Angeles: 480 entries
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Los Angeles      |
| major | STR    |  Major or Null|


#### CSU Long Beach: 1840 entries
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Long Beach      |
| major | STR    |  Major or Null|

#### CSU Bakersfield: 498 entries
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Bakersfield |
| major | STR    |  Major or Null|

#### CSU Channel Islands: 461 entries
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Channel Islands    |
| major | STR    |  Major or Null|

#### Humboldt: 586 entries in humboldt_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  Cal Poly Humboldt   |
| major | STR    |  <NA> |

#### Sonoma: 392 entries in sonoma_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  Sonoma State University   |
| major | STR    |  <NA> |

#### Pomona: 817 entries in pomona_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  Cal Poly Pomona   |
| major | STR    |  <NA> |

#### CSU San Bernardino: 1165 entries in sanbern_cleaned.parquet
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  CSU San Bernardino   |
| major | STR    |  <NA> |

#### San Diego State University
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  San Diego State University   |
| major | STR    |  Null |

#### CSU Fullerton
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University, Fullerton   |
| major | STR    |  Null |

#### CSU San Marcos
| Column    | Type | How it is formatted in the parquet |
| -------- | ------- | ------- |
| name  | STR    |  First Last   |
| title| STR    |  TitleName  |
| department  | STR    |  DepartmentName   |
| school  | STR    |  California State University San Marcos   |
| major | STR    |  Null |

Documentation for CSC 4693 

- Filtered out base_pay = 0
- Filtered out all duplicates in transparent California
- Filtered out extra duplicates in csu data

Results of scraping:
- Jo Archibald != Josephine Archibald
- Joice Chang just wasn’t scraped from website but every other one was 
- Person worked at CSU only in 2024 for but csu scraping gets 2026 data
- Seems like a lot of retired professors 


#### Missing
- MB
- San Jose
- Stanislaus


#### Needs Update / Additional Info


# Other Data Resources
- [OpenPayrolls's University and College Employee Salaries](https://openpayrolls.com/university-college) (Potential Secondary Source)
- [AAUP's FCS FT Faculty Salaries](https://data.aaup.org/fcs-ft-faculty-salaries/) (Lacks individual data)
