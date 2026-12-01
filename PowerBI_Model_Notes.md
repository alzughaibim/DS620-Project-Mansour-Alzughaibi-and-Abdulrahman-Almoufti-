# Saudi POS Insights - Power BI model notes

**Authors:** Mansour Alzughaibi and Abdulrahman Almoufti  
**Course:** DS620 - Data Visualization  
**Observation window:** 29 June 2025 to 22 March 2026; 39 observed weeks

## 1. Analytical scope

We model three separate summaries of the same POS activity: the official national series, city-category aggregates, and main-sector aggregates. They are not independent observations to add together. Our report follows **Overview -> Cities -> Sectors** and uses value, transaction count, average ticket, and share to distinguish market scale from transaction frequency.

The dashboard figures in the report and presentation reproduce the final All-selection screenshots. The numerical benchmarks below are independently recalculated from the supplied workbook. Screenshot evidence documents the displayed state; it is not a log of every possible filter combination or a data-refresh execution.

## 2. Source and data quality

| Property | Definition |
| --- | --- |
| Source file | `DS620_POS_Source.xlsx` |
| Worksheet / Excel table | `POS_Raw` / `POS_Data` |
| Source parameter | `POS_Source_File` (text: full local workbook path) |
| Shared raw query | `POS_Raw` |
| Original shape | 14,168 rows and five columns |
| Dates | 39 weekly start dates, from 2025-06-29 to 2026-03-22 |
| Fields | `Starting date`, `Indicator`, `Sectors`, `City`, `value` |
| Blank source cells | 0 |
| Exact duplicate source records | 0 |

The four indicator labels are preserved: `Number of Transactions (In Thousand)`, `Number of Transactions Change %`, `Value of Transactions (In Thousand SAR)`, and `Value of Transactions Change %`. Counts and values have 3,588 observations each; each change indicator has 3,496 observations. The first week has no change entries, so pivoting creates blank first-week change fields. These blanks represent an unavailable comparison, not a zero change.

There are 9,394 source rows at city grain (`Sectors = Total`) and 4,774 source rows at national/sector grain (`City = Total`). Sector-grain labels comprise 19 main categories, 11 subsectors, and `20.Total`. City-grain data contain 60 named cities and the residual `Others` category. No rows describe a specific sector within a specific city.

We retain the observed value peaks, residual categories, and reconciliation differences. We do not impute first-week changes, remove unusual weeks, or sum percentage-change fields across periods. Exact duplicate checks return zero, so no duplicate-removal transformation is needed.

## 3. Transformations and tables

The shared raw query reads the table `POS_Data`, assigns date/text/number types using `en-US`, trims and cleans categorical text, and retains records with non-null key fields and value. All rows in the supplied workbook satisfy these checks.

| Table | Grain and rows | Selection and derived fields |
| --- | --- | --- |
| `Fact_National` | One row per week; 39 | `City = Total` and `Sectors = 20.Total` |
| `Fact_City` | One row per city category per week; 2,379 | `Sectors = Total`, `City <> Total`; `CityLocation` appends Saudi Arabia for named cities and is blank for Others |
| `Fact_Sector` | One row per main category per week; 741 | `City = Total`, exclude `20.Total`, retain sector codes containing exactly one period; derive `SectorLabel` and numeric `SectorOrder` |
| `DimDate` | One row per calendar date; 267 | Continuous dates from 29 June 2025 to 22 March 2026; `Year`, `Month`, `MonthYear`, and `MonthSort` |

Each fact query pivots `Indicator` using `List.Sum`, renames `Starting date` to `WeekStart`, and produces `TransactionsK`, `TransactionsChangePct`, `POSValueK_SAR`, and `POSValueChangePct`. The unique source keys mean this pivot does not combine duplicate metric observations. The main-sector rule excludes subsector codes such as `1.1.Airlines` as well as the national total.

## 4. Relationships and filter context

The analytical relationships are `DimDate[Date]` (one side) to each of `Fact_National[WeekStart]`, `Fact_City[WeekStart]`, and `Fact_Sector[WeekStart]` (many side). Date filtering flows from `DimDate` to the facts. There is no analytical fact-to-fact relationship and no city-to-sector relationship. Auto-date helper metadata is not used as an additional POS data source.

