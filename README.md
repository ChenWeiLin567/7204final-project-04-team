# Macao Visitor Arrivals and Hotel Performance

**CISC7204 Data Science and Data Visualization · Class G · Team 04**  
**Live portfolio:** https://chenweilin567.github.io/7204final-project-04-team/  
**Repository:** https://github.com/ChenWeiLin567/7204final-project-04-team

This repository contains the complete data-science portfolio for **Analyzing Visitor Arrivals and Hotel Performance in Macao: Interactive Visualization of Public Data**. It includes the analysis notebook, monthly data, T1–T4 result tables, F1–F6 figures, interactive HTML report, optimized final PDF/DOCX, planning documents, presentations, exact speaker notes, verification harness and team records.

## Headline result

The integrated panel covers **93 aligned months from January 2019 to September 2026**, **194.10 million cumulative arrivals** and **68.6% mean hotel occupancy**. Overnight visitor volume and hotel occupancy have **Pearson r = 0.960** and **Spearman rho = 0.942** across 93 months. These are descriptive and associational findings, not causal effects or forecasts.

## Open the project

- [Portfolio website](https://chenweilin567.github.io/7204final-project-04-team/)
- [Interactive HTML analysis](Team_04_Complete_Project_Report_2019-2026.html)
- [Technical demonstration video — 3 minutes 49 seconds](https://raw.githubusercontent.com/ChenWeiLin567/7204final-project-04-team/main/videos/technical-demo.mp4)
- [Final report — PDF](report/cisc7204-Class_G-Team_04-FinalReport.pdf)
- [Final report — editable Word](report/cisc7204-Class_G-Team_04-FinalReport.docx)
- [Analysis notebook](Team_04_Project_Final.ipynb)
- [Code manual](CODE_MANUAL.md)
- [Detailed verification and installation guide](PROJECT_README.md)

## Repository map

```text
├── index.html                              Portfolio home page
├── Team_04_Project_Final.ipynb             Analysis notebook
├── Team_04_Complete_Project_Report_2019-2026.html
├── CODE_MANUAL.md                          Code guide
├── PROJECT_README.md                       Installation and verification guide
├── SUBMISSION_CHECK.md                     Assignment checks
├── ARCHIVE_MANIFEST.md                     File inventory and SHA-256 values
├── checksums.sha256                        Repository checksums
├── requirements.txt                        Python dependencies
├── data/
│   ├── DATASET.md                          Dataset description and provenance
│   ├── data_dictionary.csv
│   └── processed/panel_months.csv          93-month coverage manifest
├── outputs/tables/                         T1–T4 reviewed result tables
├── figures/                                F1–F6 and figure guide
├── verification/                           Frozen-output verification harness
├── report/                                 Optimized final PDF and DOCX
├── planning/                               Proposal, work plans and meeting records
├── presentations/                          Progress deck, video deck and exact notes
├── team/                                   Group record and individual headshots
└── source-archive/                         Original supplied archives for traceability
```

## Verify the evidence

Use Python 3.9+ and install `requirements.txt`. From the repository root:

```bash
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux
pip install -r requirements.txt
python verification/verify_outputs.py --package .
```

The harness checks the panel, expected files and headline values with stated tolerances. If a check fails, inspect the output rather than editing expected values merely to make it pass. See [PROJECT_README.md](PROJECT_README.md) for the full reproduction workflow.

## Team and ownership

| Member | Student ID | Principal work and figure |
|---|---|---|
| Ke Guanyu | MC664433 | RQ definitions, T1–T4, statistical interpretation, presentation and F1 |
| Chen Weilin | MC664421 | Work plans, dependencies, coordination, submission and F3 provenance |
| Lin Yuqin | MC664982 | Source log, data dictionary, cleaning checks, development support and F2 |
| Ren Xuzhi | MC663557 | Pipeline, integrated panel, six figures, interactive views and F4 |
| Gu Yujie | MC664973 | Minutes, report, slides, script, rehearsal and F5 |
| Xu Jialiang | MC664925 | Cross-output QA, citations, verification protocol, archive and F6 |

Every analytical output has a named producer and a non-author reviewer. The six visual reviews in the final report apply effective-design, truthfulness, functionality, beauty and insight checks to each figure.

## Data and interpretation

The external data are public aggregate monthly tables published by the Statistics and Census Service of Macao SAR (DSEC): visitor arrivals and hotel occupancy. The 2026 series ends in September and is never treated as a complete year. The Individual Visit Scheme remains inside Mainland China and is not added as a separate market. Association is not causation.

## Data access and permitted use

- [DSEC Visitor Arrivals](https://www.dsec.gov.mo/en-US/Statistic?id=402) — official public aggregate monthly table.
- [DSEC Package Tours and Hotel Occupancy Rate](https://www.dsec.gov.mo/en-US/Statistic?id=403) — official public aggregate monthly table.
- Use is for academic analysis with source attribution. The project does not redistribute raw workbooks or any personal/restricted data. The processed coverage manifest and derived result tables are included for verification.
- No passwords, API keys, access tokens or private data files are required. See [PEER_REVIEW.md](PEER_REVIEW.md) for the responsible-sharing and peer-review record.

## Local preview (optional)

The website is static and requires no build step. For a local preview with Node.js:

```bash
npm run dev -- --host 127.0.0.1 --port 7100
```

Then open `http://localhost:7100/`. GitHub Pages serves the same `index.html` at the live portfolio URL above.
