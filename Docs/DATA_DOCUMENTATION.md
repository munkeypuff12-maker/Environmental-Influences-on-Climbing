# Dataset Documentation

## Dataset Name

Historical Bouldering First Ascents and Climate Conditions (1960–2025)

## Source

### Bouldering Data

- **Data provider:** OpenBeta
- **Website:** https://openbeta.io/
- **Data type:** Outdoor bouldering route information
- **Geographic coverage:** United States and Canada
- **Retrieval date:** November 19, 2026 (EST)

### Climate Data

- **Data provider:** Copernicus Climate Change Service
- **Dataset:** ERA5 Monthly Averaged Data on Single Levels
- **Website:** https://cds.climate.copernicus.eu/
- **Climate period:** 1960–2025
- **Spatial resolution:** 0.25° × 0.25°
- **Temporal resolution:** Monthly
- **Retrieval date:** December 13, 2026 (EST)

The bouldering and climate datasets were combined using geographic coordinates and annual time periods. Climate measurements were extracted for the geographic regions represented in the bouldering dataset.

## Files

| File | Purpose |
|---|---|
| `data/bouldering_climate_analysis.csv` | Processed dataset combining bouldering and climate information |
| `data/SHA256SUMS.txt` | SHA-256 checksum used to verify the processed CSV |
| `notebooks/bouldering_climate_analysis.ipynb` | Notebook containing data processing and analysis |
| `README.md` | Project overview and dataset summary |
| `DATA_DOCUMENTATION.md` | Dataset definitions, processing methods, validation results, and limitations |

## Dataset Size

- **Rows:** 47,322
- **Columns:** 9
- **Geographic regions:** 717
- **Years covered:** 1960–2025
- **Row meaning:** One geographic region in one year
- **Total bouldering routes identified:** 82,754
- **Routes with recorded first-ascent years:** 4,616
- **First-ascent year range:** 1961–2024
- **Missing values in final dataset:** 0
- **Region-year combinations with zero recorded first ascents:** 45,972
- **Average regional first-ascent coverage:** Approximately 12.63%

The dataset contains all region-year combinations, including years with zero recorded first ascents.

## Research Question

To what extent are historical climate conditions associated with the number of first ascents of outdoor bouldering routes across different geographic regions between 1960 and 2025?

The project investigates the relationship between historical climate conditions and recorded bouldering development. It also examines whether geographic location and year are more informative than individual climate variables.

## Feature Dictionary

| Column | Meaning | Unit or type | Role |
|---|---|---|---|
| `country` | Country containing the climbing region | Text | Geographic identifier |
| `region` | Geographic climbing region | Text | Geographic identifier |
| `year` | Year represented by the record | Year | Temporal predictor |
| `first_ascent_count` | Number of recorded first ascents in a region during a year | Integer | Target variable |
| `precipitation_mm` | Annual accumulated precipitation | Millimeters | Climate predictor |
| `temperature_c` | Annual average 2-meter temperature | Degrees Celsius | Climate predictor |
| `wind_speed` | Annual average approximate wind speed | Kilometers per hour | Climate predictor |
| `latitude` | Latitude of the geographic region | Decimal degrees | Geographic predictor |
| `longitude` | Longitude of the geographic region | Decimal degrees | Geographic predictor |

## Data Processing

### 1. Bouldering Data

The original OpenBeta dataset contained 82,754 bouldering routes across the United States and Canada.

Routes were filtered to include bouldering routes with recorded first-ascent years.

- Total routes: 82,754
- Routes with recorded first-ascent years: 4,616
- Geographic regions: 717
- Recorded first-ascent years: 1961–2024

First ascents were grouped by geographic region and year to calculate annual first-ascent counts.

### 2. Climate Data

ERA5 monthly climate measurements were extracted for the geographic regions represented in the bouldering dataset.

The following variables were used:

- `t2m`: 2-meter temperature
- `u10`: 10-meter eastward wind component
- `v10`: 10-meter northward wind component
- `tp`: Total precipitation

The monthly climate measurements were processed into annual regional values.

### 3. Temperature Conversion

ERA5 temperature measurements were originally recorded in Kelvin.

They were converted to Celsius using:

```python
temperature_c = t2m - 273.15
```

### 4. Wind Speed Calculation

Wind speed was calculated using the 10-meter U and V wind components:

```python
wind_speed = (u10**2 + v10**2)**0.5 * 3.6
```

The resulting values are expressed in kilometers per hour.

This is an approximation based on monthly mean wind components, rather than the true average of hourly wind-speed magnitudes.

### 5. Precipitation Conversion

ERA5 total precipitation was converted from meters to millimeters.

Monthly accumulated precipitation was calculated using:

```python
precipitation_mm = tp * 1000 * days_in_month
```

Annual precipitation was calculated by summing the monthly accumulated values.

### 6. Annual Aggregation

Monthly climate measurements were aggregated into annual regional values.

- Temperature: Day-weighted annual average.
- Wind speed: Day-weighted annual average.
- Precipitation: Annual accumulated total.

### 7. Final Dataset

The processed climate measurements were merged with the annual first-ascent counts using geographic region and year.

The final dataset contains:

- 717 geographic regions
- 66 years per region
- 47,322 total region-year records
- 9 columns
- No missing values

## Descriptive Statistics and Correlation Analysis

The correlations between recorded first-ascent counts and the main variables were calculated.

| Variable | Correlation with first-ascent count |
|---|---:|
| Temperature | -0.0132 |
| Wind speed | -0.0080 |
| Precipitation | 0.0099 |
| Latitude | 0.0256 |
| Longitude | -0.0457 |
| Year | 0.0982 |

The results indicate very weak linear correlations between individual climate variables and recorded first-ascent counts.

