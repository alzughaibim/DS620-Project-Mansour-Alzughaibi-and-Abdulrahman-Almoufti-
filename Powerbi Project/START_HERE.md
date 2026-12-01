# Saudi POS Insights - Power BI project guide

## Dashboard and editable project

Our submission includes the saved dashboard at `../DS620_POS_Project.pbix` and the editable Power BI project in this folder. The dashboard follows the sequence **Overview > Cities > Sectors**. The report, presentation, source workbook, and dashboard screenshots are in the parent submission folder.

Open `../DS620_POS_Project.pbix` to view the saved dashboard. Open `DS620_POS_Project.pbip` to work with the editable project. Extract the submission before opening either file, and keep the project file together with its report and semantic-model folders.

## Files in this folder

| Path | Purpose |
| --- | --- |
| `DS620_POS_Project.pbip` | Power BI project entry point |
| `DS620_POS_Project.Report/` | Page, visual, navigation, interaction, and formatting definitions |
| `DS620_POS_Project.SemanticModel/` | Model definitions, relationships, measures, queries, and included local model files |
| `DS620_POS_Project.SemanticModel/DAXQueries/` | Four read-only query files for reproducibility and model inspection |
| `Data/DS620_POS_Source.xlsx` | Copy of the fixed source workbook provided in the parent submission folder |
| `.gitignore` | Source-control exclusions for local Power BI files |

The parent folder contains `README.md` for the overall submission guide and `PowerBI_Model_Notes.md` for the detailed data preparation, calculations, relationships, and interpretation rules.

## Source connection and refresh

The model uses the `POS_Source_File` parameter to locate `DS620_POS_Source.xlsx`. The workbook contains the worksheet `POS_Raw` and the Excel table `POS_Data`. National, city, and main-sector queries share this source.

The parameter stores a full local path, so it must identify the workbook's location on the computer running Power BI Desktop. To reconnect the source, open **Transform data > Home > Manage Parameters**, set `POS_Source_File` to the full path of `Data/DS620_POS_Source.xlsx` in this folder or the identical workbook in the parent folder, and select **Close & Apply**, then **Refresh**. Keep the table name and column names unchanged.

Our analysis uses this fixed workbook snapshot, covering **39 observed weeks from 29 June 2025 to 22 March 2026**. A later portal download may contain revisions or additional observations and is not the same reproducible input. No live portal connection, Python, or R is required for the workbook-based workflow.

## Dashboard navigation and interpretation

- **Overview** presents the national indicators, weekly value and transaction trends, geographic context, and a selected-period insight.
- **Cities** presents city comparisons, a weekly trend, a value-volume scatter plot, and scope-aware KPI cards. The national-share denominator is the official national series for the same selected dates.
- **Sectors** presents 19 main categories, a weekly trend, a scatter plot, and a week-start-month matrix. The insight excludes Others only from the named-sector leader ranking; totals follow the category filters.

The **Month (week-start)** slicers share their selection across the three pages. City and Sector selectors apply to their respective pages. **Clear slicers** clears the current page's slicers, including its synchronized Month selection; it does not reset Filters-pane filters or every chart selection. Clear a chart selection by deselecting the mark or clicking a blank area of that chart. In Desktop editing mode, button actions may require **Ctrl+click**.

Titles and insight text identify the selected scope. With no city restriction, the Cities page displays **All city categories (61)**, and its national-value share rounds to **100.00%**. The unfiltered sector trend represents **All main sectors (19)**, not the exact national series. Monthly columns assign whole weeks to their starting month; June 2025 and March 2026 are partial, not complete calendar-month totals.

## Reproducibility queries and benchmark results

The semantic-model folder includes these query files:

| Query file in `DS620_POS_Project.SemanticModel/DAXQueries/` | Purpose |
| --- | --- |
| `01 Baseline.dax` | National, city, and sector baseline measures |
| `02 City and Period.dax` | Riyadh measures, titles, and insight for December 2025 |
| `03 Sector Insight.dax` | Scope, value, and insight with the residual category Others selected |
| `04 Model Metadata.dax` | Measure definitions, with a comment describing separate relationship inspection |

These files contain read-only DAX query definitions, not recorded execution results. They can be run in Power BI Desktop's DAX query view to inspect the opened model. The detailed measure definitions are also documented in `../PowerBI_Model_Notes.md`.

The following benchmarks are calculated from the supplied workbook without date or category restrictions:

| Metric | Benchmark |
| --- | ---: |
| National POS value | SAR 547.514908 billion |
| National transactions | 8.980716 billion |
| National average ticket | SAR 60.97 |
| Riyadh national-value share | 34.39% |
| Riyadh + Jeddah national-value share | 48.24% |
| Main-sector POS value | SAR 546.574143 billion |

National, city, and main-sector aggregates are kept separate. Small source reconciliation differences are retained rather than forcing the series to agree. POS activity is not all consumer spending, and the dataset does not provide a city-by-sector cross-tabulation.

## Documentation and attribution

The three full-period images in `../Dashboard_Screenshots/` match the screenshots in `../DS620 Project Mansour Alzughaibi and ABDULRAHMAN ALMOUFTI.pdf` and `../DS620_POS_Presentation.pptx`. These images illustrate the all-slicers-All state used for the reported full-period results.

We acknowledge SAMA as the statistics publisher and KAPSARC as the dataset host. Source citations, terms, team contributions, and the AI-assistance acknowledgment appear in the parent README and academic report.
