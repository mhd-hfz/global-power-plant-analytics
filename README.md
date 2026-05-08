# Global Power Plant Analytics and Predictive Modeling
## Project Overview
This project provides a comprehensive analysis of global energy production by integrating a Python-based machine learning pipeline with an interactive Power BI dashboard. The objective was to transform raw historical data into a predictive tool for forecasting global energy trends through 2031.

## Data Source and Preparation

* **Source Data:** The raw dataset was sourced from the World Resources Institute Global Power Plant Database (`https://github.com/wri/global-power-plant-database/blob/master/output_database/global_power_plant_database.csv`).

* **Data Cleaning & Engineering:** The raw data underwent extensive cleaning in Python and Power Query. This involved handling missing values, standardizing fuel categories, and validating geographical coordinates to ensure a 100% data quality rate for capacity and location metrics.

* **Predictive Modeling:** Using the cleaned dataset, I implemented a machine learning model to predict energy generation outputs for the next five years (2027–2031). These forecasts were exported as output.csv to drive the longitudinal analysis in Power BI.

## Technical Implementation Details
**Power BI & DAX (Data Analysis Expressions)**
I utilized advanced DAX to create dynamic measures and KPIs that allow for real-time analysis across the 5-year forecast period. Key DAX implementations include:

* **Efficiency Ratio:** A calculated measure used to benchmark plant performance across different fuel types.

* **Year-over-Year (YoY) Growth:** Time-intelligence logic used to calculate the rate of change in predicted generation compared to historical years.

* **Relational Modeling:** Developed a Star Schema architecture using a central YearReference dimension table. This table includes custom DAX columns for YearDate (to enable continuous trend lines) and Status (to distinguish between "Historical" and "AI Forecast" data).

**Automated ETL Pipeline**
The Power Query pipeline was designed for reproducibility, featuring:

* **Attribute Unpivoting:** Transforming wide-format historical generation data into a long-format structure suitable for time-series analysis.

* **Data Type Standardization:** Ensuring consistency across Capacity (MW), Generation (GWh), and categorical fields.

* **Conditional Logic:** Custom columns created to categorize plants by renewable vs. non-renewable status.

## Repository Structure
* `global_power_plant.pbix`: The interactive report.

* `EDA_and_Modeling.ipynb`: Documenting the predictive scripts and data cleaning.

* /data: Contains the cleaned output.csv with 5-year projections.

* /images: Contains screenshots of the ETL pipeline, Star Schema model view, and the Data Quality Audit results.

Usage
Open `global_power_plant.pbix` to explore the interactive map and production trends.

Review `EDA_and_Modeling.ipynb` to see the statistical methods used for the 5-year forecast.