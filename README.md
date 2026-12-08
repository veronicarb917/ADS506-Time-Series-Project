# ADS506 Time Series Project  

## Project Overview 
This project applies time series forecasting to predict monthly pothole repair demand in the City of San Diego using historical service requests from the Get It Done program and precipitation data from the National Oceanic and Atmospheric Administration (NOAA).

Pothole repair requests exhibit strong annual seasonality, with significant surges during the winter months. However, the magnitude and timing of these peaks vary from year to year, making maintenance planning and resource allocation challenging.

## Business Objective 
Develop a reliable 12-month forecasting model to support data-driven decision-making.

- Repair crew capacity planning and seasonal staffing.
- Annual budgeting and resource allocation.
- Procurement of road repair materials.
- Contractor agreements and contingency planning.
- Mitigation of repair backlogs and response delays.

## Team 
Veronica Burke  
Megan Lee   
Katia Paredes 

## Data 
- [Get It done Program - Pothole Repair Requests, City of San Diego.](https://data.sandiego.gov/datasets/get-it-done-potholes/)

- [NOAA - National Centers for Environmental Information](https://www.ncei.noaa.gov/access/past-weather/)

The analysis spans June 2016 to October 2026. Unique service requests were grouped by month to better reflect reported maintenance demand and avoid overestimating workload due to duplicate reports.

## Methodology 
- Data cleaning, preprocessing, and monthly aggregation.
- Exploratory data analysis and seasonal decomposition (STL).
- Investigation of precipitation as an external predictor.
- Analysis of repair lead times and outstanding case backlogs.
- Development and comparison of forecasting models:
  - Seasonal Naïve (benchmark)
  - Exponential Smoothing (ETS)
  - Time Series Linear Models (TSLM)
  - Seasonal ARIMA
  - Ensemble models
- Model evaluation using a 12-month holdout validation period and rolling-origin time series cross-validation.
- Evaluation of point forecast accuracy and prediction intervals

## Key Findings

- Pothole repair demand exhibits strong annual seasonality, with substantial variability during winter months
- Historical request patterns alone do not accurately anticipate unusually high winter demand
- Incorporating precipitation improves forecasting performance
- A TSLM incorporating trend, seasonality, and precipitation was selected as the final model, balancing forecast accuracy with the availability of prediction intervals
- Despite improvements in repair lead times, the outstanding case backlog remains a persistent operational challenge

## Tools and Technologies
- R
- tidiverse
- fpp3 
- ggplot2