`DimDate[MonthYear]` sorts by `MonthSort = Year * 100 + Month`. `Fact_Sector[SectorLabel]` sorts by `SectorOrder`. The three Month slicers share the `DS620_Period` synchronization group. The City and Sector slicers restrict their own category facts. The national denominator remains independent of city selection while receiving the same date filter.

Our monthly matrix groups the full value of each weekly observation into the month of its `WeekStart`. It does not split a week across calendar months. June 2025 and March 2026 are partial. Nonconsecutive month selections can produce a date span with gaps; the selected-period subtitle reports the count of observed weeks as well as the first and last selected observed dates.

## 5. Units and aggregation rules

| Output | Conversion from source |
| --- | --- |
| Value in SAR | Sum of `POSValueK_SAR` multiplied by 1,000 |
| Value in SAR billions | Sum of `POSValueK_SAR` divided by 1,000,000 |
| Transactions in base units | Sum of `TransactionsK` multiplied by 1,000 |
| Transactions in millions | Sum of `TransactionsK` divided by 1,000 |
| Transactions in billions | Sum of `TransactionsK` divided by 1,000,000 |
| Average ticket (SAR) | Total SAR value divided by total transaction count |
| National-value share | Selected category SAR value divided by official national SAR value for the same dates |
| Latest week-on-week value change | Supplied value-change percentage for the latest visible week divided by 100 |

The average ticket is a ratio of totals, not an unweighted mean of weekly averages. Percentage formatting is applied to fractional shares. `Latest Week WoW %` uses the source percentage and can compare with a previous week outside a selected month. A missing first-week change remains blank. Bars use zero-based scales; weekly plots focus on observed variation, and their connecting curves do not imply daily observations.

## 6. Page and narrative behavior

| Page | Analytical views | Interpretation of the All state |
| --- | --- | --- |
| Overview | Four national cards, value and count trends, city bars, selected-period insight | National measures use all selected observed dates; city-bar selection does not redefine the national insight |
| Cities | Ranked bars, city weekly trend, scatter, four scoped cards, city insight | All 61 city categories, including Others; national share rounds to 100.00% |
| Sectors | Main-category bars, weekly trend, scatter, week-start-month matrix, sector insight | Sum of all 19 main categories; this is not labeled as the official national series |

`DS620 City Scope` and `DS620 Sector Scope` distinguish no data, one category, several categories, and all categories. The city KPI card `DS620 City Transactions B` uses billions to avoid automatic thousands-of-millions formatting; the scatter plots retain millions. Titles state units and category scope, and `DS620 Selected Period` identifies the observed date selection.

`DS620 National Trend Title` identifies the highest-value selected week; an equal-value tie is resolved by earliest week. `DS620 Overview Insight` recomputes Riyadh's share, the Riyadh-plus-Jeddah share, and the value peak for the selected dates. `DS620 Cities Insight` ranks included city categories and describes the leading two, or the one selected category, relative to the official national denominator. Others can be included in a city-category selection.

`DS620 Sectors Insight` identifies leaders by value and count among selected named sectors. Others is excluded only from this named-leader ranking, not globally removed from the data. A single selected category receives its own value, count, and average-ticket description. Equal ranked values are resolved alphabetically, so a named leader is deterministic rather than a statement that no tie exists.

Navigation buttons connect the three pages. Clear slicers acts on current-page slicers and the synchronized Month selection; it does not clear every Filters-pane setting or chart-selection state. The screenshot figures show the full-period All-selection state.

## 7. Recalculated numerical benchmarks

