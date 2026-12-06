# Flight Price Prediction – Exploratory Data Analysis and Feature Engineering

## Project Overview
This project focuses on performing Exploratory Data Analysis (EDA) and Feature Engineering on flight price datasets using Python and Pandas.

The Business and Economy datasets are combined to analyze flight prices and identify useful patterns.

## Dataset Files
- `business.csv` – Business class flight data
- `economy.csv` – Economy class flight data

## Tasks Performed

### Task 1: Data Loading and Inspection
- Loaded Business and Economy datasets.
- Combined both datasets.
- Inspected rows, columns, data types and statistical summaries.

### Task 2: Data Quality Checks
- Checked missing values.
- Identified and removed duplicate records.
- Inspected inconsistent values.
- Examined possible outliers.

### Task 3: Exploratory Data Analysis
- Analyzed flight price distribution.
- Compared prices across airlines.
- Analyzed source and destination cities.
- Studied number of stops.
- Examined departure and arrival times.
- Analyzed journey months and flight durations.
- Created visualizations including histograms, box plots, bar graphs and a correlation heatmap.

### Task 4: Date and Time Feature Engineering
- Extracted journey day, month and year.
- Extracted departure hour and minute.
- Extracted arrival hour and minute.

### Task 5: Data Transformation
- Converted stops into numerical values.
- Converted flight duration into minutes.
- Checked missing and invalid values.

### Task 6: One-Hot Encoding
- Applied one-hot encoding to categorical columns.
- Kept flight price as the target variable.

### Task 7: Final Validation and Export
- Validated the final dataset.
- Checked missing values and data types.
- Separated input features and target variable.
- Exported the final dataset as a CSV file.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Files
- `business.csv`
- `economy.csv`
- `flight_price_assignment.ipynb`
- `final_flight_dataset.csv`

## Output
The final cleaned and feature-engineered dataset is saved as `final_flight_dataset.csv`.

## Conclusion
This project demonstrates data cleaning, exploratory data analysis, feature engineering and one-hot encoding to prepare flight price data for further analysis and prediction.