# Global Air Pollution and Environmental Factors Analysis

## Project Overview

This project analyzes global air pollution data and various environmental indicators to understand the factors influencing Air Quality Index (AQI). The analysis includes data cleaning, exploratory data analysis (EDA), visualization, correlation analysis, outlier detection, and machine learning-based AQI prediction.

The objective is to identify pollution trends across countries and cities and examine the relationship between AQI and environmental factors such as PM2.5, PM10, deforestation, industrial growth, vehicle growth, environmental budgets, and life expectancy.

---

## Dataset

The dataset contains environmental and pollution-related indicators for multiple countries and cities, including:

* Country
* City
* AQI (Air Quality Index)
* PM2.5
* PM10
* Deforestation Rate (%)
* Afforestation Rate (%)
* Vehicle Increase (%)
* Industries Increase (%)
* Environmental Budget (Million USD)
* CO₂ Emissions
* Population Density
* Green Space Ratio (%)
* Average Life Expectancy Index

---

## Data Cleaning

The following preprocessing steps were performed:

* Examined dataset structure using:

  * `df.info()`
  * `df.shape`
  * `df.columns`
  * `df.describe()`
* Identified missing values and missing value percentages.
* Checked data quality issues.
* Handled missing values:

  * Median imputation for numerical columns.
  * Most frequent value imputation for categorical columns.
* Converted multiple object columns into numeric format.
* Replaced invalid values such as:

  * `Missing`
  * `#REF!`
  * Non-numeric entries
* Ensured data consistency before analysis and modeling.

---

## Exploratory Data Analysis

### Country and City Level Analysis

* Top 10 Countries by Average AQI
* Top 10 Cities by Average AQI
* Least Polluted Countries by AQI

### Pollution Analysis

* Average PM2.5 Levels by Country
* Average PM10 Levels by Country

### Correlation Analysis

* AQI vs PM2.5
* AQI vs PM10
* AQI vs Deforestation Rate
* AQI vs Vehicles Increase %
* AQI vs Industries Increase %

### Environmental Analysis

* Top 10 Countries by Environmental Budget
* AQI vs Average Life Expectancy Index

### Outlier Detection

* AQI Outlier Analysis using Boxplots

---

## Visualizations

The project includes the following visualizations:

### 1. Top 10 Countries by Average AQI

<img width="571" height="522" alt="image" src="https://github.com/user-attachments/assets/d8ac55e5-0fe6-4d69-ab9e-ea4ac144a412" />


### 2. Top 10 Cities by Average AQI

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/45a1d6e9-c35f-4b41-b317-eaf8978ba5e2" />


### 3. Least Polluted Countries

<img width="638" height="455" alt="image" src="https://github.com/user-attachments/assets/cf9e85d4-8725-4738-bab7-5ca98390b553" />


### 4. Average PM2.5 by Country

<img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/e061677a-4420-4b3f-b9fc-45b53563fdcf" />


### 5. Average PM10 by Country

<img width="580" height="455" alt="image" src="https://github.com/user-attachments/assets/f9de9218-9264-40a6-82ed-e590148efae8" />


### 6. Pollutant vs AQI Correlation Heatmap

<img width="515" height="435" alt="image" src="https://github.com/user-attachments/assets/8cc2002d-166a-42a1-8c0d-ad9ceff5669c" />


### 7. AQI Outlier Analysis

<img width="539" height="455" alt="image" src="https://github.com/user-attachments/assets/c6ab1787-ee8c-4b2b-af01-ca4e1a24c05e" />


### 8. PM2.5 vs AQI Relationship

<img width="603" height="455" alt="image" src="https://github.com/user-attachments/assets/ead25f4f-99e3-4e46-adbf-4d422264cd5a" />


### 9. AQI vs Life Expectancy Index

<img width="578" height="480" alt="image" src="https://github.com/user-attachments/assets/6e577b84-5103-458f-990b-ad85a7ced430" />


### 10. AQI vs Deforestation Rate

<img width="515" height="418" alt="image" src="https://github.com/user-attachments/assets/f28dafee-d9ef-405a-9670-767c7e2d6bf7" />


### 11. AQI vs Vehicles Increase %
<img width="515" height="418" alt="image" src="https://github.com/user-attachments/assets/d9882cb3-954a-4efa-885f-e5dcdff9ee5d" />


### 12. AQI vs Industries Increase %

<img width="515" height="418" alt="image" src="https://github.com/user-attachments/assets/74f11539-d7b7-4449-8a49-1d125fe9b7e6" />


### 13. Top 10 Countries by Environmental Budget

<img width="607" height="455" alt="image" src="https://github.com/user-attachments/assets/c9fe5f1c-d3bc-4591-9623-15739932f74d" />


### 14. Feature Importance Analysis

<img width="734" height="435" alt="image" src="https://github.com/user-attachments/assets/060ffb29-560e-4823-ab2a-d090eb9aa4a8" />


---

## Key Findings

* PM2.5 and PM10 were the strongest indicators associated with AQI.
* Several countries exhibited significantly higher AQI levels than others.
* AQI showed almost no linear relationship with:

  * Deforestation Rate
  * Vehicle Increase Percentage
  * Industries Increase Percentage
* Environmental budget allocation varied significantly across countries.
* Outlier analysis revealed extreme pollution observations in certain regions.
* Feature importance analysis identified the most influential variables for AQI prediction.

---

## Machine Learning Model

A Random Forest Regressor was used to predict AQI.

### Workflow

1. Feature Selection
2. Data Splitting (Train/Test)
3. Model Training
4. AQI Prediction
5. Performance Evaluation
6. Feature Importance Analysis

### Evaluation Metric

* R² Score

---

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## Project Structure

```text
Global-Air-Pollution-Analysis/
│
├── data/
│   └── dataset.csv
│
├── images/
│   ├── top_countries_aqi.png
│   ├── top_cities_aqi.png
│   ├── correlation_heatmap.png
│   ├── feature_importance.png
│   └── ...
│
├── notebooks/
│   └── Air_Pollution_Analysis.ipynb
│
├── README.md
└── requirements.txt
```

---

## Conclusion

This project provides a comprehensive analysis of global air pollution and environmental indicators. Through statistical analysis, visualization, and machine learning, it highlights important pollution patterns and evaluates factors that influence air quality across different countries and cities.

---

## Author

**Sonu Saini**

Data Analytics | Machine Learning | Python
