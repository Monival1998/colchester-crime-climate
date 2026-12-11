# Crime and climate in Colchester: a data story (R)

Coursework for MA304 Data Visualisation, MSc Data Science, University of Essex (2026).

Do weather conditions help explain street-level crime in Colchester during 2025?

**[Read the interactive report](https://monival1998.github.io/colchester-crime-climate/crime_and_climate_colchester.html)**

## What is in the report

- 5,956 crime incidents (UK Police API) and daily weather observations (OGIMET).
- Static and interactive charts with ggplot2 and plotly, and an interactive leaflet map.
- Monthly crime compared with temperature, rainfall, sunshine, wind and humidity.

## Main findings

- Violent crime is about 41% of recorded incidents.
- Incidents are lowest in January (408) and peak in May (598).
- Monthly crime and average temperature have a correlation of 0.68. This rests on only 12 monthly points, so it should be read with caution and is not evidence of causation.

## Files

- `crime_and_climate_colchester.Rmd`: source code.
- `crime_and_climate_colchester.html`: rendered report, also [online](https://monival1998.github.io/colchester-crime-climate/crime_and_climate_colchester.html).

The input files (`crime25.csv`, `temp25.csv`) are not included, so the report cannot be re-knitted from this repository alone.
