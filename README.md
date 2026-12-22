# US COVID-19 Cases and Deaths Dashboard

An interactive Excel dashboard that tracks US COVID-19 cases and deaths by week, region, and state, with a month slicer that filters every view.

## Problem

To understand a pandemic, you need to see how it moves across time and geography. This project asks how cases and deaths changed week by week, which regions and states were hit hardest, and how those patterns shift by month.

## Approach

- **Data:** 709,618 county-level daily records from January 21 to August 31, 2020, with cases, new cases, deaths, new deaths, county, state, region, and division. Provided with the course starter workbook (original publisher not documented in the file)
- **Preparation:** data stored as an Excel table, dates grouped by week and by month, 16 PivotTables built from the table on hidden helper sheets
- **Visuals:** KPI cards for total cases and deaths, weekly new cases and deaths with running-total lines, cases and deaths by region, filled maps by state, and state tables by region with weekly sparklines
- **Interactivity:** a month slicer connected to all PivotTables, and a title that reads the date range from the data (`TEXT`, `MIN`, `MAX`)

## Results

![Dashboard](results/dashboard.png)

| Metric | Value |
| --- | --- |
| Total reported cases | 6,007,977 |
| Total reported deaths | 183,010 |
| Peak week for new cases | July 14 to 20 (462,635) |
| Peak week for deaths | April 14 to 20 (15,404) |
| Region with most cases | South (2.76 million, 46% of total) |
| Region with most deaths | Northeast (71,424, 39% of total) |
| States with most cases | California, Texas, Florida |
| States with most deaths | New York, New Jersey, California |

Deaths and cases peaked at different times: deaths in the spring, new cases in July. The Northeast had 16% of cases but 39% of deaths, a gap that likely reflects, in part, how limited testing was early in the pandemic.

## Limitations

- Counts are as reported. Early case counts were undercounts because of limited testing, so comparing deaths to cases across regions is not like-for-like
- Totals only, with no population data, so states are compared by volume rather than per-capita rates
- One fixed period (January 21 to August 31, 2020) with no live data refresh
- The maps and slicer need desktop Excel 2019 or Microsoft 365, and GitHub cannot preview the workbook

**Next steps:** add per-capita rates using population data, extend the date range, and add division-level views.

## Run it

1. Download `US_COVID-19_Cases_and_Deaths.xlsx` from the [Releases page](https://github.com/savi3alwis/excel-covid-dashboard/releases/tag/v1.0). It is 42 MB, too large to store in the repo.
2. Open it in desktop Excel 2019 or Microsoft 365. Use the **Month** slicer on the Dashboard sheet to filter every chart and table. The data and PivotTable sheets are hidden (right-click a tab and choose Unhide to see them).

## Tech

Microsoft Excel: PivotTables, PivotCharts, slicers, filled map charts, sparklines, tables, and formulas

---

Coursework project. For educational purposes only.