| Benchmark | Full-period result |
| --- | ---: |
| National POS value | SAR 547.514908 billion |
| National transaction count | 8.980716 billion |
| National average ticket | SAR 60.9656188 (display: 60.97) |
| Sum of city-category values | SAR 547.514911 billion |
| Sum of city-category transactions | 8.980724 billion |
| Sum of main-sector values | SAR 546.574143 billion |
| Sum of main-sector transactions | 8.980717 billion |
| Peak weekly national value | SAR 17.016822 billion; 28 December 2025 |
| Lowest weekly national value | SAR 11.689294 billion; 19 October 2025 |
| Peak weekly national count | 256.151 million; 1 February 2026 |
| Latest weekly national value | SAR 12.969718 billion; 22 March 2026 |
| Latest supplied value change | -12.3274657% (display: -12.3%) |
| Riyadh value | SAR 188.314176 billion; 34.3943468% of national value |
| Jeddah value | SAR 75.793989 billion; 13.8432740% of national value |
| Riyadh + Jeddah value share | 48.2376208% (display: 48.24%) |
| Riyadh + Jeddah transaction-count share | 43.7139199% |
| Food & Beverages value / count | SAR 83.505234 billion / 2.044634 billion |
| Restaurants & Café value / count | SAR 64.141360 billion / 2.146006 billion |
| Others main-sector value / count | SAR 88.400584 billion / 1.539868 billion |

All shares use unrounded amounts; displayed component percentages need not sum exactly to a displayed combined percentage. The all-city value sum exceeds national value by **SAR 3,000**; its count exceeds the national count by **8,000 transactions**. Main-sector value is **SAR 0.940765 billion (0.1718%) below national value**; its count exceeds the national count by **1,000 transactions**. These are differences between supplied aggregates. We do not assign an unverified cause or force balancing adjustments.

For the city relationship statistic, we first sum value and count over all 39 weeks for each city, exclude Others, and calculate Pearson's correlation across **60 named cities**. The result is **r = 0.9989263683**, reported as **0.999**. Multiplying either variable by a positive unit conversion does not change r. It is a descriptive market-scale relationship, not a causal, population-adjusted, or transaction-level result.

Workbook SHA-256: `ce4756054356d6bd84649c3dd832108ff42ff93ed4c2cee47c27e0320339f75a`

## 8. DAX measure definitions

The following definitions document the base and display measures used by the report. `B` denotes billions and `M` denotes millions. Each named block is a separate measure definition; the block formatting is documentation, not a single executable DAX query.

### Fact_National

#### National POS Value SAR

```dax
National POS Value SAR =
SUM(Fact_National[POSValueK_SAR]) * 1000
```

#### National POS Value B

```dax
National POS Value B =
DIVIDE([National POS Value SAR], 1000000000)
```

#### National Transactions

```dax
National Transactions =
SUM(Fact_National[TransactionsK]) * 1000
```

#### National Transactions B

```dax
National Transactions B =
DIVIDE([National Transactions], 1000000000)
```

#### Average Ticket SAR

```dax
Average Ticket SAR =
DIVIDE([National POS Value SAR], [National Transactions])
```

#### Latest Week WoW %

```dax
Latest Week WoW % =
VAR LatestWeek = MAX(Fact_National[WeekStart]) RETURN DIVIDE(CALCULATE(MAX(Fact_National[POSValueChangePct]), Fact_National[WeekStart] = LatestWeek), 100)
```

#### Peak Weekly POS B

```dax
Peak Weekly POS B =
DIVIDE(MAX(Fact_National[POSValueK_SAR]), 1000000)
```

#### DS620 Selected Period

```dax
DS620 Selected Period =
VAR ObservedWeeks =
    FILTER(VALUES('DimDate'[Date]), NOT ISBLANK(CALCULATE([National POS Value B])))
VAR WeekCount = COUNTROWS(ObservedWeeks)
RETURN
    IF(
        WeekCount = 0,
        "No observed weeks in this selection",
        FORMAT(WeekCount, "0") & " observed weeks | " &
        FORMAT(MINX(ObservedWeeks, 'DimDate'[Date]), "dd MMM yyyy") & " to " &
        FORMAT(MAXX(ObservedWeeks, 'DimDate'[Date]), "dd MMM yyyy")
    )
```

#### DS620 National Trend Title

```dax
DS620 National Trend Title =
VAR ObservedWeeks =
    FILTER(
        ADDCOLUMNS(VALUES('DimDate'[Date]), "__ValueB", [National POS Value B]),
        NOT ISBLANK([__ValueB])
    )
VAR PeakWeek = TOPN(1, ObservedWeeks, [__ValueB], DESC, 'DimDate'[Date], ASC)
RETURN
    IF(
        COUNTROWS(ObservedWeeks) = 0,
        "Weekly national POS value | No data",
        "Peak selected week: " & FORMAT(MAXX(PeakWeek, 'DimDate'[Date]), "dd MMM yyyy") &
        " | SAR " & FORMAT(MAXX(PeakWeek, [__ValueB]), "0.000") & "B"
    )
```

