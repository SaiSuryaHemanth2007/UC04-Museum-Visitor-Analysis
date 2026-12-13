# Museum Visitor Intelligence | Power BI

**Status: Draft — awaiting final team findings.**

This optional portfolio report will use the validated cleaned dataset exported from the final UC04 notebook. No preliminary figures are presented as verified results.

## Planned report pages
1. Executive overview: admissions, median wait, median dwell, average rating and rating response count.
2. Visitor analytics: monthly admissions, peak hours, weekday/weekend comparisons.
3. Museum performance: admissions, median wait and dwell by museum.
4. Visitor satisfaction: rating distribution, response rate and wait versus rating (association, not causation).

## Build in Power BI Desktop
- Export the final cleaned dataset locally as `data/processed/museum_clean_final.csv` (proposed filename).
- Import the CSV and confirm column types and missing values. Do not replace missing ratings with zero.
- Import `theme.json` using View > Themes > Browse for themes.
- Build measures and visuals; reconcile totals, medians and rating denominators with the final notebook.
- Save as `powerbi/Museum_Analytics.pbix` and export previews into `screenshots/`.
- Only commit the PBIX if dataset-sharing permission and file size allow it; imported records may be embedded. Do not commit raw or cleaned datasets.

## Findings
Pending team completion and validation. Record each finding with its measure, comparison, period and usable count. Include limitations and next steps.

## Release checklist
- [ ] Final notebook validated
- [ ] Power BI measures reconciled
- [ ] Findings updated
- [ ] Report saved and screenshots exported
- [ ] Data-sharing permission checked
