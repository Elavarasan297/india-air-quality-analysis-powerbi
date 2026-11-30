# DAX Measures — India Air Quality Analysis

This document records the principal measures in the Power BI semantic model. Measures respond to the current report filter context unless their formulas explicitly modify it.

> Keep measure names in this document aligned with the names in the PBIP semantic model. DAX identifiers are case-insensitive, but column and table names must match the model.

## 1. Core KPIs

### Total Records
```dax
Total Records =
COUNTROWS(FactAirQuality)
```
Counts rows in the fact table under the current filter context.

### Total Cities
```dax
Total Cities =
DISTINCTCOUNT(FactAirQuality[City])
```
Counts distinct cities represented in the currently filtered fact rows. A year filter can reduce this value if some cities have no rows in that period.

### AQI Measurements
```dax
AQI Measurements =
COUNT(FactAirQuality[AQI])
```
Counts nonblank numeric AQI measurements.

### Average AQI
```dax
Average AQI =
AVERAGE(FactAirQuality[AQI])
```
Calculates the mean of available AQI values.

### Average PM2.5
```dax
Average PM2.5 =
AVERAGE(FactAirQuality[PM2.5])
```

### Average PM10
```dax
Average PM10 =
AVERAGE(FactAirQuality[PM10])
```

### Maximum AQI and Minimum AQI
```dax
Maximum AQI =
MAX(FactAirQuality[AQI])
```

```dax
Minimum AQI =
MIN(FactAirQuality[AQI])
```

## 2. Other pollutant averages

```dax
Average NO = AVERAGE(FactAirQuality[NO])
Average NO2 = AVERAGE(FactAirQuality[NO2])
Average NOx = AVERAGE(FactAirQuality[NOx])
Average NH3 = AVERAGE(FactAirQuality[NH3])
Average CO = AVERAGE(FactAirQuality[CO])
Average SO2 = AVERAGE(FactAirQuality[SO2])
Average O3 = AVERAGE(FactAirQuality[O3])
Average Benzene = AVERAGE(FactAirQuality[Benzene])
Average Toluene = AVERAGE(FactAirQuality[Toluene])
Average Xylene = AVERAGE(FactAirQuality[Xylene])
```

Each measure averages nonblank values in its respective column.

## 3. AQI category measures

### Severe AQI Records
```dax
Severe AQI Records =
CALCULATE(
    COUNTROWS(FactAirQuality),
    FactAirQuality[AQI_Bucket] = "Severe"
)
```

### Severe AQI Percentage
```dax
Severe AQI Percentage =
DIVIDE(
    [Severe AQI Records],
    [AQI Measurements],
    0
)
```
Format this measure as Percentage.

### Average AQI Category
```dax
Average AQI Category =
VAR AQIValue = [Average AQI]
RETURN
SWITCH(
    TRUE(),
    ISBLANK(AQIValue), BLANK(),
    AQIValue <= 50, "Good",
    AQIValue <= 100, "Satisfactory",
    AQIValue <= 200, "Moderate",
    AQIValue <= 300, "Poor",
    AQIValue <= 400, "Very Poor",
    AQIValue <= 500, "Severe",
    "Above 500 - Investigate"
)
```
This classifies the **current filtered average AQI**. It is not a replacement for the row-level `AQI_Bucket` field and should not be used to count the source categories.

## 4. City ranking and comparison

### City AQI Rank
```dax
City AQI Rank =
RANKX(
    ALL(DimCity[City]),
    [Average AQI],
    ,
    DESC,
    DENSE
)
```
Ranks cities from highest to lowest average AQI. The city filter is removed for the comparison, while other filters such as date can remain active.

### City AQI Rank Lowest
```dax
City AQI Rank Lowest =
RANKX(
    ALL(DimCity[City]),
    [Average AQI],
    ,
    ASC,
    DENSE
)
```
Ranks cities from lowest to highest average AQI.

