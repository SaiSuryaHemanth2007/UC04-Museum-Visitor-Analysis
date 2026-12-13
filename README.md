<div align="center">

# 🏛️ Museum Visitor Intelligence
### UC04 — Museum Visitor Experience Analysis

**Calibo AI Academy | Manthan Hackathon 2.0 – DIET Path-1**  
Dhanekula Institute of Engineering and Technology

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

![Team](https://img.shields.io/badge/Team-5_members-142B3A)
![Records](https://img.shields.io/badge/Records-600%2C000-147D80)
![Tasks](https://img.shields.io/badge/Team_tasks-5%2F5_closed-147D80)

**Explore · Transform · Analyze · Visualize · Collaborate**

[Overview](#project-overview) · [Results](#key-results) · [Team workflow](#github-team-workflow) · [Dashboard](#power-bi-dashboard) · [Setup](#getting-started)

</div>

---

## Project Overview

A collaborative analytics project examining recorded museum admissions, visitor demand, queue waiting times, visit duration and satisfaction across eight museums during 2025. The project follows the official 14-step assessment framework, combining Python, Pandas, NumPy, Matplotlib, Seaborn, SQLite and Jupyter with GitHub-based project management.

### Objectives

- Remove exact duplicates and standardize inconsistent categories.
- Convert data types, screen invalid measurements and derive time features.
- Compare museum performance and visitor demand using reproducible analysis.
- Explore the observed relationship between waiting time and visitor ratings.
- Communicate findings through charts, a concise report and business intelligence reporting.

## Key Results

Reference results from the integrated analysis:

| Indicator | Value |
|---|---:|
| Original records | 600,000 |
| Exact duplicates removed | 7,200 |
| Cleaned admissions | 592,800 |
| Retention | 98.80% |
| Museums | 8 |
| Usable wait measurements | 573,131 |
| Usable dwell measurements | 581,426 |
| Valid rating responses | 181,657 |
| Median wait | 15.8 min |
| Median dwell | 124.8 min |
| Mean rating | 3.96 / 5 |
| Rating response rate | 30.64% |

Admissions are recorded visits, not necessarily unique individuals.

## Analytical Pipeline

```mermaid
flowchart TD
 A["Raw CSV: 600,000 records"] --> B["Explore and inspect"]
 B --> C["Remove duplicates and standardize categories"]
 C --> D["Convert types and screen invalid ranges"]
 D --> E["Derive time features"]
 E --> F["Validated analytical dataset"]
 F --> G["SQLite practice: 50,000-row sample"]
 F --> H["Full-data museum summaries"]
 G --> I["Charts and interpretation"]
 H --> I
 I --> J["Integrated notebook and findings report"]
 F --> K["Power BI reporting"]
 style A fill:#142B3A,color:#fff
 style F fill:#147D80,color:#fff
 style J fill:#147D80,color:#fff
 style K fill:#D5AD65,color:#142B3A
```

## Team Contributions

| Member | Responsibility | Official assessment steps | Notebook |
|---|---|---|---|
| Vamsi | Data exploration | 1–4: setup, imports, load, inspect | [01](notebooks/01_data_exploration.ipynb) |
| Vyshnavi | Data cleaning | 5–6: duplicates, categories | [02](notebooks/02_data_cleaning.ipynb) |
| Sameena | Data transformation | 7–9: types, ranges, time features | [03](notebooks/03_data_transformation.ipynb) |
| Mahitha Chandu | SQL and analysis | 10–11: SQL sample, full summaries | [04](notebooks/04_sql_analysis.ipynb) |
| Hemanth | Team lead, visualization, reporting and integration | 12–14: charts, findings, submission | [05](notebooks/05_visualization.ipynb) |

## GitHub Team Workflow

The team lead organized the assessment into five work packages with individual feature branches and GitHub issues. All five task issues are closed. Individual notebooks preserve the original contributions; integration is managed separately.

```mermaid
flowchart TD
 A["Team lead: plan and allocate tasks"] --> B["GitHub Issues #1–#5"]
 B --> C["Individual feature branches"]
 C --> D["Develop and validate assigned notebook"]
 D --> E["Commit and push"]
 E --> F["Open pull request"]
 F --> G{"Team-lead review"}
 G -->|Corrections needed| D
 G -->|Approved| H["Merge into main"]
 H --> I["Close linked issue"]
 I --> J["Integrate final notebook"]
 J --> K["End-to-end quality assurance"]
 K --> L["Submission and dashboard"]
 style A fill:#142B3A,color:#fff
 style H fill:#147D80,color:#fff
 style L fill:#147D80,color:#fff
```

### Branch and task management

| Member | Feature branch | Task |
|---|---|---|
| Vamsi | `feature/data-exploration` | [#1](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues/1) |
| Vyshnavi | `feature/data-cleaning` | [#2](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues/2) |
| Sameena | `feature/data-transformation` | [#3](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues/3) |
| Mahitha Chandu | `feature/sql-analysis` | [#4](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues/4) |
| Hemanth | `feature/visualization-report` | [#5](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues/5) |

### Dataset handover workflow

```mermaid
flowchart LR
 A["Vamsi: raw data exploration"] --> B["Vyshnavi: cleaned data"]
 B --> C["Sameena: transformed data"]
 C --> D["Mahitha Chandu: SQL and summaries"]
 C --> E["Hemanth: charts and reporting"]
 D --> E
 E --> F["Final integration"]
```

The intended handover is private and local: cleaned CSV from Member 2, validated transformed data from Member 3, analytical summaries from Member 4, and charts and report from Member 5. Pickle was an allowed intermediate format for trusted team files; CSV supports Power BI interoperability.

### Management practices and lessons learned

- Track scope and progress through issues, feature branches, commits and pull requests.
- Review changes before merging; use `Closes #n` where appropriate.
- Keep raw and processed data outside version control.
- Validate dataset schema, ranges and usable measurement counts before downstream analysis.
- Use portable project-relative paths and consistent notebook placement.
- Confirm dataset handovers explicitly; the final integration addresses earlier handover and input-validation gaps.
- Preserve individual contributions while correcting analytical errors in the integrated version.

[Issues](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/issues) · [Pull requests](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/pulls) · [Commit history](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis/commits/main/)

## Analytical Visualizations

### Admissions by museum
![Admissions by museum](outputs/charts/01_admissions_by_museum.png)

### Monthly admissions
![Monthly admissions](outputs/charts/02_monthly_admissions.png)

### Waiting time distribution
![Waiting time distribution](outputs/charts/03_waiting_time_distribution.png)

### Waiting time and satisfaction
![Waiting time vs rating](outputs/charts/04_waiting_time_vs_rating.png)

### Museum performance
![Museum performance](outputs/charts/05_museum_performance.png)

### Peak visiting hours
![Peak visiting hours](outputs/charts/06_peak_visiting_hours.png)

## Findings and Limitations

1. Riverside Science Museum recorded 112,484 admissions versus 41,473 at City Art Pavilion in 2025.
2. Monthly and hourly admission patterns highlight demand variation relevant to operational planning.
3. Median wait was 21.4 minutes for rating 2 versus 13.1 minutes for rating 5 among eligible responses; this is an association, not evidence of causation.

**Limitations:** Only 30.64% of cleaned admissions have valid ratings, and the observational dataset covers one calendar year.

**Next steps:** Investigate staffing and ticketing arrangements during high-demand periods; investigate feedback response patterns across visitor groups and museums.

## Power BI Dashboard

**Status: In development.** The planned light-mode report includes executive KPIs, museum performance, visitor satisfaction, interactive slicers and demand heatmaps. See [Power BI documentation](powerbi/). Native dashboard completion and screenshots are pending confirmation.

## Repository Structure

```text
UC04-Museum-Visitor-Analysis/
├── data/
│   ├── raw/                  # Local only
│   └── processed/            # Local only
├── notebooks/                # Individual contributions
├── outputs/
│   ├── charts/
│   └── reports/
├── final/                    # Integrated submission destination
├── powerbi/                  # BI report and documentation
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

Prerequisites: Python 3.10+, Git, VS Code with Python and Jupyter extensions, and the authorized assessment dataset.

```powershell
git clone https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis.git
cd UC04-Museum-Visitor-Analysis
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
code .
```

Place the original CSV at `data/raw/UC04_Museum_Visitor_Experience_Unclean_600k.csv`. Select the virtual environment kernel. Open the integrated notebook in `final/` once available, restart the kernel and run all cells.

## Data Quality and Governance

The pipeline preserves original data, removes exact copies, validates category mappings, screens invalid measurements without discarding entire admissions, and checks analytical denominators. Raw and processed datasets must remain local and be shared only with authorized team members. Dataset distribution is subject to the assessment provider's permissions.

## Deliverables

| Deliverable | Location |
|---|---|
| Individual notebooks | [notebooks/](notebooks/) |
| Analytical charts | [outputs/charts/](outputs/charts/) |
| Findings reports | [outputs/reports/](outputs/reports/) |
| Integrated submission | [final/](final/) |
| Dashboard documentation | [powerbi/](powerbi/) |

## Acknowledgements

Calibo AI Academy and Dhanekula Institute of Engineering and Technology for the assessment framework and collaborative learning opportunity.

---

<div align="center">

**UC04 Project Team · Manthan Hackathon 2.0**  
[GitHub Repository](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis)

</div>
