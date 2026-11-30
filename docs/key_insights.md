# Key Analytical Insights — India Air Quality Analysis

The values below were checked against the supplied `city_day.csv` source file. They describe the historical dataset from 2015-01-01 through 2020-07-01, not present-day air quality.

## 1. Dataset profile

| Metric | Result |
|---|---:|
| Records | 29,531 |
| Columns | 16 |
| Cities | 26 |
| First date | 2015-01-01 |
| Last date | 2020-07-01 |
| Completely duplicated rows | 0 |
| Rows with at least one missing value | 23,295 (78.88%) |
| Rows with no missing values | 6,236 (21.12%) |

## 2. Overall averages

| Measure | Mean |
|---|---:|
| AQI | 166.4636 |
| PM2.5 | 67.4506 |
| PM10 | 118.1271 |
| NO2 | 28.5607 |
| CO | 2.2486 |

The corresponding medians recorded during the initial analysis were PM2.5 = 48.57, PM10 = 95.68, NO2 = 21.69 and CO = 0.89. The differences between means and medians, together with positive skewness, indicate right-skewed distributions for these fields.

## 3. AQI category distribution

There are 24,850 nonblank AQI category records.

| Category | Records | Share of nonblank AQI categories |
|---|---:|---:|
| Moderate | 8,829 | 35.53% |
| Satisfactory | 8,224 | 33.09% |
| Poor | 2,781 | 11.19% |
| Very Poor | 2,337 | 9.40% |
| Good | 1,341 | 5.40% |
| Severe | 1,338 | 5.38% |
| **Total** | **24,850** | **100.00%** |

The category names and counts above are from the source file's `AQI_Bucket` values. Use this mapping in report visuals and documentation.

## 4. Missing-value patterns

| Column | Missing records | Missing percentage |
|---|---:|---:|
| Xylene | 18,109 | 61.32% |
| PM10 | 11,140 | 37.72% |
| NH3 | 10,328 | 34.97% |
| Toluene | 8,041 | 27.23% |
| Benzene | 5,623 | 19.04% |
| AQI | 4,681 | 15.85% |
| AQI_Bucket | 4,681 | 15.85% |
| PM2.5 | 4,598 | 15.57% |
| NOx | 4,185 | 14.17% |
| O3 | 4,022 | 13.62% |
| SO2 | 3,854 | 13.05% |
| NO2 | 3,585 | 12.14% |
| NO | 3,582 | 12.13% |
| CO | 2,059 | 6.97% |

City-level AQI missingness is uneven:

- Mumbai has the largest number of missing AQI records: 1,234 of 2,009 (61.42%).
- Delhi has the smallest missing AQI percentage: 10 of 2,009 (0.50%).
- Aizawl has the smallest missing AQI count: 2 of 113 (1.77%).

This illustrates why missing counts and missing percentages should be considered separately. City record counts differ.

## 5. City-level average AQI

Highest average AQI cities in the supplied historical dataset:

| City | Average AQI |
|---|---:|
| Ahmedabad | 452.12 |
| Delhi | 259.49 |
| Patna | 240.78 |
| Gurugram | 225.12 |
| Lucknow | 217.97 |

Lowest average AQI cities:

| City | Average AQI |
|---|---:|
| Aizawl | 34.77 |
| Shillong | 53.80 |
| Coimbatore | 73.02 |
| Thiruvananthapuram | 75.88 |
| Ernakulam | 92.36 |

These are descriptive averages across each city's available AQI records. They should not be interpreted as current rankings.

## 6. IQR potential outliers

| Field | Potential outliers | Percentage of nonblank observations |
|---|---:|---:|
| CO | 2,475 | 9.01% |
| PM2.5 | 1,982 | 7.95% |
| AQI | 1,358 | 5.46% |
| NO2 | 1,188 | 4.58% |
| PM10 | 1,057 | 5.75% |

CO has the largest IQR-flagged outlier share among the five fields examined. Its calculated skewness was 8.8783, also the largest of the five. These findings indicate a highly right-skewed distribution, but do not show that the flagged observations are incorrect.

## 7. Interpretation cautions

- The last available date is 2020-07-01, so 2020 is a partial year.
- AQI and pollutant averages can use different numbers of nonblank observations.
- Missing-value percentages differ by city and pollutant.
- High values flagged by IQR should be investigated, not automatically deleted.
- The findings describe the source data and do not establish why a city or period has a particular pollution level.