### Pollutant rankings
```dax
City PM2.5 Rank =
RANKX(ALL(DimCity[City]), [Average PM2.5], , DESC, DENSE)
```

```dax
City PM10 Rank =
RANKX(ALL(DimCity[City]), [Average PM10], , DESC, DENSE)
```

```dax
City NO2 Rank =
RANKX(ALL(DimCity[City]), [Average NO2], , DESC, DENSE)
```

```dax
City CO Rank =
RANKX(ALL(DimCity[City]), [Average CO], , DESC, DENSE)
```

### Overall Average AQI
```dax
Overall Average AQI =
CALCULATE(
    [Average AQI],
    REMOVEFILTERS(DimCity[City])
)
```
Removes the city filter while retaining other applicable filters, such as the selected date range.

## 5. Year-over-year measures

### Previous Year Average AQI
```dax
Previous Year Average AQI =
CALCULATE(
    [Average AQI],
    SAMEPERIODLASTYEAR(DimDate[Date])
)
```
Requires the report's date dimension and appropriate date filtering.

### AQI YoY Change
```dax
AQI YoY Change =
VAR PreviousAQI = [Previous Year Average AQI]
RETURN
IF(
    ISBLANK(PreviousAQI),
    BLANK(),
    [Average AQI] - PreviousAQI
)
```

### AQI YoY Change %
```dax
AQI YoY Change % =
VAR PreviousAQI = [Previous Year Average AQI]
RETURN
IF(
    ISBLANK(PreviousAQI),
    BLANK(),
    DIVIDE(
        [AQI YoY Change],
        PreviousAQI
    )
)
```
Format the percentage measure as Percentage. A positive change means the AQI value increased; a negative change means it decreased. The dataset's 2020 period is partial and should be labelled accordingly in year comparisons.

## 6. Missing-value measures

### Fixed-column counts
```dax
Missing AQI Records =
COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[AQI])))
```

```dax
Missing PM2.5 Records =
COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[PM2.5])))
```

```dax
Missing PM10 Records =
COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[PM10])))
```

```dax
Missing Xylene Records =
COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[Xylene])))
```

### Dynamic missing-value count
The `DataQualityMetrics` helper table contains a `Column Name` selector. The measure switches to the selected field:

```dax
Missing Value Count =
VAR SelectedColumn = SELECTEDVALUE(DataQualityMetrics[Column Name])
RETURN
    SWITCH(
        SelectedColumn,
        "PM2.5", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[PM2.5]))),
        "PM10", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[PM10]))),
        "NO", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[NO]))),
        "NO2", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[NO2]))),
        "NOx", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[NOx]))),
        "NH3", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[NH3]))),
        "CO", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[CO]))),
        "SO2", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[SO2]))),
        "O3", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[O3]))),
        "Benzene", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[Benzene]))),
        "Toluene", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[Toluene]))),
        "Xylene", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[Xylene]))),
        "AQI", COUNTROWS(FILTER(FactAirQuality, ISBLANK(FactAirQuality[AQI]))),
        BLANK()
    )
```

### Dynamic available-value count
```dax
Available Value Count =
VAR SelectedColumn = SELECTEDVALUE(DataQualityMetrics[Column Name])
RETURN
    SWITCH(
        SelectedColumn,
        "PM2.5", COUNT(FactAirQuality[PM2.5]),
        "PM10", COUNT(FactAirQuality[PM10]),
        "NO", COUNT(FactAirQuality[NO]),
        "NO2", COUNT(FactAirQuality[NO2]),
        "NOx", COUNT(FactAirQuality[NOx]),
        "NH3", COUNT(FactAirQuality[NH3]),
        "CO", COUNT(FactAirQuality[CO]),
        "SO2", COUNT(FactAirQuality[SO2]),
        "O3", COUNT(FactAirQuality[O3]),
        "Benzene", COUNT(FactAirQuality[Benzene]),
        "Toluene", COUNT(FactAirQuality[Toluene]),
        "Xylene", COUNT(FactAirQuality[Xylene]),
        "AQI", COUNT(FactAirQuality[AQI]),
        BLANK()
    )
```