#### DS620 Latest Week Subtitle

```dax
DS620 Latest Week Subtitle =
VAR LatestWeek = MAX('Fact_National'[WeekStart])
RETURN
    IF(
        ISBLANK(LatestWeek),
        "No observed week",
        "Week starting " & FORMAT(LatestWeek, "dd MMM yyyy")
    )
```

#### DS620 Overview Insight

```dax
DS620 Overview Insight =
VAR NationalValue = [National POS Value SAR]
VAR RiyadhValue =
    CALCULATE([City POS Value SAR], REMOVEFILTERS('Fact_City'[City]), 'Fact_City'[City] = "Riyadh")
VAR TwoCityValue =
    CALCULATE([City POS Value SAR], REMOVEFILTERS('Fact_City'[City]), 'Fact_City'[City] IN { "Riyadh", "Jeddah" })
VAR ObservedWeeks =
    FILTER(
        ADDCOLUMNS(VALUES('DimDate'[Date]), "__ValueB", [National POS Value B]),
        NOT ISBLANK([__ValueB])
    )
VAR PeakWeek = TOPN(1, ObservedWeeks, [__ValueB], DESC, 'DimDate'[Date], ASC)
RETURN
    IF(
        ISBLANK(NationalValue) || NationalValue = 0,
        "No national POS data in this selection.",
        "Riyadh: " & FORMAT(DIVIDE(RiyadhValue, NationalValue), "0.00%") &
        " of national POS value. Riyadh + Jeddah: " & FORMAT(DIVIDE(TwoCityValue, NationalValue), "0.00%") &
        ". Peak selected week: " & FORMAT(MAXX(PeakWeek, 'DimDate'[Date]), "dd MMM yyyy") &
        " (SAR " & FORMAT(MAXX(PeakWeek, [__ValueB]), "0.000") & "B). POS activity is not all consumer spending."
    )
```

### Fact_City

#### City POS Value SAR

```dax
City POS Value SAR =
SUM(Fact_City[POSValueK_SAR]) * 1000
```

#### City POS Value B

```dax
City POS Value B =
DIVIDE([City POS Value SAR], 1000000000)
```

#### City Transactions

```dax
City Transactions =
SUM(Fact_City[TransactionsK]) * 1000
```

#### City Transactions M

```dax
City Transactions M =
DIVIDE([City Transactions], 1000000)
```

#### City Average Ticket SAR

```dax
City Average Ticket SAR =
DIVIDE([City POS Value SAR], [City Transactions])
```

#### City Share %

```dax
City Share % =
DIVIDE([City POS Value SAR], [National POS Value SAR])
```

#### City Rank

```dax
City Rank =
RANKX(ALLSELECTED(Fact_City[City]), [City POS Value SAR], , DESC, DENSE)
```

#### DS620 City Scope

```dax
DS620 City Scope =
VAR CityCount = COUNTROWS(VALUES('Fact_City'[City]))
VAR AllCityCount = CALCULATE(DISTINCTCOUNT('Fact_City'[City]), REMOVEFILTERS('Fact_City'[City]))
RETURN
    SWITCH(
        TRUE(),
        CityCount = 0, "No city data",
        CityCount = 1, SELECTEDVALUE('Fact_City'[City]),
        CityCount < AllCityCount, "Selected city categories (" & FORMAT(CityCount, "0") & ")",
        "All city categories (" & FORMAT(CityCount, "0") & ")"
    )
```

#### DS620 City Trend Title

```dax
DS620 City Trend Title =
"Weekly POS value | " & [DS620 City Scope] & " | SAR billion"
```

#### DS620 City Transactions B

```dax
DS620 City Transactions B =
DIVIDE([City Transactions], 1000000000)
```

#### DS620 Cities Insight

