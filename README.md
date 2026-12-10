# Bangladesh Air Quality Analysis

**Shahriar Sarker Abid**

An exploratory data analysis of air quality in Bangladesh using Python and Google Colab. The project compares AQI over time and across locations, and looks at its relationship with PM2.5 and PM10.

[View the notebook](Bangladesh_Air_Quality_Analysis.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/SORA-Pixel/Bangladesh-Air-Quality-Analysis/blob/main/Bangladesh_Air_Quality_Analysis.ipynb)

## Data

The project uses two files:

- `AQI Bangladesh.csv`: hourly air quality records, including AQI, pollutant readings, dates and location information.
- `cities.csv`: a reference list of location names and coordinates.

The original AQI file contains 3,193,198 records across 103 named locations. After selecting a common date range and removing two repeated location series, the analysis uses 2,928,192 records across 101 locations, from 4 August 2022 to 23 November 2025.

## Analysis

The notebook checks missing values, duplicate rows and negative readings, then uses averages and graphs to explore patterns. It includes annual, monthly and seasonal comparisons, location comparisons, and correlations between particulate matter and AQI.

The main comparisons use 2023 and 2024 because both are complete calendar years. A separate check examines how counting repeated location series only once affects the overall location average.

## Findings

- Average AQI was 106.62 in 2023 and 107.01 in 2024.
- Winter had the highest seasonal average AQI and monsoon the lowest in both comparison years.
- For 2023–2024 combined, Rajshahi had the highest location average at 125.27, while Bandarban had the lowest at 67.20.
- PM2.5 and PM10 both showed positive correlations with AQI.
- Counting each identical PM2.5, PM10 and AQI series once changed the mean of the location averages from 106.81 to 106.19.

## Tools

Python, Pandas, Matplotlib, Seaborn and Google Colab.

## How to run

The saved tables and charts can be viewed directly in the notebook on GitHub.

1. Open the notebook in Google Colab using the link above.
2. Upload `AQI Bangladesh.csv` and `cities.csv` through the Files panel and wait for both uploads to finish.
3. Select **Runtime → Run all** to run the cells in order.

The CSV files are not included in this repository. Both are needed to rerun the analysis.

## Limitations

The data contains missing values and repeated location readings. The original data publisher, measurement units and exact AQI calculation method are unverified. These results describe the supplied dataset; they do not establish causes or provide a population-weighted national average.
