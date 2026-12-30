# Wastewater Base Spending and Operational Outcomes in England

A reproducible analysis and Power BI dashboard covering England's nine water and sewerage companies, 2017-18 to 2024-25.

**Author:** Dinka Christabel Samuel
**Course:** MSc Data Science, University of the West of England, Bristol

## Overview

This project examines whether wastewater network-plus base expenditure is associated with three outcomes:

- internal sewer flooding
- sewer collapses
- pollution incidents

It has two parts: a Python notebook that runs the analysis from the raw Ofwat files, and a five-page Power BI dashboard that presents the results to non-specialists.

> **Main finding:** no clear association was found between base spending and any of the three outcomes. This does not show that spending makes no difference. With only nine companies, smaller links could not be reliably detected.

## Research questions

| ID | Question |
|---|---|
| RQ1 | How do base spending and the outcomes vary across companies and years? |
| RQ2 | Is spending associated with each outcome, after allowing for company differences and shared yearly conditions? |
| RQ3 | How sensitive are the results to scaling, timing and influential companies? |
| RQ4 | How effectively can a dashboard communicate the results and their limits to non-specialists? |

## Key results

### RQ1: Trends (average across the nine companies)

| Measure | 2017-18 | 2024-25 | Pattern |
|---|---:|---:|---|
| Base spending per property (GBP, 2022-23 prices) | 135.71 | 172.10 | Rose at all 9 companies |
| Internal sewer flooding (per 10,000 connections) | 2.76 | 1.67 | Fell at 7 of 9 |
| Sewer collapses (per 1,000 km of sewer) | 11.89 | 6.58 | Fell at 7 of 9 |
| Pollution incidents (per 10,000 km of sewer) | 33.52 | 53.39 | Rose at 7 of 9 |

![Trends by company](Figures/rq1%20company%20trends.png)

### RQ2: Difference in each outcome linked with 10% more spending per property

| Outcome | Estimate | 95% range | Bootstrap p-value | Smallest detectable link |
|---|---:|---:|---:|---:|
| Internal sewer flooding | +0.06 | -0.29 to +0.41 | 0.68 | 0.49 |
| Sewer collapses | -0.22 | -1.57 to +1.14 | 0.72 | 1.88 |
| Pollution incidents | +0.84 | -4.97 to +6.66 | 0.78 | 8.06 |

### RQ3: Sensitivity checks

No alternative scaling, timing or company omission changed the conclusion. For pollution and the previous year's spending, the bootstrap p-value was 0.018 but the 95% range included zero. The two methods disagreed, so this is not reported as a finding.

### RQ4: Dashboard evaluation

Three non-specialists tested the dashboard. Their System Usability Scale scores ranged from 72.5 to 82.5 out of 100, but only 6 of 18 task attempts were answered fully. Clearer navigation, bolder text and earlier definitions remain to be done.

## Data

All analysis data are published by Ofwat and contain no personal information.

| File | Used for |
|---|---|
| `PR24CA06-WW1-FD.xlsx` | Base expenditure, connected properties and sewer length |
| `Historical-performance-trends-for-PR24-V6.0.xlsx` | Flooding, collapses and pollution incidents |

The final dataset has 72 rows (9 companies x 8 years) and 18 columns, with no missing values. The other files in `Data/raw/` are kept for reference only.

## Method

1. **Prepare:** extract the Ofwat data, join it into one company-year table and run quality checks.
2. **Scale:** divide spending by connected properties so companies can be compared fairly.
3. **Model:** fit a two-way fixed-effects regression for each outcome, using log spending per property with company and year effects.
4. **Measure uncertainty:** use CR3 (leave-one-company-out) standard errors and a wild cluster bootstrap with all 512 sign patterns.
5. **Test sensitivity:** repeat the analysis with different scaling and timing, and with each company left out.
6. **Export:** save tables for the dashboard and SHA-256 fingerprints of the outputs.

An association is called "clear" only if the 95% range excludes zero **and** the bootstrap p-value is below 0.05.

## Repository structure

```text
├── Dashboard/
│   ├── dashboard tables/                          Tables shown in the dashboard
│   ├── wastewater dashboard- main artefact.pbix   Power BI dashboard
│   └── wastewater dashboard.pdf                   PDF copy
├── Data/
│   ├── raw/                                       Original Ofwat files (never edited)
│   └── cleaned outputs/                           Final dataset, checks and results
├── Decision log/                                  Key project decisions
├── Documents/                                     Research design, requirements, UML and evaluation
├── Figures/                                       Trend chart, UML diagrams and dashboard images
├── Notebook/
│   ├── Reproducible analysis.ipynb                Full analysis
│   └── uml scripts/                               Source code for the UML diagrams
├── Requirements.txt                               Python packages
└── README.md
```

## How to run the analysis

You need Python 3.13. From the project folder, run:

```bash
pip install -r Requirements.txt
jupyter lab
```

The first command installs the required packages. The second opens JupyterLab in your browser.

1. Open `Notebook/Reproducible analysis.ipynb`.
2. Choose **Kernel > Restart Kernel and Run All Cells**.
3. Run it a second time. Check C10 confirms that both runs gave identical outputs.

The notebook saves new results in an `outputs/` folder, which it creates in the project folder. Copies of the original results are in `Data/cleaned outputs/`, `Dashboard/dashboard tables/` and `Figures/`.

**Notes**

- On Linux, rename `Data` to `data` first, because the notebook looks for `data/raw`.
- Bootstrap p-values may differ by about 0.002 between computers. This did not change any conclusion when tested.

## How to open the dashboard

1. Install Power BI Desktop (Windows only).
2. Open `Dashboard/wastewater dashboard- main artefact.pbix`.
3. Hold **Ctrl** and click a page button, or use the page tabs.
4. To refresh the data, choose **Transform data > Data source settings > Change source** and select the files in `Dashboard/dashboard tables/`.

To view it without Power BI, open `Dashboard/wastewater dashboard.pdf`.

## Limitations

- The results are associations, not evidence of cause.
- Nine companies over eight years can only reveal large links.
- Base spending includes sewage treatment, while the outcomes concern the network.
- Companies may spend more because performance is poor, which could hide a benefit.
- Pollution is recorded by calendar year; the other measures use financial years.
- Severn Trent's figures include Hafren Dyfrdwy in Wales.
- Local rainfall was not included.

## Ethics

Evaluation participants are reported only as A, B or C. Consent forms, session notes and transcripts are not included in this repository.

## Use of AI tools

Claude was used for guidance on repository setup, debugging, documentation (including this README), report structure and language editing. BairesDev AI Colors suggested a starting colour palette. Notion AI was used to record, transcribe and summarise participant sessions, and to manage the project timeline.

## Licence

No licence has been chosen yet. Ofwat data remain subject to Ofwat's own terms.