```dax
DS620 Cities Insight =
VAR CityRows =
    FILTER(
        ADDCOLUMNS(VALUES('Fact_City'[City]), "__ValueB", [City POS Value B]),
        NOT ISBLANK([__ValueB])
    )
VAR TopTwo = TOPN(2, CityRows, [__ValueB], DESC, 'Fact_City'[City], ASC)
VAR CityNames = CONCATENATEX(TopTwo, 'Fact_City'[City], " + ", [__ValueB], DESC, 'Fact_City'[City], ASC)
VAR NationalValue = [National POS Value B]
VAR NationalShare = DIVIDE(SUMX(TopTwo, [__ValueB]), NationalValue)
RETURN
    IF(
        COUNTROWS(CityRows) = 0 || ISBLANK(NationalShare),
        "No city data in the current selection.",
        [DS620 City Scope] & ": " & CityNames &
        IF(COUNTROWS(TopTwo) = 1, " accounts for ", " account for ") &
        FORMAT(NationalShare, "0.00%") &
        " of national POS value in the selected period. Compare average tickets as well as transaction volume."
    )
```

### Fact_Sector

#### Sector POS Value SAR

```dax
Sector POS Value SAR =
SUM(Fact_Sector[POSValueK_SAR]) * 1000
```

#### Sector POS Value B

```dax
Sector POS Value B =
DIVIDE([Sector POS Value SAR], 1000000000)
```

#### Sector Transactions

```dax
Sector Transactions =
SUM(Fact_Sector[TransactionsK]) * 1000
```

#### Sector Transactions M

```dax
Sector Transactions M =
DIVIDE([Sector Transactions], 1000000)
```

#### Sector Average Ticket SAR

```dax
Sector Average Ticket SAR =
DIVIDE([Sector POS Value SAR], [Sector Transactions])
```

#### Sector Share of National %

```dax
Sector Share of National % =
DIVIDE([Sector POS Value SAR], [National POS Value SAR])
```

#### DS620 Sector Scope

```dax
DS620 Sector Scope =
VAR SectorCount = COUNTROWS(VALUES('Fact_Sector'[SectorLabel]))
VAR AllSectorCount =
    CALCULATE(
        DISTINCTCOUNT('Fact_Sector'[SectorLabel]),
        REMOVEFILTERS('Fact_Sector'[SectorLabel]),
        REMOVEFILTERS('Fact_Sector'[Sector]),
        REMOVEFILTERS('Fact_Sector'[SectorOrder])
    )
RETURN
    SWITCH(
        TRUE(),
        SectorCount = 0, "No sector data",
        SectorCount = 1, SELECTEDVALUE('Fact_Sector'[SectorLabel]),
        SectorCount < AllSectorCount, "Selected sectors (" & FORMAT(SectorCount, "0") & ")",
        "All main sectors (" & FORMAT(SectorCount, "0") & ")"
    )
```

#### DS620 Sector Trend Title

```dax
DS620 Sector Trend Title =
"Weekly POS value | " & [DS620 Sector Scope] & " | SAR billion"
```

#### DS620 Sectors Insight

```dax
DS620 Sectors Insight =
VAR SectorRows =
    FILTER(
        ADDCOLUMNS(
            VALUES('Fact_Sector'[SectorLabel]),
            "__ValueB", [Sector POS Value B],
            "__CountM", [Sector Transactions M]
        ),
        NOT ISBLANK([__ValueB])
    )
VAR NamedSectors = FILTER(SectorRows, LOWER('Fact_Sector'[SectorLabel]) <> "others")
VAR TopValue = TOPN(1, NamedSectors, [__ValueB], DESC, 'Fact_Sector'[SectorLabel], ASC)
VAR TopSectorByTransactions = TOPN(1, NamedSectors, [__CountM], DESC, 'Fact_Sector'[SectorLabel], ASC)
RETURN
    SWITCH(
        TRUE(),
        COUNTROWS(SectorRows) = 0,
            "No sector data in the current selection.",
        COUNTROWS(SectorRows) = 1,
            [DS620 Sector Scope] & ": SAR " & FORMAT([Sector POS Value B], "0.000") &
            "B from " & FORMAT([Sector Transactions M], "#,0.000") &
            "M transactions; average ticket SAR " & FORMAT([Sector Average Ticket SAR], "0.00") & ".",
        COUNTROWS(NamedSectors) = 0,
            "Only residual categories are selected; no named-sector ranking is available.",
        MAXX(TopValue, 'Fact_Sector'[SectorLabel]) & " leads POS value; " &
        MAXX(TopSectorByTransactions, 'Fact_Sector'[SectorLabel]) &
        " leads transaction count among selected named sectors. Others is excluded from this ranking; totals follow the current filters."
    )
```

