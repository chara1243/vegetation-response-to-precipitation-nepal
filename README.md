# Vegetation Response to Precipitation

## Overview

This project analyses the relationship between vegetation dynamics and precipitation using Google Earth Engine and Python.

The workflow evaluates the response of vegetation to precipitation variability using MODIS NDVI and GPM IMERG monthly precipitation data.

## Objectives

- Analyse the relationship between NDVI and precipitation.
- Evaluate spatial variations in vegetation response.
- Investigate delayed vegetation responses to precipitation.
- Identify the strongest precipitation response period using lagged correlation analysis.

## Data Sources

| Dataset | Source | Variable |
|---|---|---|
| MODIS MOD13Q1 | NASA | NDVI |
| GPM IMERG V07 | NASA | Precipitation |

## Study Period

2010–2025

## Tools and Libraries

- Python
- Google Colab
- Google Earth Engine
- geemap
- xarray
- xee
- Matplotlib

## Methodology

1. Authenticate and initialize Google Earth Engine.
2. Define the study area using an interactive map.
3. Retrieve monthly NDVI and precipitation data.
4. Aggregate the datasets into monthly observations.
5. Calculate NDVI and precipitation correlations.
6. Calculate lagged correlations from 1 to 7 months.
7. Map spatial correlation patterns.
8. Identify the lag period with the strongest correlation.

## Repository Contents

`Vegetation_response_to_ppt.ipynb`

Main Google Colab notebook containing data acquisition, processing, correlation analysis, and spatial visualization.

## How to Run

1. Open the notebook in Google Colab.
2. Install the required Python libraries.
3. Authenticate your Google Earth Engine account.
4. Initialize your registered Earth Engine project.
5. Draw your study area on the interactive map.
6. Run the notebook cells sequentially.

## Author

Charan Bhattarai
