# MSDS-401: Stats with R Project

## 🦠 Analysis of European COVID-19 Data in R
This repository contains the code and analysis for a final project for a graduate-level statistics course. The project explores a dataset of daily COVID-19 cases and deaths in countries belonging to the European Union (EU) and European Economic Area (EEA).

**Project Objective**
The goal of this analysis was to apply a range of statistical techniques to uncover trends and relationships within the COVID-19 dataset. The project demonstrates a complete data analysis workflow, from data cleaning and exploration to modeling and interpretation.

### 📊 Dataset

The data was sourced directly from the European Centre for Disease Prevention and Control (ECDC).

Source: Data on the daily number of new reported COVID-19 cases and deaths by EU/EEA country

### 📈 Analysis Workflow

The analysis was conducted in R and followed these key steps:

1. Data Cleaning & Feature Engineering: Raw data was loaded and cleaned. New features such as incidence_rate (cases per 100k people) and fatality_rate (deaths per 100k people) were created to allow for standardized comparisons between countries.

2. Exploratory Data Analysis (EDA): Visualizations were created using ggplot2 to identify trends, patterns, and distributions in the data over time and across countries.

3. Inferential Statistics: A two-sample t-test was performed to determine if there was a statistically significant difference in the mean fatality rates between Portugal and Sweden.

4. Correlation Analysis: The relationship between daily incidence rates and fatality rates was quantified using Kendall's rank correlation, a non-parametric method chosen due to the data's distribution.

5. Linear Regression Modeling: A multiple linear regression model was built to predict the total number of COVID-19 cases in a country based on its population, population density, and GDP per capita.

### 🛠️ Technologies Used
**Language: R**

Key R Packages:

- dplyr for data manipulation

- ggplot2 for data visualization

- lubridate for date handling

- Hmisc for statistical analysis