## 9. Power Query definitions

`POS_Source_File` is a text parameter containing the local workbook path. Its machine-specific value is an environment setting, not an additional dataset. The query definitions below preserve the fixed snapshot and the analytical-grain rules.

### POS_Raw

```powerquery
let
    Source = Excel.Workbook(File.Contents(POS_Source_File), null, true),
    Data = Source{[Item="POS_Data", Kind="Table"]}[Data],
    Typed = Table.TransformColumnTypes(Data, {{"Starting date", type date}, {"Indicator", type text}, {"Sectors", type text}, {"City", type text}, {"value", type number}}, "en-US"),
    Cleaned = Table.TransformColumns(Typed, {{"Indicator", each Text.Trim(Text.Clean(_)), type text}, {"Sectors", each Text.Trim(Text.Clean(_)), type text}, {"City", each Text.Trim(Text.Clean(_)), type text}}),
    Valid = Table.SelectRows(Cleaned, each [#"Starting date"] <> null and [Indicator] <> null and [Sectors] <> null and [City] <> null and [value] <> null)
in
    Valid
```

### Fact_National

```powerquery
let
    Raw = POS_Raw,
    Relevant = Table.SelectRows(Raw, each [City] = "Total" and [Sectors] = "20.Total"),
    Selected = Table.SelectColumns(Relevant, {"Starting date", "Indicator", "value"}),
    Pivoted = Table.Pivot(Selected, {"Number of Transactions (In Thousand)", "Number of Transactions Change %", "Value of Transactions (In Thousand SAR)", "Value of Transactions Change %"}, "Indicator", "value", List.Sum),
    Named = Table.RenameColumns(Pivoted, {{"Number of Transactions (In Thousand)", "TransactionsK"}, {"Number of Transactions Change %", "TransactionsChangePct"}, {"Value of Transactions (In Thousand SAR)", "POSValueK_SAR"}, {"Value of Transactions Change %", "POSValueChangePct"}} & {{"Starting date", "WeekStart"}}),
    Types = Table.TransformColumnTypes(Named, {{"WeekStart", type date}, {"TransactionsK", type number}, {"TransactionsChangePct", type number}, {"POSValueK_SAR", type number}, {"POSValueChangePct", type number}})
in
    Types
```

### Fact_City

```powerquery
let
    Raw = POS_Raw,
    Relevant = Table.SelectRows(Raw, each [City] <> "Total" and [Sectors] = "Total"),
    Selected = Table.SelectColumns(Relevant, {"Starting date", "City", "Indicator", "value"}),
    Pivoted = Table.Pivot(Selected, {"Number of Transactions (In Thousand)", "Number of Transactions Change %", "Value of Transactions (In Thousand SAR)", "Value of Transactions Change %"}, "Indicator", "value", List.Sum),
    Named = Table.RenameColumns(Pivoted, {{"Number of Transactions (In Thousand)", "TransactionsK"}, {"Number of Transactions Change %", "TransactionsChangePct"}, {"Value of Transactions (In Thousand SAR)", "POSValueK_SAR"}, {"Value of Transactions Change %", "POSValueChangePct"}} & {{"Starting date", "WeekStart"}}),
    WithCityLocation = Table.AddColumn(Named, "CityLocation", each if [City] = "Others" then null else [City] & ", Saudi Arabia", type text),
    Types = Table.TransformColumnTypes(WithCityLocation, {{"WeekStart", type date}, {"TransactionsK", type number}, {"TransactionsChangePct", type number}, {"POSValueK_SAR", type number}, {"POSValueChangePct", type number}})
in
    Types
```

### Fact_Sector

