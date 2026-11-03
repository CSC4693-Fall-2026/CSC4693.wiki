# CSC 4693 (Fall 2026): Faculty vs. Graduate Compensation

> **Hook:** *"DID YOUR PROFESSORS TEACH YOU TO OUT-EARN THEM?"*  
> **Title:** **An Investigation into the Income Disparities Between New-Grads and Faculty**

Welcome to the central hub for the CSC 4693 capstone project. Our goal is to analyze and compare faculty compensation against post-graduation student earnings across academic departments in California public universities (UC and CSU systems).

---

## Quick Links

* **Wiki & Policies:** [[How to Use the Wiki|Using-Wiki]] | [[AI Policy|AI-Policy]] | [[Meeting Minutes|Meeting-Minutes]]
* **Project Deliverables:** [Living Project Outline (SharePoint)](https://cpslo-my.sharepoint.com/:w:/g/personal/rbaweja_calpoly_edu/IQAs57NSzPAiSridoCDHpF6UAfZFq6WHwLPHHkIT3_tG0N4?e=sH9bFZ)
* **Design & Roadmap:** [[Project Roadmap & Research Questions|Project-Roadmap]] | [[Data Journalism & Viz Research|Report-and-Viz-Research]]

---

## Get the Data and Run the Pipeline

This is the data workflow:

1. Download the data.zip folder from [CSC 4693 Google Drive Folder](https://drive.google.com/drive/folders/1JIC3yfQ-2-siGTgWW8LAvi-2jwqDDESW?usp=drive_link)** *(Request access if needed)*
2. Extract the bundles into the repository root so their contents populate data/raw/.
3. Install the project dependencies from `requirements.txt`
4. Open each USE_THIS_*.ipynb notebook and choose Run All

Run these three notebooks:

* `USE_THIS_UC_Pipeline.ipynb`

* `USE_THIS_CSU_Pipeline.ipynb`

* `USE_THIS_Student_pipeline.ipynb`


The notebooks create the processed datasets in data/processed/. Do not use old Drive copies of cleaned or intermediate datasets for analysis; regenerate the processed files from raw data when possible.


---

### Condensed Google Drive Map

To see the full structure: [[Full Data Dictionary & Drive Documentation|Data-Dictionary]].

```text
CSC4693 (Google Drive Root)
├── data.zip        <--- Download this and run the pipeline 
├── Processed Data/
├── Faculty Data/
├── Student Data/
└── Raw data files/
    └── all_csu_scraped_data_combined.parquet
```

---

## Repository Structure

```text
CSC4693/
├── data/
│   ├── raw/                 ← Downloaded source data
│   └── processed/           ← Generated pipeline outputs
│
├── data-pipline/
│   ├── USE_THIS_UC_Pipeline.ipynb
│   ├── USE_THIS_CSU_Pipeline.ipynb
│   └── USE_THIS_Student_pipeline.ipynb
│
├── Faculty/
├── Models/
├── viz/
│   ├── scripts/
│   └── output/
│
└── past-work/
```

