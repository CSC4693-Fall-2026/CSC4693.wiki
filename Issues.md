# Data Issues

**Agenda:** Auditing, Data Pipeline, Repo Structure, and Documentation

The purpose of this page is to document the issues McCay and Pranav found while auditing the data. We also discuss the solutions! (10/26/26)

## Auditing Issues

From last week to this week the UC dataset has grown from **246,254** to **3,660,661** rows while CSU has gone from **72,066** to **148,284** rows. 

This is the result of removing the filters from before, and has resulted in making the current department buckets either **3x** or **8x** in size. The amount of departments that are categorized has climbed over **10x** from under 600 to **5,934 categorized departments.** 

<img width="395" height="407" alt="image" src="https://github.com/user-attachments/assets/3136e14f-7649-47a0-96a6-c5f035d39652" />
<img width="1210" height="179" alt="image" src="https://github.com/user-attachments/assets/92f9bf12-712d-49b3-a453-53c5dfe3c075" />


This should be handled and audited **ASAP** to make sure we can preserve our data integrity. I believe from 2 weeks ago, the department bucket quality issue should be addressed. (ie. Law and Teaching shouldnt be in the same bucket) These buckets should also be validated, at least twice.

## Data Pipeline Identity Crisis

Currently the data pipeline takes the raw data and processes it into **7 parquets** for CSU, **3 parquets** for UC, and **4 parquets** for student data. That doesn't take into account the **over 50** data files (not raw) contained in the Google Drive. 

The data pipeline also contains a lot of data analysis, data visualization, and other data queries unrelated to the processing of the raw data. There is also no consistent folder in the repo for where any data goes.

<img width="514" height="336" alt="image" src="https://github.com/user-attachments/assets/df98b8f8-bbe9-45ca-91a6-0a76a93b568f" />

**How to fix it**

The pipeline should be trimmed and streamlined. In theory this pipeline should create **1 parquet** for faculty and **1 parquet** for students. 

Intermediate parquet files do not need to be saved and when preforming data analysis most aggregation can be done on the fly with **data frames** and worked with inside a notebook removing the need to save more parquet files for later. 

## Repository Structure

The scope of what we are doing on this repo is pretty simple, we get data and we do stuff with it. I believe the repo structure should reflect that simplicity. Currently we have all of this:

<img width="240" height="470" alt="image" src="https://github.com/user-attachments/assets/2086f7ac-2e98-4025-927d-efe8afeef913" /><img width="247" height="243" alt="image" src="https://github.com/user-attachments/assets/a14292f9-ff77-4d71-ae82-61b1a36ed28b" />

Data is currently (10/26/26) being written to more than 3 different places. There is also no clear documentation of where everything should go and the wiki is almost constantly weeks out of date. 

I propose a simple structure

```
CSC4693
├── DATA/ 
|   This folder would contain all the raw data, processed data, and visuals if you like
|
├── DATA_PIPELINE/ 
|   This folder would contain the entire data pipeline feeding and taking from the data folder
|
├── RESEARCH&ANALYSIS/ 
|    This folder can have all the notebook where we 
|    analyze, research, and audit the data. 
|    If there is an auditing issue go back to the data_pipeline and fix it :)
|
├── PROJECT
|    This folder would contain anything related to our final product :)
```

Note: We should not be scared of deleting old work, we have version control so everything is still accessible after it is deleted. 


## Documentation

A lot of this wiki isn't being utilized :( 

We were missing minutes for about a month, there is still no documentation of the current Student data. The homepage is out of date, a lot of pages are old or no longer relevant.

**How to fix it**

For this one, I recommend some form of enforcement through perhaps a project manager or just agreeing that we will follow a policy of updating documentation after each sprint before the Tuesday stand ups.


