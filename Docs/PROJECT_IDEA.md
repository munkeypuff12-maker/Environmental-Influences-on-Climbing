# Project Idea: Bouldering and Historical Climate Analysis

## 1. Project Title

**Project Title:**

**Can Historical Climate Conditions Help Explain the Development of Outdoor Bouldering?**

---

## 2. Problem or Research Question

**Research Question:**

> To what extent are historical climate conditions associated with the number of first ascents of outdoor bouldering routes across different geographic regions between 1960 and 2025?

---

## 3. Why This Project Matters

**My Motivation:**

I chose this topic because I am interested in bouldering and wanted to investigate whether environmental conditions are associated with the development of climbing areas over time. Temperature, precipitation, and wind may influence outdoor climbing conditions and the accessibility of climbing locations. By combining historical climbing records with climate data, I can investigate whether these environmental variables are associated with the number of recorded first ascents across different regions.

---

## 4. Dataset

**Dataset Name:**

- OpenBeta Bouldering Route Dataset
- Copernicus ERA5 Historical Climate Dataset

**Dataset Sources:**

- OpenBeta
- Copernicus Climate Change Service (ERA5)

**Dataset Links:**

- https://openbeta.io/
- https://cds.climate.copernicus.eu/

**What does the dataset contain?**

The project combines bouldering route information with historical climate measurements from the United States and Canada. The original climbing dataset contained 82,754 bouldering routes, of which 4,616 had recorded first-ascent years. The climate dataset contains monthly temperature, wind, and precipitation measurements from 1960 to 2025. The final processed dataset contains 47,322 region-year records across 717 geographic regions.

- Number of rows: 47,322
- Number of columns: 9
- Important features: Temperature, wind speed, precipitation, latitude, longitude, and year.
- Target variable: `first_ascent_count`

---

## 5. What I Plan to Investigate

1. Are historical temperature, wind speed, and precipitation associated with the number of recorded bouldering first ascents?
2. Are geographic location and year more strongly associated with first-ascent counts than individual climate variables?
3. Which variables are most important to a Random Forest regression model?
4. Can climate and geographic information reliably predict the number of recorded first ascents in future years?

---

## 6. Planned Data Analysis

**Methods used:**

- [x] Data cleaning
- [x] Exploratory Data Analysis (EDA)
- [x] Data visualization
- [x] Descriptive statistics
- [x] Correlation analysis
- [ ] Classification
- [x] Regression
- [x] Machine learning
- [ ] Deep learning
- [x] Other: Data integration and historical climate analysis

**Main tools used:**

- Python
- Pandas
- NumPy
- Xarray
- Matplotlib
- Scikit-learn
- Google Colab

---

## 7. Machine Learning Plan

**Prediction Target:**

`first_ascent_count`

The number of recorded first ascents within a geographic region during a particular year.

**Input Features:**

- `temperature_c`
- `wind_speed`
- `precipitation_mm`
- `latitude`
- `longitude`
- `year`

**Models used:**

- [ ] Logistic Regression
- [ ] Decision Tree
- [ ] K-Nearest Neighbors
- [x] Random Forest
- [ ] Linear Regression
- [ ] Neural Network
- [x] Other: Dummy Regressor baseline model

---

## 8. How I Will Evaluate the Project

**Metrics used:**

1. Mean Absolute Error (MAE)
2. R² (coefficient of determination)
3. Random Forest feature importance

The Random Forest model was trained on data from 1960–2015 and evaluated on data from 2016–2025. Its performance was compared against a baseline model that predicted the training-set mean.

---

## 9. Expected Results

**My Prediction / Hypothesis:**

I initially expected historical climate conditions to have some association with bouldering development, particularly temperature and precipitation. I also expected geographic location and year to influence the number of recorded first ascents. I anticipated that a machine learning model might identify patterns among these variables that would not be immediately apparent through correlation analysis.

The completed analysis found very weak linear correlations between individual climate variables and recorded first-ascent counts. Although precipitation had the highest Random Forest feature importance, the model did not demonstrate reliable predictive performance.

---

## 10. Possible Challenges

**Possible Challenges:**

1. Incomplete historical climbing records: Only 4,616 of the 82,754 identified routes had recorded first-ascent years.
2. Geographic and recording bias: First-ascent documentation varies considerably between regions, and 41.33% of recorded first ascents occurred between 2020 and 2025.
3. Climate and geographic relationships: Climate conditions are associated with geographic location, making it difficult to isolate their individual relationships with climbing development.

---

## 11. Project Deliverables

- [x] Clean dataset or documented data source
- [x] Jupyter Notebook
- [x] Data visualizations
- [x] Data analysis
- [x] Machine learning model
- [x] Model evaluation
- [x] README.md
- [x] DATA_DOCUMENTATION.md
- [ ] Final report
- [ ] Final presentation

---

## 12. Simple Project Timeline

| Stage | Goal | Status |
|---|---|---|
| 1 | Select project idea and dataset | Completed |
| 2 | Understand and clean the data | Completed |
| 3 | Explore and visualize the data | Completed |
| 4 | Build baseline analysis/model | Completed |
| 5 | Improve and evaluate the model | Completed |
| 6 | Explain results and limitations | Completed |
| 7 | Complete GitHub documentation | Completed |
| 8 | Prepare final report and presentation | Remaining |

---

## 13. Mentor Review

**Student Name:** ____________________

**Date:** ____________________

**Mentor Comments:**

____________________________________

____________________________________

---

### Project Status

- [x] Idea proposed
- [x] Dataset approved
- [x] Project approved
- [x] Ready to begin
