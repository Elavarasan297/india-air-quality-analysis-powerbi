# 🇮🇳 India Air Quality Analysis | Power BI

An end-to-end data analytics project exploring historical air pollution across 26 Indian cities from 2015 to 2020 using Power BI, Power Query, DAX and Python.

## 📌 Project Overview

Air pollution is a major environmental challenge in India. This project analyses historical air quality measurements to identify pollution patterns, compare different cities and understand changes in air quality over time.

The project uses interactive Power BI dashboards to present meaningful insights through visualizations, KPIs and analytical comparisons.

## 🎯 Project Objectives

- Analyse historical air quality across 26 Indian cities.
- Compare pollution levels between cities.
- Investigate monthly and yearly AQI trends.
- Analyse major air pollutants such as PM2.5, PM10, NO2 and CO.
- Understand AQI category distributions.
- Investigate missing values and potential outliers.
- Build interactive dashboards using Power BI.

## 📊 Dataset Information

| Property | Description |
|---|---|
| Dataset | Air Quality Data in India |
| Source | Kaggle |
| File | city_day.csv |
| Total Records | 29,531 |
| Total Columns | 16 |
| Number of Cities | 26 |
| Starting Date | 01 January 2015 |
| Ending Date | 01 July 2020 |

**Dataset Source:** [Air Quality Data in India – Kaggle](https://www.kaggle.com/datasets/rohanrao/air-quality-data-in-india)

The dataset contains city-wise daily air pollution measurements, including particulate matter, gases and Air Quality Index (AQI).

## 🛠️ Technologies Used

- Python
- Pandas
- Power BI Desktop
- Power Query
- DAX
- Git and GitHub

## 🧹 Data Preparation

The project includes:

- Dataset exploration and structural analysis using Python and Pandas.
- Data type verification and transformation using Power Query.
- Missing-value analysis.
- City-wise missing-value investigation.
- Statistical analysis using mean, median and skewness.
- Potential outlier identification using the IQR method.
- Date dimension and city dimension creation.
- Star Schema data modelling.

Missing measurements are preserved rather than automatically replaced with zero. Potential outliers are investigated without blindly deleting observations.

## 📐 Data Model

The Power BI semantic model follows a Star Schema design.

**Fact Table:**
- FactAirQuality

**Dimension Tables:**
- DimDate
- DimCity

Relationships connect the dimension tables to the fact table using one-to-many relationships.

## 📈 Power BI Dashboards

The project contains five interactive dashboard pages.

### 1. India Air Quality Overview

Provides an overall summary of air quality across Indian cities.

Key components:
- Total records and cities.
- Average AQI.
- Average PM2.5 and PM10.
- AQI category distribution.
- Monthly AQI trends.
- Top polluted cities.

![India Air Quality Overview](screenshots/01_overview.png)

### 2. City-wise Air Quality Analysis

Compares air quality across different Indian cities.

Key components:
- Top 10 most polluted cities.
- 10 cities with the lowest average AQI.
- City-wise PM2.5 and PM10 comparison.
- City ranking summary.

![City-wise Analysis](screenshots/02_city_analysis.png)

### 3. Pollution Trends Analysis

Investigates historical pollution patterns.

Key components:
- Year-wise AQI comparison.
- Monthly AQI trends.
- Pollutant trends over time.
- Year-over-Year AQI analysis.

![Pollution Trends](screenshots/03_pollution_trends.png)

### 4. Pollutant Analysis

Provides insights into major air pollutants.

Key components:
- PM2.5 analysis.
- PM10 analysis.
- NO2 analysis.
- CO analysis.
- City-wise pollutant comparisons.

![Pollutant Analysis](screenshots/04_pollutant_analysis.png)

### 5. Data Quality and Coverage

Investigates the completeness and quality of the dataset.

Key components:
- Missing-value distribution.
- City-wise missing-value analysis.
- Data completeness.
- Potential outlier investigation.

![Data Quality](screenshots/05_data_quality.png)

## 📊 Key Analytical Findings

- The dataset contains 29,531 records from 26 Indian cities.
- Xylene has approximately 61.32% missing values.
- PM10 has approximately 37.72% missing values.
- CO has a strongly right-skewed distribution.
- Mumbai has the highest missing AQI count among the investigated cities.
- The overall average AQI is approximately 166.46.

These findings describe the historical dataset, not current air quality conditions.

## 📂 Project Structure

```text
India-Air-Quality-Analysis/
│
├── PowerBI/
│   ├── Power BI project files
│
├── screenshots/
│   ├── 01_overview.png
│   ├── 02_city_analysis.png
│   ├── 03_pollution_trends.png
│   ├── 04_pollutant_analysis.png
│   └── 05_data_quality.png
│
├── data/
│   └── README.md
│
├── docs/
│
└── README.md
```

## 🚀 How to Explore This Project

1. Clone or download this repository.
2. Install Power BI Desktop.
3. Download the original dataset from the Kaggle source.
4. Configure the CSV data source if required.
5. Open the `.pbip` project using Power BI Desktop.
6. Refresh the data if prompted.
7. Explore the interactive dashboard pages.

## 👨‍💻 Author

**Elavarasan R**

B.Sc. Computer Science Graduate | Aspiring Data Analyst

- GitHub: [Elavarasan297](https://github.com/Elavarasan297)
- LinkedIn: https://www.linkedin.com/in/elavarasan-r-60560841a/

## 📌 Disclaimer

This project uses historical air quality data from 2015 to 2020 for educational and analytical purposes. The findings should not be interpreted as current air quality measurements.

Dataset redistribution is subject to the original dataset's licensing and terms.

---
*If you find this project useful, feel free to explore the repository and share your feedback!*