# Data Dictionary — India Air Quality Analysis

## Dataset overview

| Property | Value |
|---|---|
| Source file | `city_day.csv` |
| Dataset source | [Air Quality Data in India — Kaggle](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india) |
| Rows | 29,531 |
| Columns | 16 |
| Cities | 26 |
| First date | 2015-01-01 |
| Last date | 2020-07-01 |

The source CSV contains daily city-level air-quality records. In the Power BI model, the `Date` field is converted to a Date data type; the city and AQI category fields are text; pollutant and AQI measurements are decimal numbers.

## Source columns

| Column | Project data type | Description |
|---|---|---|
| `City` | Text | Name of the Indian city associated with the record. |
| `Date` | Date | Date of the city-level observation. |
| `PM2.5` | Decimal number | Fine particulate matter measurement (particles with aerodynamic diameter up to 2.5 micrometres). |
| `PM10` | Decimal number | Particulate matter measurement (particles with aerodynamic diameter up to 10 micrometres). |
| `NO` | Decimal number | Nitric oxide measurement. |
| `NO2` | Decimal number | Nitrogen dioxide measurement. |
| `NOx` | Decimal number | Nitrogen oxides measurement, as represented in the source dataset. |
| `NH3` | Decimal number | Ammonia measurement. |
| `CO` | Decimal number | Carbon monoxide measurement. |
| `SO2` | Decimal number | Sulphur dioxide measurement. |
| `O3` | Decimal number | Ozone measurement. |
| `Benzene` | Decimal number | Benzene measurement. |
| `Toluene` | Decimal number | Toluene measurement. |
| `Xylene` | Decimal number | Xylene measurement. |
| `AQI` | Decimal number | Air Quality Index value recorded for the observation. |
| `AQI_Bucket` | Text | AQI category supplied in the source data (for example, Good, Satisfactory, Moderate, Poor, Very Poor, or Severe). |

> **Units note:** The CSV column names do not encode measurement units. Use the source dataset's documentation when stating units on report axes; do not infer units solely from the column names.

## AQI categories in the source data

The raw file contains 24,850 nonblank `AQI_Bucket` values and 4,681 blanks.

| AQI_Bucket | Records |
|---|---:|
| Moderate | 8,829 |
| Satisfactory | 8,224 |
| Poor | 2,781 |
| Very Poor | 2,337 |
| Good | 1,341 |
| Severe | 1,338 |
| **Total nonblank categories** | **24,850** |

## Notes for analysts

- `AQI` and `AQI_Bucket` are both blank on 4,681 rows in this dataset.
- A blank pollutant measurement means the source record has no value for that field; it should not automatically be interpreted as zero.
- The source period ends on 2020-07-01. The year 2020 is therefore a partial year in this dataset.