### Missing Value Percentage
```dax
Missing Value Percentage =
DIVIDE(
    [Missing Value Count],
    COUNTROWS(FactAirQuality),
    0
)
```
Format as Percentage. The denominator responds to the current fact-table filter context.

## 7. IQR potential-outlier measures

The following measures calculate Q1 and Q3 over nonblank observations, create the 1.5 × IQR fences, and count values outside those fences. These identify potential outliers; they do not delete or correct records.

### PM2.5 Potential Outlier Count
```dax
PM2.5 Potential Outlier Count =
VAR NonBlankRows =
    FILTER(FactAirQuality, NOT ISBLANK(FactAirQuality[PM2.5]))
VAR Q1 =
    PERCENTILEX.INC(NonBlankRows, FactAirQuality[PM2.5], 0.25)
VAR Q3 =
    PERCENTILEX.INC(NonBlankRows, FactAirQuality[PM2.5], 0.75)
VAR IQRValue = Q3 - Q1
VAR LowerBound = Q1 - (1.5 * IQRValue)
VAR UpperBound = Q3 + (1.5 * IQRValue)
RETURN
    COUNTROWS(
        FILTER(
            NonBlankRows,
            FactAirQuality[PM2.5] < LowerBound || FactAirQuality[PM2.5] > UpperBound
        )
    )
```

The same pattern is used for `PM10`, `NO2`, `CO` and `AQI`, changing the referenced field. The model includes these measures:

- `PM10 Potential Outlier Count`
- `NO2 Potential Outlier Count`
- `CO Potential Outlier Count`
- `AQI Potential Outlier Count`

### Dynamic potential outlier count
The `OutlierMetrics` helper table contains a `Pollutant` selector:

```dax
Potential Outlier Count =
VAR SelectedPollutant = SELECTEDVALUE(OutlierMetrics[Pollutant])
RETURN
    SWITCH(
        SelectedPollutant,
        "PM2.5", [PM2.5 Potential Outlier Count],
        "PM10", [PM10 Potential Outlier Count],
        "NO2", [NO2 Potential Outlier Count],
        "CO", [CO Potential Outlier Count],
        "AQI", [AQI Potential Outlier Count],
        BLANK()
    )
```

### Potential Outlier Percentage
```dax
Potential Outlier Percentage =
VAR SelectedPollutant = SELECTEDVALUE(OutlierMetrics[Pollutant])
VAR AvailableCount =
    SWITCH(
        SelectedPollutant,
        "PM2.5", COUNT(FactAirQuality[PM2.5]),
        "PM10", COUNT(FactAirQuality[PM10]),
        "NO2", COUNT(FactAirQuality[NO2]),
        "CO", COUNT(FactAirQuality[CO]),
        "AQI", COUNT(FactAirQuality[AQI]),
        BLANK()
    )
RETURN
    DIVIDE([Potential Outlier Count], AvailableCount, 0)
```

Format as Percentage.

## 8. Helper tables

- `DimDate`: continuous calendar table used for year, month, quarter and time-intelligence analysis.
- `DimCity`: unique city list used for city filtering and ranking.
- `DataQualityMetrics`: disconnected selector table listing fields for dynamic missing-value visuals.
- `OutlierMetrics`: disconnected selector table listing fields for dynamic outlier visuals.

## 9. Interpretation reminders

- `COUNT(FactAirQuality[AQI])` counts nonblank numeric AQI values, whereas `COUNTROWS(FactAirQuality)` counts rows.
- `AVERAGE` ignores blanks; blanks are not automatically equivalent to zero.
- `Average AQI Category` classifies the current aggregate average. Use `AQI_Bucket` for the observed row-level category distribution.
- Ranking measures remove the city filter to compare cities while allowing other context such as year to remain.
- YoY results for 2020 refer to an incomplete period because the source data ends on 2020-07-01.
