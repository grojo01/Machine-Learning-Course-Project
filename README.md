# Machine-Learning-Course-Project

This project was part of the machine learnig course I took. One of my first programming projects in general.

# Forecast of Household Energy Consumption and PV-Production

The objective is to predict household energy consumption and photovoltaic (PV) generation using Machine Learning models.  

### Project Overview
The energy transition requires precise management of supply and demand. This project investigates how historical consumption and production data can be used to forecast future trends. Data from the European CoSSMic project (Konstanz region, Germany) was utilized for this purpose.  
### Core Objectives:
- **Consumption Forecast:** Predicting the energy demand of a household based on time-series features.  
- **PV Generation Forecast:** Predicting solar power production.  
- **Analysis:** Identifying the most important influence factors (features) for the models.  
### Data Source
The data is sourced from the Open Power System Data (OPSD) platform. (https://open-power-system-data.org/)
- **Source:** Household Data (2020-04-15).  
- **Scope:** Time series from 2014 to 2019 for a specific household ("House 4").
- **Features:** Grid import, grid export, and cumulative PV generation.  
- **Calculated Target Variable:** consumption = grid_import + pv_generation - grid_export.  

### Technologies & Libraries
The project was implemented in Python using the following libraries:  
- **Pandas & NumPy:** Data manipulation and cleaning.  
- **Matplotlib:** Visualization of time series and results.  
- **Scikit-Learn:** Metrics (MAE, MSE, R²) and data splitting.  
- **XGBoost:** Primary algorithm used for the regression models.  

### Workflow
- **Data Cleaning:** Converting cumulative meter readings into hourly differential values, handling time zones (Europe/Berlin), and removing null values.  
- **Feature Engineering:** Extracting time features from timestamps (hour, day of week, month, day of year).  
- **Modeling:** Training XGBoost regressors for both consumption and PV production.
- **Evaluation:** Comparing predictions with actual values using statistical error measures. 
- 
### Key Insights
- **Consumption Model:** Energy consumption is highly irregular. Predictive accuracy could be improved by adding features like outdoor temperature (for heat pumps) or behavior patterns (EV charging cycles).  
- **PV Model:** Solar production correlates extremely strongly with Global Tilt Irradiance (GTI). This forecast is significantly more stable than the consumption forecast.  
- **ML Potential:** Weather forecasts are the critical factor for precise PV validation.