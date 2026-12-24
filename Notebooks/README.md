# Bouldering Climate Analysis - Notebooks

## Overview

This folder contains the Jupyter notebook used to investigate the relationship between historical climate conditions and the development of outdoor bouldering across the United States and Canada.

## Files

### `bouldering_climate_analysis.ipynb`

A comprehensive notebook covering the data processing, exploratory analysis, and machine learning phases of the project.

1. **Setup & Initialization**
   - Import Python libraries
   - Configure the Google Colab environment
   - Mount Google Drive

2. **Phase 1: Bouldering Data Preparation**
   - Load OpenBeta climbing data
   - Filter for outdoor bouldering routes in the USA and Canada
   - Extract recorded first-ascent years
   - Calculate geographic region centroids

3. **Phase 2: Climate Data Preparation**
   - Load ERA5 climate data
   - Process temperature, wind speed, and precipitation
   - Convert climate measurements into appropriate units
   - Calculate annual regional climate averages

4. **Phase 3: Data Integration**
   - Match geographic regions to ERA5 grid points
   - Combine climate measurements with first-ascent records
   - Construct a region-year dataset

5. **Phase 4: Exploratory Data Analysis**
   - Calculate correlations between climate variables and first ascents
   - Examine geographic and temporal patterns
   - Visualize relationships between variables

6. **Phase 5: Machine Learning**
   - Train a Random Forest regression model
   - Compare predictions against a mean baseline
   - Evaluate performance using MAE and R²
   - Examine feature importance

7. **Phase 6: Data Reliability Analysis**
   - Calculate regional first-ascent recording coverage
   - Identify regions with more reliable historical records
   - Conduct a sensitivity analysis using six selected regions

8. **Phase 7: Results & Validation**
   - Visualize first ascents over time
   - Export the processed dataset
   - Calculate dataset file size and SHA-256 checksum

## How to Use

### Option 1: Google Colab (Recommended)

1. Upload the notebook to Google Colab.
2. Upload the OpenBeta data or mount Google Drive.
3. Download the ERA5 climate dataset from the Copernicus Climate Data Store.
4. Update file paths to match your Google Drive and Colab environment.
5. Run notebook cells sequentially from top to bottom.

### Option 2: Local Jupyter

1. Install the required dependencies.
2. Start Jupyter Notebook.
3. Open `bouldering_climate_analysis.ipynb`.
4. Update the data paths to point to your local files.
5. Run all cells sequentially.

## Data Requirements

The analysis uses two primary data sources:

- **OpenBeta:** Outdoor bouldering routes and recorded first-ascent information.
- **Copernicus ERA5:** Historical monthly climate measurements.

The original ERA5 files are approximately 13 GB and are not included in this repository.

The processed dataset is available at:

`data/processed/bouldering_climate_analysis.csv`

## Output

The notebook produces:

- **CSV dataset:** Integrated annual climate and bouldering first-ascent records.
- **PNG visualizations:** Correlation matrix, feature importance, and first-ascent trends.
- **Model evaluation:** MAE, R², and feature importance results.
- **SHA-256 checksum:** Used to verify the integrity of the processed dataset.

## Requirements

- Python 3
- pandas
- numpy
- matplotlib
- xarray
- h5netcdf
- scikit-learn

## Key Features

- **Reproducible:** Uses documented data sources and processing steps.
- **Comprehensive:** Covers data preparation, climate integration, statistical analysis, and machine learning.
- **Geographic:** Examines 717 regions across the USA and Canada.
- **Historical:** Investigates the period from 1960 to 2025.
- **Responsible:** Discusses incomplete first-ascent records, geographic bias, and limitations in predictive performance.

## Project Statistics

- Total bouldering routes: 82,754
- Recorded first ascents: 4,616
- Geographic regions: 717
- Final dataset: 47,322 rows and 9 columns
- Study period: 1960–2025

## Notes

The analysis does not establish that climate conditions cause changes in bouldering development.

Only approximately 5.6% of routes have recorded first-ascent years. Consequently, the results should be interpreted with caution.

The machine learning models demonstrate limited predictive performance, and the findings do not establish a strong relationship between historical climate conditions and recorded first ascents.
