# Saudi POS Insights

### DS620 - Data Visualization | Power BI

**This three-page Power BI report tracks Saudi point-of-sale (POS) activity nationwide and compares spending across cities and sectors.**

**Mansour Alzughaibi and Abdulrahman Almoufti**  
College of Computing and Informatics, Prince Musaid Bin Abdulrahman University  
Semester 1 - 2026/2027 | CRN 11656

[Power BI dashboard](DS620_POS_Project.pbix) · [PDF report](DS620%20Project%20Mansour%20Alzughaibi%20and%20Abdulrahman%20Almoufti.pdf) · [Presentation](DS620_POS_Presentation.pptx) · [Model notes](PowerBI_Model_Notes.md)

[![Saudi POS Insights national Overview dashboard](Dashboard_Screenshots/01_Overview.png)](Dashboard_Screenshots/01_Overview.png)

## Project at a glance

| Scope | Details |
| --- | --- |
| Observation period | 29 June 2025 - 22 March 2026 |
| Observed weeks | 39 |
| Source dataset | 14,168 records and five fields |
| Geographic scope | 60 named cities and the residual Others category |
| Sector scope | 19 main categories, including Others |
| Tool | Microsoft Power BI Desktop |
| Audience | Economic analysts, retail planners, and public-sector decision-makers |

We used a fixed historical snapshot to ask three questions. How did POS activity change over time? Where was it concentrated? Did transaction value and count point to the same priorities?

## Main findings

| Metric | Full-period result |
| --- | ---: |
| National POS value | SAR **547.514908 billion** |
| National transactions | **8.980716 billion** |
| Average ticket | SAR **60.97** |
| Riyadh's share of national POS value | **34.39%** |
| Riyadh + Jeddah share of national POS value | **48.24%** |
| Highest weekly POS value | SAR **17.016822 billion**, week starting **28 December 2025** |
| Highest weekly transaction count | **256.151 million**, week starting **1 February 2026** |
| Latest week-on-week change in value | **-12.3275%**, week starting **22 March 2026** |
| Main-sector POS value | SAR **546.574143 billion** |
| Blank source cells / exact duplicate records | **0 / 0** |

Among named sectors, **Food & Beverages** had the highest POS value and **Restaurants & Cafe** had the most transactions. The full-sector totals include the residual **Others** category. The [model notes](PowerBI_Model_Notes.md) document how the totals differ across aggregation levels.

We calculate shares from unrounded values, so adding rounded shares may give a slightly different total. Display precision also varies across pages. Overview shows **8.98 billion** national transactions, while Cities shows **8.981 billion** transactions across all city categories.

<a name="dashboard-preview"></a>

## Dashboard story

| Page | Question | Main views |
| --- | --- | --- |
| **Overview** | What is happening nationally? | National KPIs, weekly trends in value and volume, a city comparison, and a finding for the selected period |
| **Cities** | Where is POS activity concentrated? | City ranking, weekly trend, value-volume scatter, and city KPIs |
| **Sectors** | Which economic activities drive POS spending? | Main-sector ranking, weekly trend, value-volume scatter, and a matrix grouped by week-start month |

### Cities

[![Cities page with geographic concentration, KPIs, and value-volume comparison](Dashboard_Screenshots/02_Cities.png)](Dashboard_Screenshots/02_Cities.png)

### Sectors

[![Sectors page with sector comparisons, weekly trend, and month grouping](Dashboard_Screenshots/03_Sectors.png)](Dashboard_Screenshots/03_Sectors.png)

The report and presentation use these same screenshots. Each shows all 39 weeks with the slicers set to **All**. Open the [Power BI dashboard](DS620_POS_Project.pbix) in Power BI Desktop to explore the filters.

- On **Overview**, the week-on-week card uses the latest observed week in the selected dates.
- On **Cities**, the default view includes **All city categories (61)**, so the share of national POS value rounds to **100.00%**. The City slicer changes which cities contribute to the numerator. The denominator stays tied to the official national series for the same dates.
- On **Sectors**, the weekly trend sums the selected main sectors. The named-sector ranking excludes **Others**, while the totals include the categories selected in the filters.

