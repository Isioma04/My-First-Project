Global Climate Change Analysis
Project Overview
This project analyzes global climate change trends using publicly available datasets on CO2 emissions, temperature anomalies, and extreme weather events. The goal is to explore the relationships between these indicators, identify geographical variations and potential climate risks, and discuss the implications for equitable climate action.

Data Sources
The project utilizes the following data sources:

CO2 Emissions Data: Obtained from Our World in Data. The dataset contains historical and recent data on CO2 emissions by country and various regions.
Source URL: https://raw.githubusercontent.com/owid/co2-data/master/owid-co2-data.csv
Temperature Anomaly Data: (Placeholder/Dummy Data) For demonstration purposes, a small dummy dataset is used. In a real-world scenario, this would be replaced with comprehensive global temperature anomaly data (e.g., from NOAA, NASA GISS).
Extreme Weather Events Data: (Placeholder/Dummy Data) For demonstration purposes, a small dummy dataset is used. In a real-world scenario, this would be replaced with comprehensive data on extreme weather events and their impacts (e.g., from EM-DAT, NOAA).
Analysis
The analysis covers several key areas:

Data Loading and Exploration: Loading the datasets and performing initial exploration to understand their structure, content, and identify missing values.
Data Cleaning and Preprocessing: Handling missing values through imputation (forward and backward fill, filling with 0 where appropriate) and ensuring consistent data types (e.g., converting 'year' to datetime objects).
Data Integration: Merging the CO2 emissions, temperature anomaly, and extreme weather events data based on 'country' and 'year' to create a unified dataset for analysis.
Exploratory Data Analysis (EDA):
Analyzing trends of global CO2 emissions over time.
Examining the distribution of CO2 emissions across countries.
Investigating the relationship between CO2 emissions and GDP.
Advanced Analytics:
Performing time series decomposition on global CO2 emissions to identify trend, seasonality, and residuals.
Calculating the correlation matrix between key climate indicators (CO2, temperature anomaly, extreme event count, economic damage).
Conducting regression analysis to model the relationship between CO2 emissions and GDP.
Visualization: Creating interactive visualizations using Plotly to illustrate:
CO2 emissions over time for selected countries.
Top 20 countries by CO2 emissions in a recent year.
Geographical distribution of CO2 emissions per capita, temperature anomalies, and extreme weather events on world maps.
Climate Risk and Vulnerability Identification: Identifying regions and countries with potentially higher climate risk based on high CO2 emissions per capita and reported impacts from extreme weather events (acknowledging data limitations).
Comparison of Per Capita Emissions and Historical Contributions: Discussing the disparities in per capita and historical cumulative emissions and their implications for equitable climate action.
Streamlit Application
A Streamlit application (app.py) is developed to provide an interactive interface for exploring the climate data and visualizations.

Features
Select a country and year range to view country-specific CO2 emissions and GDP relationships.
View global climate trends, including CO2 emissions over time, distribution across countries, and top emitters.
Explore geographical variations of CO2 emissions per capita, temperature anomalies, and extreme weather events on interactive maps.
How to Run the Streamlit App
Clone the Repository (if applicable) or have the app.py file: Ensure you have the app.py file and the necessary data loading logic (as implemented in the notebook).
Install Dependencies: Make sure you have the required libraries installed. You can install them using pip:
!streamlit run app.py &>/dev/null&

[ ]
!streamlit run app.py &>/dev/null&
