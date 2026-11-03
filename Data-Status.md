## Purpose

The purpose of this page is to keep an active record of the current state of the data. This is also a place to note issues with the data regarding source, collection method, and any important notes regarding how the data is.

Please update the date whenever you add to this page.

# Faculty (11/2/26)

## Shape and Schema of the Faculty Data

The dataset we are building for the faculty salary contains the following columns.

**UC**

| Column    | Type | Description |
| -------- | ------- | ------- |
| year  | INT    |  The reporting year of the record (currently ranging from 2013 to 2024).   |
| campus | STR     | The specific university campus (e.g., "santa cruz", "berkeley", etc.).    |
| name    | STR    | Faculty member's full name.   |
| title  |  STR  |  Faculties listed staff title.  |
| role | STR | Standardized role bucket. |
| original_department |  STR  | Raw faculty department data. |
| department |  STR  | Standardized faculty department bucket. (see below) |
| base_pay | INT | Base faculty salary. |
| gross_pay | INT | Total faculty compensation. |
| overtime_pay | INT | Overtime compensation. |
| other_pay | INT | Additional stipends, bonuses, or other compensation. |

**CSU**

| Column | Type | Description |
| -- | -- | -- |
| year | INT | The reporting year of the record. |
| campus | STR | The specific university campus or school name. |
| name | STR | Full name of the employee or faculty member. |
| title | STR | Official listed job or staff title. |
| role | STR | Standardized role bucket. |
| original_department | STR | Raw department data as originally reported. |
| department | STR | Standardized department bucket. |
| base_pay | INT | Base salary compensation. |
| gross_pay | INT | Total compensation received (gross pay). |
| overtime_pay | INT | Overtime compensation. |
| other_pay | INT | Additional pay, stipends, bonuses, or other compensation. |

Raw data and parquets can be found at the following [Google Drive](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link) (To be updated)

## Department Buckets

These are the current department buckets we are using. These are and should be subject to change/auditing in the future.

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


## Department Buckets

These are the current department buckets we are using. These are and should be subject to change/auditing in the future.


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

## Issues, Methodology, & Data Collection Notes


* All current data from the UC's was obtained via a California Public Records Act (CPRA) filing McCay filed on 9/16/26 as of 9/21/26 the CSUs have not responded. They only had department data for after 2013 hence why we are not doing 2013-2024 as opposed to the records that Transparent California had. 

**Note of Tenure and Hire Year Tracking**

* Because explicit original hire dates were unavailable in the current raw data, faculty tenures are measured starting from **2014**
    * This ensures that "Year 1" salaries reflect and actual initial year of employment observed in the time frame rather than the first observation of an existing employee.
    * The consequence of doing this is we lose a lot of data points on everyone who was hired before 2014. 
    * A further issue with doing this is it disregards cohort sizes.

**Issues with current buckets and bucketing logic**

* Currently the logic to filter by full time faculty is pretty faulty and makes for a lot of false positives and false negatives.
* The ILIKE case matching method currently is not very accurate with majors over all and there is not a clear separation for some groups.
    * Most notability **Education & Public Administration**, **Social Science & Communication vs Humanities & Languages**, **Agriculture, Food & Animal vs Science & Mathematics**
    * Each of these contain many fields that do not belong in that group, should be separated, and is unclear what field they belong to.

Graphs representing current issues

<img width="1584" height="620" alt="image" src="https://github.com/user-attachments/assets/ebb785ae-4d7f-4afe-b11f-34f87fc7dd74" />
<img width="1584" height="620" alt="image" src="https://github.com/user-attachments/assets/67ca4f23-99c1-4701-9b12-e2bb6a635c11" />
<img width="1584" height="620" alt="image" src="https://github.com/user-attachments/assets/a332676e-91cb-4784-b9db-48e5ce2ab1cc" />


# Student (10/12/26)

## Shape and Schema of the Student Data

The dataset we are building for the faculty salary contains the following columns.

| Column    | Type | Description |
| -------- | ------- | ------- |

## Department/Major Buckets

* Engineering 
    * Currently accounts for **(30 departments)**
* Computer Science
    * Currently accounts for **(15 departments)**
* Science & Mathematics
    * Currently accounts for **(36 departments)**
* Medicine & Heath Sciences
    * Currently accounts for **(26 departments)**
* Business, Economics & Finance
    * Currently accounts for **(14 departments)**
* Agriculture, Food & Animal
    * Currently accounts for **(24 departments)**
* Architecture & Environmental Design
    * Currently accounts for **(10 departments)**
* Humanities & Languages
    * Currently accounts for **(64 departments)**
* Social Sciences & Communication
    * Currently accounts for **(28 departments)**
* Education & Public Administration
    * Currently accounts for **(14 departments)**


## Issues, Methodology, & Data Collection Notes

* xyz
