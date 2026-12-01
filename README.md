# Saudi POS Insights

### DS620 - Data Visualization | Power BI

**A three-page visual story of Saudi point-of-sale activity across national trends, cities, and economic sectors.**

**Mansour Alzughaibi and Abdulrahman Almoufti**  
College of Computing and Informatics, Prince Musaid Bin Abdulrahman University  
Semester 1 - 2026/2027 | CRN 11656

[Power BI dashboard](DS620_POS_Project.pbix) · [PDF report](DS620%20Project%20Mansour%20Alzughaibi%20and%20ABDULRAHMAN%20ALMOUFTI.pdf) · [Presentation](DS620_POS_Presentation.pptx) · [Model notes](PowerBI_Model_Notes.md)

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

How did POS activity vary over time, where was it concentrated, and did value and transaction count identify the same priorities? The analysis covers a fixed historical snapshot of POS activity.

## Main findings

| Metric | Full-period result |
| --- | ---: |
| National POS value | SAR **547.514908 billion** |
| National transactions | **8.980716 billion** |
| Average ticket | SAR **60.97** |
| Riyadh's share of national POS value | **34.39%** |
| Riyadh + Jeddah share of national POS value | **48.24%** |
| Highest weekly POS value | SAR **17.016822 billion**, week starting **28 December 2025** |

**Food & Beverages** led POS value among named sectors. **Restaurants & Cafe** led transaction count. The full-sector totals retain the residual **Others** category. See the [model notes](PowerBI_Model_Notes.md) for the reconciliation differences between aggregates.

<a name="dashboard-preview"></a>

## Dashboard story

| Page | Question | Main views |
| --- | --- | --- |
| **Overview** | What is happening nationally? | National KPIs, weekly value and volume trends, city comparison, and period insight |
| **Cities** | Where is POS activity concentrated? | City ranking, weekly trend, value-volume scatter, and city KPIs |
| **Sectors** | Which economic activities drive POS spending? | Main-sector ranking, weekly trend, value-volume scatter, and week-start-month matrix |

### Cities

[![Cities page with geographic concentration, KPIs, and value-volume comparison](Dashboard_Screenshots/02_Cities.png)](Dashboard_Screenshots/02_Cities.png)

### Sectors

[![Sectors page with sector comparisons, weekly trend, and month grouping](Dashboard_Screenshots/03_Sectors.png)](Dashboard_Screenshots/03_Sectors.png)

The previews show all 39 weeks with slicers set to **All**. Open the [Power BI dashboard](DS620_POS_Project.pbix) in Power BI Desktop to interact with it. The Month slicer is synchronized across pages. The City and Sector slicers apply to their respective pages.

## Files and downloads

| Deliverable | File |
| --- | --- |
| Saved Power BI dashboard | [DS620_POS_Project.pbix](DS620_POS_Project.pbix) |
| Editable Power BI project | [Project guide](Powerbi%20Project/START_HERE.md) · [PBIP entry point](Powerbi%20Project/DS620_POS_Project.pbip) |
| Academic report | [PDF](DS620%20Project%20Mansour%20Alzughaibi%20and%20ABDULRAHMAN%20ALMOUFTI.pdf) · [Word](DS620%20Project%20Mansour%20Alzughaibi%20and%20Abdulrahman%20Almoufti.docx) |
| Presentation | [PowerPoint](DS620_POS_Presentation.pptx) |
| Fixed source dataset | [Excel workbook](DS620_POS_Source.xlsx) |
| Model and DAX documentation | [PowerBI_Model_Notes.md](PowerBI_Model_Notes.md) |
| Reproduction and operating guide | [Open the project](#open-the-project) |
| Source attribution and scope | [Sources, attribution, and contributions](#sources-attribution-and-contributions) |

## Open the project

1. Download or clone the repository and extract it locally.
2. Open **DS620_POS_Project.pbix** in Microsoft Power BI Desktop on Windows. The saved report contains imported data.
3. To refresh, open **Transform data > Home > Manage Parameters**. Set `POS_Source_File` to the full path of `DS620_POS_Source.xlsx`.
4. Select **Close & Apply**, then **Refresh**. The source is the `POS_Data` table on the `POS_Raw` worksheet.

To reproduce the December 2025 example, choose **December 2025** in the Month slicer and **Riyadh** on Cities. The expected value is **SAR 19.302502 billion** for Riyadh, or **34.56%** of **SAR 55.844565 billion** nationally.

For editable report and model files, open [DS620_POS_Project.pbip](Powerbi%20Project/DS620_POS_Project.pbip) and follow the [project guide](Powerbi%20Project/START_HERE.md).

## Interpretation boundaries

- National, city, and sector aggregates are separate views of the same POS activity.
- City totals are unadjusted for population. The source provides city and sector totals separately.
- Monthly columns group whole weeks by their starting date. June 2025 and March 2026 cover partial months.
- Average ticket is total value divided by total transactions.
- A later portal download can include additional observations or revisions.

## Sources, attribution, and contributions

The statistics come from the [Saudi Central Bank (SAMA)](https://sama.gov.sa/en-US/Statistics/Indices/pages/pos.aspx) and were distributed by the [KAPSARC Data Portal](https://data.kapsarc.org/explore/dataset/detailed-point-of-sale-transactions-by-sector-and-city/). The report contains the full project references. The portal lists the dataset as Public Domain with SAMA attribution. [SAMA terms](https://www.sama.gov.sa/en-us/pages/privacypolicy.aspx).

| Team member | Contribution |
| --- | --- |
| **Abdulrahman Almoufti** | Data preparation, Power BI dashboard development, and analysis |
| **Mansour Alzughaibi** | Academic report and presentation, and review of Power BI dashboard development and analysis |

Source workbook SHA-256 `ce4756054356d6bd84649c3dd832108ff42ff93ed4c2cee47c27e0320339f75a`.