Temperature and latitude were strongly correlated with each other (-0.8196), indicating that geographic location and climate conditions are not completely independent.

Correlation does not establish causation.

## Predictive Modeling

A Random Forest regression model was used to examine the relative importance of climate conditions, geographic location, and year in predicting recorded first-ascent counts.

### Predictors

- `temperature_c`
- `wind_speed`
- `precipitation_mm`
- `latitude`
- `longitude`
- `year`

### Training and Testing

The dataset was divided chronologically:

- **Training period:** 1960–2015
- **Testing period:** 2016–2025

This allowed the model to be evaluated on later years rather than randomly selected observations.

### Model Results

| Model | Mean Absolute Error (MAE) | R² |
|---|---:|---:|
| Baseline model | 0.4308 | -0.0215 |
| Random Forest | 0.5561 | -0.0050 |

The Random Forest model had a slightly better R² score than the baseline but a worse MAE.

Both models had negative R² values, indicating poor predictive performance.

### Random Forest Feature Importance

| Variable | Feature importance |
|---|---:|
| Precipitation | 24.10% |
| Year | 19.66% |
| Wind speed | 19.49% |
| Longitude | 15.63% |
| Temperature | 14.52% |
| Latitude | 6.60% |

Precipitation had the highest relative feature importance.

Feature importance measures the model's relative reliance on each predictor. It does not represent the percentage of first ascents explained by that variable.

Because the model performed poorly, these rankings should be interpreted cautiously.

## Data Reliability Analysis

The original bouldering dataset contained 82,754 routes, but only 4,616 had recorded first-ascent years.

This represents approximately 5.6% of the identified routes.

Average regional first-ascent coverage was approximately 12.63%.

### First-Ascent Year Distribution

Recorded first ascents were heavily concentrated in recent years.

- Total recorded first ascents: 4,616
- First ascents recorded between 2020 and 2025: 1,908
- Percentage from 2020 onward: 41.33%

This concentration may reflect a combination of climbing development, increased popularity, and improved digital documentation.

It should not be interpreted as proof that actual bouldering development increased by the same amount.

### Reliable Region Analysis

A secondary analysis was conducted using regions that met both of the following conditions:

- At least 20 total bouldering routes.
- At least 50% recorded first-ascent coverage.

Six regions met these criteria:

| Region | Country | Coverage |
|---|---|---:|
| Yellowknife | Canada | 89.87% |
| Central Idaho | USA | 57.47% |
| Lake Palo Duro | USA | 97.62% |
| Sea to Sky (North of Whistler) | Canada | 75.51% |
| Shogomoc Cove | Canada | 76.92% |
| Sea to Sky (Squamish to Whistler) | Canada | 67.86% |

The filtered dataset contained 396 region-year records.

### Reliable Region Model Results

| Model | MAE | R² |
|---|---:|---:|
| Baseline model | 4.2120 | -0.0822 |
| Random Forest | 4.3400 | -0.0801 |

The smaller dataset also produced poor predictive results.

This analysis serves as a sensitivity check rather than evidence that the six regions represent all bouldering regions.

## Important Limitations

### 1. Incomplete First-Ascent Records

Only approximately 5.6% of the identified routes had recorded first-ascent years.

Missing first-ascent dates do not necessarily mean that routes were established during a different period.

### 2. Geographic Coverage

The 717 geographic regions have varying levels of recorded first-ascent coverage.

Some regions have substantially more complete records than others.

### 3. Recent Recording Bias

Approximately 41.33% of recorded first ascents occurred between 2020 and 2025.

This may reflect changes in climbing popularity, route development, and documentation practices.

### 4. Climate and Geographic Relationships

Climate variables can be strongly associated with geographic location.

For example, temperature and latitude had a correlation of approximately -0.82.

This makes it difficult to isolate the independent relationship between climate and bouldering development.

### 5. Predictive Performance

The Random Forest model did not outperform the baseline model in terms of MAE.

Its negative R² score also indicates that it did not provide reliable predictions.

### 6. Feature Importance

Feature importance does not establish causation or demonstrate that a variable directly influences first-ascent development.

### 7. Climate Representation

Annual regional climate averages may not capture seasonal climbing conditions or short-term weather patterns that influence when outdoor bouldering takes place.

### 8. Geographic and Historical Factors

Bouldering development may also be influenced by accessibility, population, climbing popularity, land ownership, rock quality, and local climbing communities.

These factors were not directly measured in the final dataset.

## Validation Checks

Before using the dataset, confirm the following:

- [ ] The CSV opens successfully with Pandas.
- [ ] The dataset contains 47,322 rows and 9 columns.
- [ ] All nine expected columns are present.
- [ ] The dataset covers 717 geographic regions.
- [ ] The year range is 1960–2025.
- [ ] The final dataset contains no missing values.
- [ ] The sum of `first_ascent_count` equals 4,616.
- [ ] Region-year combinations with no recorded ascents are represented by zero.
- [ ] The SHA-256 checksum matches `SHA256SUMS.txt`.

## Example Loading Code

```python
import pandas as pd

DATA_PATH = "data/bouldering_climate_analysis.csv"

df = pd.read_csv(DATA_PATH)

print("Dataset shape:", df.shape)

print(df.head())

print(df.info())

print("Total recorded first ascents:",
      df["first_ascent_count"].sum())

print("Number of geographic regions:",
      df["region"].nunique())
```

## Citation and Attribution

The original data sources should be cited in any research paper or publication using this dataset.

- OpenBeta: https://openbeta.io/
- Copernicus Climate Data Store: https://cds.climate.copernicus.eu/
- ERA5 documentation: https://confluence.ecmwf.int/display/CKB/ERA5%3A+data+documentation

Record the retrieval dates of both original datasets and preserve the processed dataset and associated documentation so that the analysis can be understood and reproduced.
