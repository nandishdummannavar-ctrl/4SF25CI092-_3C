# Google Play Store Data Analysis and Feature Engineering

## Project Overview
This project focuses on Exploratory Data Analysis (EDA) and Feature Engineering using the Google Play Store dataset.

The objective is to understand application characteristics, identify data quality issues, discover meaningful patterns and create useful features.

## Dataset Information
- Dataset: Google Play Store Dataset
- Format: CSV
- Domain: Mobile Applications
- Source: https://github.com/krishnaik06/playstore-Dataset

## Objectives
1. Load and understand the dataset using Pandas.
2. Identify and handle missing values and duplicates.
3. Perform univariate, bivariate and multivariate analysis.
4. Visualize application ratings, installations, prices and categories.
5. Create meaningful engineered features.
6. Document important observations.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Visual Studio Code

## Methodology

### 1. Dataset Understanding
Loaded the CSV dataset and inspected its dimensions, columns, data types and memory usage.

### 2. Data Cleaning
- Identified missing values.
- Checked duplicate records.
- Converted numerical columns into appropriate data types.
- Cleaned application size, price, reviews and installations.
- Handled missing numerical and categorical values.

### 3. Exploratory Data Analysis
Performed statistical analysis and created histograms, bar charts, box plots, scatter plots and correlation heatmaps.

### 4. Feature Engineering
Created 12 features:
- Is_Paid
- Install_Category
- Rating_Category
- Log_Reviews
- Log_Installs
- Price_Category
- Size_Category
- Review_Install_Ratio
- Popularity_Score
- Price_Per_1000_Installs
- Updated_Year
- Updated_Month

## Key Findings
The analysis investigates:
- Distribution of application ratings.
- Most common application categories.
- Free and paid application distribution.
- Relationships between ratings, reviews and installations.
- Application price patterns.
- Application update trends.

## Project Files
- googleplaystore.csv – Original dataset.
- Google_PlayStore_EDA.ipynb – Complete analysis notebook.
- cleaned_googleplaystore.csv – Cleaned dataset.
- processed_googleplaystore.csv – Dataset with engineered features.

## How to Run
1. Install Python.
2. Install the required libraries:
   `pip install pandas numpy matplotlib seaborn jupyter ipykernel`
3. Open the notebook in VS Code.
4. Select the Python kernel.
5. Run all notebook cells sequentially.

## Conclusion
This project demonstrates how real-world application data can be cleaned, explored and transformed using Python. Exploratory Data Analysis helps identify patterns and relationships, while Feature Engineering creates additional variables that improve the usefulness of the dataset for further analysis.

## Author
Nandeesh Bhimsi Dummannavar
