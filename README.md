# Saudi POS Insights

**Saudi Arabia’s weekly point-of-sale activity · 29 June 2025 – 22 March 2026**

| National POS value | National transactions | Riyadh + Jeddah share |
| ---: | ---: | ---: |
| **SAR 547.51B** | **8.98B** | **48.24%** |

[Dashboard preview](#dashboard-preview) · [Power BI file (.pbix)](DS620_POS_Project.pbix) · [Project report (PDF)](DS620%20Project%20Mansour%20Alzughaibi%20and%20ABDULRAHMAN%20ALMOUFTI.pdf) · [Presentation (.pptx)](DS620_POS_Presentation.pptx) · [Source data (.xlsx)](DS620_POS_Source.xlsx)

## Dashboard preview

[Overview](#overview) · [Cities](#cities) · [Sectors](#sectors)

These previews cover all 39 observed weeks. Select an image to enlarge it, or open the [Power BI file](DS620_POS_Project.pbix) in Power BI Desktop to use the filters.

### Overview

Weekly national POS value and transaction trends, with a comparison across cities.

[![Power BI Overview with national KPIs and weekly trends](Dashboard_Screenshots/01_Overview.png)](Dashboard_Screenshots/01_Overview.png)

### Cities

City rankings and weekly trends show where POS activity was concentrated.

[![Power BI Cities with city rankings and value-volume comparison](Dashboard_Screenshots/02_Cities.png)](Dashboard_Screenshots/02_Cities.png)

### Sectors

Compare transaction value and volume across 19 main sector categories.

[![Power BI Sectors with sector rankings, trends and matrix](Dashboard_Screenshots/03_Sectors.png)](Dashboard_Screenshots/03_Sectors.png)

## DS620 - Data Visualization

**Mansour Alzughaibi (G240001633) and Abdulrahman Almoufti (G250000670)**  
College of Computing and Informatics, Prince Musaid Bin Abdulrahman University  
Semester 1 - 2026/2027 | CRN 11656

## Project purpose

We use Saudi point-of-sale (POS) statistics to explain national weekly activity, geographic concentration, and differences between economic sectors. Our question is: **How did POS activity vary over time, where was it concentrated, and did value and transaction count identify the same priorities?** The intended audience is economic analysts, retail planners, and public-sector decision-makers.

Our analysis covers **39 observed weeks, 29 June 2025 to 22 March 2026**. It describes a fixed historical snapshot, not a complete calendar year or current national spending. POS activity is not all consumer spending.

## Files and organization

The submitted Power BI dashboard is `DS620_POS_Project.pbix`. This submission package contains:

| File | Purpose |
| --- | --- |
| `DS620_POS_Project.pbix` | Saved Power BI dashboard with the Overview, Cities, and Sectors pages |
| `Powerbi Project/` | Editable Power BI project, report definitions, semantic model, read-only DAX queries, and a copy of the source workbook |
| `Powerbi Project/START_HERE.md` | Guide to the editable project structure, source reconnection, and included queries |
| `DS620 Project Mansour Alzughaibi and ABDULRAHMAN ALMOUFTI.pdf` | Academic report, including the institutional cover, figures, results, references, and team contributions |
| `DS620_POS_Presentation.pptx` | Eight-slide presentation with final dashboard figures and speaker notes |
| `DS620_POS_Source.xlsx` | Fixed source workbook: worksheet `POS_Raw`, Excel table `POS_Data` |
| `README.md` | Project purpose, file organization, operating instructions, and benchmark results |
| `PowerBI_Model_Notes.md` | Data preparation, relationships, DAX definitions, and interpretation rules |
| `Dashboard_Screenshots/01_Overview.png` | Full-period Overview page |
| `Dashboard_Screenshots/02_Cities.png` | Full-period Cities page |
| `Dashboard_Screenshots/03_Sectors.png` | Full-period Sectors page |

The three screenshot files are the same images embedded in the report and presentation. They show all slicers set to **All**. Open the packaged PBIX to view the dashboard; the `Powerbi Project/` folder provides its editable report and model sources.

## Opening and reproducing the dashboard

1. Extract the ZIP to a local folder on Windows. Open **DS620_POS_Project.pbix** in Microsoft Power BI Desktop. The report uses imported data, so you can inspect the saved report before refreshing.
2. The data source is controlled by `POS_Source_File`. To reconnect the workbook on another computer, open **Transform data**, then **Home > Manage Parameters**, and set this parameter to the full local path of `DS620_POS_Source.xlsx`.
3. Select **Close & Apply**, then **Refresh** to load the fixed workbook snapshot. The source table name is `POS_Data`; the national, city, and sector queries share that source.
4. Use **Overview**, **Cities**, and **Sectors** to navigate the report. In Desktop editing mode, button actions may require **Ctrl+click**.

The Power BI workflow uses the supplied workbook as its data source. A PDF reader and a PowerPoint-compatible viewer open the companion files.

To check the slicers after refresh, select **December 2025** in **Month (week-start)** and **Riyadh** on the Cities page. The workbook benchmarks are **SAR 55.844565 billion** nationally, **SAR 19.302502 billion** for Riyadh, and **34.56%** for Riyadh’s national value share. Values on the cards may be rounded. Select **Clear slicers** on Cities and confirm that the all-period totals return and the Month slicer clears on the other pages.

## Reading and navigating the pages

**Overview - What is happening nationally?** National KPIs, weekly value and transaction trends, a city-value comparison, and an explanatory insight establish the context. The latest week-on-week card refers to the latest observed week in the selected dates, not today's week.

**Cities - Where is POS activity concentrated?** City ranking, a weekly trend, a value-volume scatter plot, and four KPI cards support geographic comparison. With City set to All, titles and subtitles identify **All city categories (61)**. The unfiltered national-value share rounds to **100.00%** because all city categories are included. Selecting a city changes the city-level scope; the share denominator remains the official national series for the same dates.

**Sectors - Which economic activities drive POS spending?** A ranking, weekly trend, scatter plot, matrix, and insight compare **19 main categories**. The trend is labeled as the selected main-sector sum, not the national series. The insight excludes Others from the *named-sector leader* ranking, while totals retain whatever categories the filters include.

The **Month (week-start)** slicers share the date-selection group across pages. The City and Sector selectors belong to their respective analytical pages. **Clear slicers** clears slicers on the current page, including its synchronized Month selection; it is not a reset of Filters-pane settings or every chart-selection state. A selection on a chart can be cleared by deselecting that mark or clicking a blank area of the chart. Tooltips provide values for individual marks.

## Full-period numerical benchmarks

These figures are calculated from our fixed workbook with no date or category restrictions.

| Metric | Result |
| --- | ---: |
| Original records / fields | 14,168 / 5 |
| Observed weeks | 39 |
| Blank source cells / exact duplicate records | 0 / 0 |
| National POS value | SAR 547.514908 billion |
| National transactions | 8.980716 billion |
| National average ticket | SAR 60.97 |
| Peak weekly value | SAR 17.016822 billion; 28 December 2025 |
| Peak weekly count | 256.151 million; 1 February 2026 |
| Latest observed week value change | -12.3275%; 22 March 2026 |
| Riyadh national-value share | 34.39% |
| Riyadh + Jeddah national-value share | 48.24% |
| Main-sector POS value | SAR 546.574143 billion |

Shares are calculated from unrounded values, so rounded component shares may not sum to the rounded combined share. Displayed values use different precision according to the visual: for example, national transactions appear as 8.98 billion in Overview and all-city transactions as 8.981 billion in Cities. Both source series have their own small reconciliation differences; these are documented in the model notes.

## Data source, attribution, and terms

- **Publisher:** Saudi Central Bank (SAMA), *Weekly point of sale transactions*: https://sama.gov.sa/en-US/Statistics/Indices/pages/pos.aspx
- **Dataset host:** KAPSARC Data Portal, *Detailed point of sale transactions by sector and city*: https://data.kapsarc.org/explore/dataset/detailed-point-of-sale-transactions-by-sector-and-city/
- **Portal metadata:** Public Domain license label; SAMA attribution; modification date 3 September 2026. The source-copyright link is https://www.sama.gov.sa/en-us/pages/privacypolicy.aspx. The portal's modification date is not the observation period.

The supplied workbook is the reproducible input. A future portal download can contain revisions or additional observations and therefore represents a different analytical snapshot.

Workbook SHA-256: `ce4756054356d6bd84649c3dd832108ff42ff93ed4c2cee47c27e0320339f75a`

## Scope and contributions

We keep national, city, and main-sector aggregates separate. There is no city-by-sector cross-tabulation; city totals are not population-adjusted. Monthly columns group whole weeks by their starting dates. June 2025 and March 2026 are partial, and these are not exact calendar-month spending totals. We retain residual categories and source reconciliation differences instead of forcing all totals to agree.

Abdulrahman Almoufti prepared the data, developed the Power BI dashboard, and performed the analysis. Mansour Alzughaibi wrote the report and prepared the presentation. We acknowledge SAMA and KAPSARC, the academic sources in the report, and AI-assisted support for selected DAX expressions, documentation editing, and presentation preparation.