The **Month (week-start)** slicer stays in sync across pages. The City and Sector slicers apply on their own pages. **Clear slicers** resets the slicers on the current page, including the shared month selection. Filters-pane settings and chart selections can be reset separately. To clear a chart selection, deselect its mark or click an empty area of the chart. Hover over a mark to see its values.

## Files and downloads

| Deliverable | File |
| --- | --- |
| Saved Power BI dashboard | [DS620_POS_Project.pbix](DS620_POS_Project.pbix) |
| Editable Power BI project | [Project guide](Powerbi%20Project/START_HERE.md) · [PBIP entry point](Powerbi%20Project/DS620_POS_Project.pbip) |
| Academic report | [PDF](DS620%20Project%20Mansour%20Alzughaibi%20and%20Abdulrahman%20Almoufti.pdf) · [Word](DS620%20Project%20Mansour%20Alzughaibi%20and%20Abdulrahman%20Almoufti.docx) |
| Eight-slide presentation with dashboard figures and speaker notes | [PowerPoint](DS620_POS_Presentation.pptx) |
| Fixed source dataset | [Excel workbook](DS620_POS_Source.xlsx) |
| Model and DAX documentation | [PowerBI_Model_Notes.md](PowerBI_Model_Notes.md) |
| Reproduction and operating guide | [Open the project](#open-the-project) |
| Source attribution and scope | [Sources, attribution, and contributions](#sources-attribution-and-contributions) |

## Open the project

1. Clone the repository or download the ZIP and extract it locally.
2. Open **DS620_POS_Project.pbix** in Microsoft Power BI Desktop on Windows. The report opens with the data already imported.
3. To refresh, open **Transform data > Home > Manage Parameters**. Set `POS_Source_File` to the full path of `DS620_POS_Source.xlsx`.
4. Select **Close & Apply**, then **Refresh**. The national, city, and sector queries all read the `POS_Data` table on the `POS_Raw` worksheet.

Open **Overview**, **Cities**, or **Sectors** using the report buttons. In Desktop editing mode, the buttons may require **Ctrl+click**.

After refreshing, select **December 2025** in **Month (week-start)** and **Riyadh** on Cities. Riyadh should total **SAR 19.302502 billion**, or **34.56%** of the national value of **SAR 55.844565 billion**. The cards may round those figures. Select **Clear slicers** on Cities to restore the full-period totals and clear the month selection across the report.

The editable Power BI project contains the report definitions, semantic model, read-only DAX queries, and a copy of the source workbook. Open [DS620_POS_Project.pbip](Powerbi%20Project/DS620_POS_Project.pbip) and follow the [project guide](Powerbi%20Project/START_HERE.md).

## Interpretation boundaries

- The national, city, and sector totals describe the same POS activity at different levels.
- The source reports city and sector aggregates separately. City totals are shown without a population adjustment.
- Each monthly column groups whole weeks by their start date, so the columns use a week-based reporting period. June 2025 and March 2026 are partial months.
- The 39-week snapshot measures historical POS activity, a subset of consumer spending.
- Average ticket is total value divided by total transactions.
- Use the supplied workbook to reproduce these results. A newer portal download may contain revisions or additional observations.

## Sources, attribution, and contributions

The Saudi Central Bank (SAMA) provided the statistics. The KAPSARC Data Portal distributed the dataset and lists it as Public Domain with attribution to SAMA. The portal lists **3 September 2026** as the dataset's modification date. The academic report contains the full project references. [SAMA weekly point of sale transactions](https://sama.gov.sa/en-US/Statistics/Indices/pages/pos.aspx) · [KAPSARC detailed point of sale transactions by sector and city](https://data.kapsarc.org/explore/dataset/detailed-point-of-sale-transactions-by-sector-and-city/) · [SAMA terms](https://www.sama.gov.sa/en-us/pages/privacypolicy.aspx)

| Team member | Contribution |
| --- | --- |
| **Abdulrahman Almoufti** | Data preparation, Power BI dashboard development, and analysis |
| **Mansour Alzughaibi** | Prepared the academic report and presentation. Reviewed the development of the Power BI dashboard and the analysis. |