```powerquery
let
    Raw = POS_Raw,
    Relevant = Table.SelectRows(Raw, each [City] = "Total" and [Sectors] <> "20.Total" and List.Count(Text.Split([Sectors], ".")) = 2),
    Selected = Table.SelectColumns(Relevant, {"Starting date", "Sectors", "Indicator", "value"}),
    Pivoted = Table.Pivot(Selected, {"Number of Transactions (In Thousand)", "Number of Transactions Change %", "Value of Transactions (In Thousand SAR)", "Value of Transactions Change %"}, "Indicator", "value", List.Sum),
    Named = Table.RenameColumns(Pivoted, {{"Number of Transactions (In Thousand)", "TransactionsK"}, {"Number of Transactions Change %", "TransactionsChangePct"}, {"Value of Transactions (In Thousand SAR)", "POSValueK_SAR"}, {"Value of Transactions Change %", "POSValueChangePct"}} & {{"Starting date", "WeekStart"}, {"Sectors", "Sector"}}),
    WithSectorLabel = Table.AddColumn(Named, "SectorLabel", each Text.Trim(Text.AfterDelimiter([Sector], ".")), type text),
    WithSectorOrder = Table.AddColumn(WithSectorLabel, "SectorOrder", each Int64.From(Number.FromText(Text.BeforeDelimiter([Sector], "."))), Int64.Type),
    Types = Table.TransformColumnTypes(WithSectorOrder, {{"WeekStart", type date}, {"TransactionsK", type number}, {"TransactionsChangePct", type number}, {"POSValueK_SAR", type number}, {"POSValueChangePct", type number}})
in
    Types
```

### DimDate

```powerquery
let
    FirstDate = #date(2025, 6, 29),
    LastDate = #date(2026, 3, 22),
    Dates = List.Dates(FirstDate, Duration.Days(LastDate - FirstDate) + 1, #duration(1,0,0,0)),
    Source = Table.FromList(Dates, Splitter.SplitByNothing(), {"Date"}),
    AsDate = Table.TransformColumnTypes(Source, {{"Date", type date}}),
    WithYear = Table.AddColumn(AsDate, "Year", each Date.Year([Date]), Int64.Type),
    WithMonth = Table.AddColumn(WithYear, "Month", each Date.ToText([Date], "MMM", "en-US"), type text),
    WithMonthYear = Table.AddColumn(WithMonth, "MonthYear", each Date.ToText([Date], "MMM yyyy", "en-US"), type text),
    WithMonthSort = Table.AddColumn(WithMonthYear, "MonthSort", each Date.Year([Date])*100 + Date.Month([Date]), Int64.Type)
in
    WithMonthSort
```

## 10. Interpretation, source, and attribution

Our findings apply to weekly POS aggregates in the stated window. They do not establish individual purchasing behavior, causal effects, exact calendar-month totals, annual seasonality, per-capita spending, or activity at a city-by-sector intersection. The two scatter plots describe relationships between aggregate count and aggregate value, not distributions of individual purchase amounts.

Source publisher: Saudi Central Bank (SAMA). Dataset host: KAPSARC Data Portal. The KAPSARC listing identifies the license as Public Domain and records a modification date of 3 September 2026; attribution and the linked source-copyright terms accompany the listing. The supplied workbook, rather than a future portal extract, defines our reproducible observation window.

- SAMA, Weekly point of sale transactions: https://sama.gov.sa/en-US/Statistics/Indices/pages/pos.aspx
- KAPSARC, Detailed point of sale transactions by sector and city: https://data.kapsarc.org/explore/dataset/detailed-point-of-sale-transactions-by-sector-and-city/
- Source-copyright link: https://www.sama.gov.sa/en-us/pages/privacypolicy.aspx
- Microsoft, expression-based titles and subtitles: https://learn.microsoft.com/en-us/power-bi/create-reports/desktop-conditional-format-visual-titles
- Microsoft, Clear all slicers buttons: https://learn.microsoft.com/en-us/power-bi/create-reports/buttons-apply-all-clear-all-slicers
- Microsoft, Power Query parameters: https://learn.microsoft.com/en-us/power-query/power-query-query-parameters

We acknowledge AI-assisted support for selected DAX expressions and documentation editing. The report contains the academic references and each student's contribution statement.
