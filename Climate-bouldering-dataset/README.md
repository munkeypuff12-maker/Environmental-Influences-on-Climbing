# Bouldering and Historical Climate Analysis Dataset

This repository contains a processed climate and bouldering dataset for the research project **The Relationship Between Historical Climate Conditions and First Ascents of Outdoor Bouldering Routes**.

The project investigates whether historical temperature, wind speed, and precipitation are associated with the number of recorded first ascents across geographic regions in the United States and Canada.

## Quick facts

- **Research period:** 1960–2025
- **Retrieval date:** 12/13, 2026 (EST)
- **CSV size:** approximately 5.22 MB
- **Bouldering data source:** OpenBeta
- **Climate data source:** Copernicus ERA5
- **Geographic coverage:** United States and Canada
- **Total bouldering routes identified:** 82,754
- **Routes with recorded first-ascent years:** 4,616
- **Geographic regions:** 717
- **Final dataset rows:** 47,322
- **Final dataset columns:** 9
- **One row represents:** One geographic region in one year
- **First-ascent year range in the source data:** 1961–2024

The dataset combines historical bouldering first-ascent records with annual climate measurements extracted from ERA5.

The original sources may change over time. A later download may contain different route counts, first-ascent records, or climate measurements.

## Files

- `data/bouldering_climate_analysis.csv`: Processed dataset used for the analysis.
- `README.md`: Dataset description, variable definitions, methodology, and usage instructions.

## Research question

**To what extent are historical climate conditions associated with the number of first ascents of outdoor bouldering routes across different geographic regions between 1960 and 2025?**

The project examines whether climate variables are associated with bouldering development and compares their importance with geographic location and year.

## Data sources

### OpenBeta

OpenBeta provides climbing route information, including geographic locations and recorded first-ascent years.

The dataset initially contained 82,754 bouldering routes across the United States and Canada.

Only 4,616 routes had recorded first-ascent years. These records were used to calculate the annual number of first ascents for each geographic region.

### Copernicus ERA5

ERA5 is a global climate reanalysis dataset provided by the European Centre for Medium-Range Weather Forecasts (ECMWF).

Monthly climate measurements from 1960 through 2025 were extracted for the geographic regions represented in the bouldering dataset.

The following climate variables were used:

- 2-meter temperature
- 10-meter wind components
- Total precipitation

Monthly measurements were aggregated into annual regional climate values.

## Data dictionary

| Column | Meaning | Unit or type |
|---|---|---|
| `country` | Country containing the climbing region | Text |
| `region` | Geographic climbing region | Text |
| `year` | Year represented by the record | Year |
| `first_ascent_count` | Number of recorded first ascents in that region and year | Integer |
| `precipitation_mm` | Annual accumulated precipitation | Millimeters |
| `temperature_c` | Annual average 2-meter temperature | Degrees Celsius |
| `wind_speed` | Annual average approximate wind speed | Kilometers per hour |
| `latitude` | Latitude of the geographic region | Decimal degrees |
| `longitude` | Longitude of the geographic region | Decimal degrees |

Each row represents one region-year combination. Region-years without recorded first ascents are included with a `first_ascent_count` of 0.

## Climate data processing

The ERA5 monthly data were processed into annual measurements.

- **Temperature:** Converted from Kelvin to degrees Celsius by subtracting 273.15.
- **Wind speed:** Calculated from the 10-meter U and V wind components using the formula:

  `sqrt(u10² + v10²) * 3.6`

- **Precipitation:** Converted from meters to millimeters and aggregated into annual totals.
- **Annual aggregation:** Temperature and wind speed were calculated using day-weighted monthly averages. Precipitation was summed across the months of each year.

Wind speed is an approximation calculated from monthly mean wind components, rather than the true average of hourly wind-speed magnitudes.

## Load the data

From the project repository root:

```python
import pandas as pd

data_path = "data/bouldering_climate_analysis.csv"

df = pd.read_csv(data_path)

print(df.shape)
print(df.head())
print(df.info())
```

You can also examine the number of first ascents by year:

```python
yearly_ascents = df.groupby("year")["first_ascent_count"].sum()

print(yearly_ascents)
```

Examine average climate conditions:

```python
print(
    df[[
        "temperature_c",
        "wind_speed",
        "precipitation_mm"
    ]].describe()
)
```

## Analysis and modeling

The project uses correlation analysis and a Random Forest regression model to investigate relationships between climate conditions, geographic location, year, and recorded first-ascent counts.

The Random Forest model uses:

- Temperature
- Wind speed
- Precipitation
- Latitude
- Longitude
- Year

The model is trained using data from 1960–2015 and tested using data from 2016–2025.

### Model results

| Model | Mean Absolute Error (MAE) | R² |
|---|---:|---:|
| Baseline model | 0.4308 | -0.0215 |
| Random Forest | 0.5561 | -0.0050 |

The Random Forest model did not outperform the baseline model in terms of MAE. Both models had negative R² values, indicating poor predictive performance.

### Random Forest feature importance

| Variable | Feature importance |
|---|---:|
| Precipitation | 24.10% |
| Year | 19.66% |
| Wind speed | 19.49% |
| Longitude | 15.63% |
| Temperature | 14.52% |
| Latitude | 6.60% |

Feature importance represents the model's relative reliance on each variable. It does not represent the percentage of first ascents explained by that variable.

## Data reliability and limitations

Several limitations should be considered when interpreting the results.

- Only 4,616 of the 82,754 identified bouldering routes had recorded first-ascent years.
- This means approximately 5.6% of the identified routes had recorded first-ascent dates.
- Regional coverage varied considerably, with an average recorded first-ascent coverage of approximately 12.63%.
- First-ascent records were heavily concentrated in recent years. 1,908 of the 4,616 recorded first ascents (41.33%) occurred between 2020 and 2025.
- Missing first-ascent dates do not necessarily mean that a route was established in a different period. They may reflect incomplete historical documentation.
- Climate conditions do not independently determine whether a bouldering route is developed.
- The Random Forest model had poor predictive performance, so feature importance should be interpreted cautiously.

A secondary analysis was conducted using six regions with at least 20 routes and at least 50% recorded first-ascent coverage. This smaller dataset contained 396 region-year records. Its predictive performance was also poor.

## Conclusion

The analysis found weak linear correlations between individual climate variables and recorded first-ascent counts.

Although precipitation had the highest feature importance in the Random Forest model, the model did not demonstrate reliable predictive performance.

The results do not provide strong evidence of a relationship between historical climate conditions and recorded bouldering first ascents. However, incomplete first-ascent records and uneven geographic coverage limit the conclusions that can be drawn.

The findings should therefore be interpreted as an exploratory investigation rather than evidence that climate has no influence on bouldering development.

## Official documentation

- OpenBeta: https://openbeta.io/
- OpenBeta GitHub repository: https://github.com/OpenBeta
- Copernicus Climate Data Store: https://cds.climate.copernicus.eu/
- ERA5 documentation: https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation

When writing the research paper, cite OpenBeta and the Copernicus ERA5 dataset as the original data sources.
