# Project Methodology — India Air Quality Analysis

## 1. Objective

Explore historical daily air-quality observations across Indian cities, investigate pollutant measurements and AQI patterns, and present the results through interactive Power BI reports.

The analysis covers the source dataset's period from 2015-01-01 through 2020-07-01. It describes historical observations and is not a report of current air quality.

## 2. Data source and scope

- Source file: `city_day.csv`
- Source: [Air Quality Data in India — Kaggle](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)
- Rows: 29,531
- Columns: 16
- Cities: 26
- Date range: 2015-01-01 to 2020-07-01

The raw CSV is retained separately from transformed project data. Follow the source page's terms when downloading or redistributing the dataset.

## 3. Initial exploration with Python and Pandas

The initial analysis checked:

1. Dataset dimensions and first/last records.
2. Column names and inferred data types.
3. Unique city names and AQI categories.
4. Date range and invalid-date count.
5. Missing-value counts and percentages.
6. Completely duplicated rows.
7. Descriptive statistics, mean, median and skewness.
8. City-wise missing AQI patterns.
9. Potential outliers using the IQR rule.

The raw dataset contains 29,531 rows and 16 columns, 26 unique cities, zero completely duplicated rows, and no invalid dates after parsing the Date field.

## 4. Data-quality assessment

### Missing values

Missing values were counted per column and expressed as a percentage of the 29,531 source rows. The largest missing-value rates are:

- Xylene: 18,109 (61.32%)
- PM10: 11,140 (37.72%)
- NH3: 10,328 (34.97%)
- Toluene: 8,041 (27.23%)
- Benzene: 5,623 (19.04%)

The AQI and AQI_Bucket fields are both blank on 4,681 rows. Overall, 23,295 rows contain at least one blank, while 6,236 rows have no blanks.

### Duplicates and date parsing

- Completely duplicated rows: 0.
- Date values that failed conversion: 0.
- The Date field was converted to a Date data type for time-based modelling.

### Treatment decision

The project preserves missing pollutant and AQI values rather than replacing them indiscriminately with zero, mean or median. Power BI aggregations such as `AVERAGE` use available nonblank values. Missingness is surfaced in the data-quality page so report users can understand coverage. Any future imputation should be justified separately and documented before use.

No source observations were removed solely because they were flagged as potential outliers.

## 5. Statistical investigation

Mean, median and skewness were examined for key measurements. The observed mean/median pairs include:

| Field | Mean | Median |
|---|---:|---:|
| PM2.5 | 67.4506 | 48.57 |
| PM10 | 118.1271 | 95.68 |
| NO2 | 28.5607 | 21.69 |
| CO | 2.2486 | 0.89 |
| AQI | 166.4636 | 118.00 |

Skewness values calculated during exploration:

| Field | Skewness |
|---|---:|
| PM2.5 | 3.3700 |
| PM10 | 2.0532 |
| NO2 | 2.4646 |
| CO | 8.8783 |
| AQI | 3.3968 |

These statistics indicate right-skewed distributions for the five investigated fields. Skewness alone does not establish whether a measurement is erroneous.

## 6. Potential outlier identification (IQR)

The IQR method was applied to nonblank values for PM2.5, PM10, NO2, CO and AQI:

- Q1 = 25th percentile
- Q3 = 75th percentile
- IQR = Q3 − Q1
- Lower fence = Q1 − 1.5 × IQR
- Upper fence = Q3 + 1.5 × IQR

| Field | Q1 | Q3 | IQR | Lower fence | Upper fence | Potential outliers | Outlier rate among nonblank values |
|---|---:|---:|---:|---:|---:|---:|---:|
| PM2.5 | 28.82 | 80.59 | 51.77 | -48.835 | 158.245 | 1,982 | 7.95% |
| PM10 | 56.255 | 149.745 | 93.49 | -83.98 | 289.98 | 1,057 | 5.75% |
| NO2 | 11.75 | 37.62 | 25.87 | -27.055 | 76.425 | 1,188 | 4.58% |
| CO | 0.51 | 1.45 | 0.94 | -0.90 | 2.86 | 2,475 | 9.01% |
| AQI | 81 | 208 | 127 | -109.5 | 398.5 | 1,358 | 5.46% |

All observed potential outliers in these five fields are above the upper fence; none fall below the lower fence. These are statistical flags, not proof of invalid observations. High pollution readings may be genuine events and were retained.

## 7. Power Query and semantic model

Power Query was used to import the CSV, assign appropriate data types and inspect Column Quality, Column Distribution and Column Profile against the full dataset.

The semantic model uses a star-schema pattern:

- `FactAirQuality`: daily city-level measurements.
- `DimDate`: continuous calendar table with Date, Year, Month Number, Month Name, Quarter, Year-Month and Month Start.
- `DimCity`: 26 distinct city names.

The dimension tables filter the fact table through one-to-many relationships with single-direction filtering:

- `DimDate[Date]` → `FactAirQuality[Date]`
- `DimCity[City]` → `FactAirQuality[City]`

The model also contains helper selector tables for data-quality and outlier metrics.

## 8. DAX and report development

DAX measures were created for record counts, distinct cities, AQI and pollutant averages, maxima/minima, city rankings, AQI categories, year-over-year comparison, missing-value counts and IQR-based potential outlier counts.

The Power BI report contains five analytical dashboard pages:

1. India Air Quality Overview
2. City-wise Air Quality Analysis
3. Pollution Trends Analysis
4. Pollutant Analysis
5. Data Quality and Coverage

City and year slicers are used to explore results interactively.

## 9. Limitations and interpretation

- The dataset is historical and ends on 2020-07-01; 2020 is partial.
- Missingness differs substantially by pollutant and by city. Averages for different pollutants may therefore be based on different numbers of observations.
- IQR outlier flags are exploratory diagnostics, not automatic deletion rules.
- The project is descriptive; it does not establish causal explanations for pollution patterns.
- The dataset's source documentation should be consulted for measurement units and collection methodology.
