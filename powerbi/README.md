# UC04 · Museum Visitor Experience Analysis

Calibo AI Academy | Manthan Hackathon 2.0 · DIET Path-1
Dhanekula Institute of Engineering and Technology · [Repository](https://github.com/SaiSuryaHemanth2007/UC04-Museum-Visitor-Analysis)

## Open the report

1. Keep the PBIP, .Report and .SemanticModel folders together. Open [Museum_Visitor_Dashboard.pbip](Museum_Visitor_Dashboard.pbip) in Power BI Desktop with Power BI Project and PBIR support.
2. Place the privately shared validated CSV at `data/processed/UC04_Museum_Visitor_Experience_Final_600k.csv` in your checkout. Under Home → Transform data → Edit parameters, set CsvPath to its full path. The portable project uses C:\Data as a placeholder.
3. Apply changes and refresh. If the canvas starts empty, check CsvPath and refresh again. Keep imported data, local settings and PBIX exports private. A refreshed import-mode PBIX can contain records.
4. In Desktop, Ctrl+click header buttons or use the page tabs. Reset filters clears the five slicers. Click a selected chart mark again to clear a highlight. Hover bars for supporting measures. Scroll the performance matrix to see all museums on smaller screens.

## Executive overview

Choose a museum, month, ticket category, channel or day type. The selection follows you across the report. The leading museum, busiest month and feedback coverage recalculate with the selection. Monthly totals are unadjusted for month length.

![Executive overview](screenshots/01_Executive_Overview.png)

## Visitor and museum performance

Compare museum medians and rating counts. Wait shading changes at 15 and 18 minutes for visual comparison. These are display thresholds, not service targets. Darker heatmap cells indicate busier weekday and hour combinations.

![Museum performance](screenshots/02_Museum_Performance.png)

## Visitor satisfaction and insights

Wait bins include the lower bound and exclude the upper bound. The ratings chart includes all valid responses. The table requires both a rating and a wait. Small n flags fewer than 30 pairs, a review convention. Narrative findings refer to the full year even when filters change.

![Visitor satisfaction](screenshots/03_Visitor_Satisfaction.png)

## Reconciliation

The [visualization notebook](../notebooks/05_visualization.ipynb) and [findings report](../outputs/reports/UC04_Findings_Report.pdf) provide the available final analysis. No integrated notebook was present in the local final folder. The upstream figures of 600,000 rows and 7,200 removals reconcile arithmetically. The processed CSV alone cannot establish the original duplicate count.

| Measure | Definition | 2025 check |
|---|---|---:|
| Admissions | Cleaned admission rows, including repeat visits | 592,800 |
| Museums | Distinct names | 8 |
| Median wait | Median of 573,131 nonblank waits | 15.8 min |
| Median dwell | Median of 581,426 nonblank durations | 124.8 min |
| Average rating | Mean of 181,657 ratings | 3.96 / 5 |
| Response rate | Ratings divided by admissions | 30.64% |
| Pairs | Rows with both rating and wait | 175,660 |

Ten one-star responses include nine usable waits. Two-star and five-star median waits were 21.4 and 13.1 minutes. Voluntary feedback may be unrepresentative. These comparisons cannot establish causality.

[Measures.dax](Measures.dax) mirrors the model expressions. The embedded theme is also available as [theme.json](theme.json). Report captures come from Desktop before final row-spacing and reset-action adjustments. Desktop checks covered the three tabs, conditional formatting, KPI totals and synchronized City Art Pavilion selection (41,473 admissions). Verify Ctrl+click actions and remaining slicer combinations in the target Desktop version.

## Team and review workflow

Vamsi explored the data. Vyshnavi cleaned it. Sameena transformed it. Mahitha Chandu handled SQL and analysis. Hemanth led visualization, reporting, integration and quality assurance.

Track tasks in GitHub issues, work on feature branches and submit pull requests to main. Hand over datasets privately with the agreed schema and record counts. The team lead checks notebook outputs, report totals, screenshots and data exclusions before approval. This report uses feature/powerbi-dashboard.
