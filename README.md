# Data-Driven Analysis of Weather Impacts on Sweden's Renewable Energy Production Using KNIME

## Overview
This project analyzes the relationship between meteorological conditions and renewable energy production in Sweden using data mining techniques implemented through the KNIME platform. The study examines how temperature, precipitation, and wind speed affect energy generation from renewable sources throughout 2024.

## Project Description
Sweden's energy sector relies heavily on renewable sources including hydropower, wind power, and solar power. This project investigates how weather variables influence energy generation patterns by analyzing data from four geographical zones across Sweden (SE1-SE4: Luleå, Sundsvall, Stockholm, and Malmö).

## Data Sources
- **Energy Production Data**: Statistics Sweden (SCB) - Monthly data for 2024
- **Meteorological Data**: Swedish Meteorological and Hydrological Institute (SMHI)
  - Weather stations: Gunnar, Malmö, Örskär, and Abisko Aut
  - Parameters: Wind speed, air temperature, and precipitation

## Methodology
The project employs the following data mining workflow:

1. **Data Collection**: API integration to fetch energy and weather data
2. **Data Preprocessing**: Cleaning, translation, and type conversion
3. **Data Aggregation**: Monthly averaging of hourly measurements
4. **Data Blending**: Integration of weather and energy datasets
5. **Clustering Analysis**: Hierarchical clustering to identify monthly patterns
6. **Visualization**: Line graphs, scatter plots, box plots, and dendrograms

## Key Technologies
- **Platform**: KNIME Analytics Platform
- **Data Format**: CSV (weather data), JSON (energy data)
- **Analysis Methods**: Hierarchical clustering with Euclidean distance
- **Visualization**: Multiple chart types for comprehensive analysis

## Key Findings
- **Hydropower** dominates Sweden's renewable energy production
- **Solar energy** production peaks during summer months (May-July)
- **Wind energy** generation is highest in winter season (September-December)
- Weather parameters show complex, non-linear relationships with energy production
- Precipitation patterns do not directly correlate with hydropower output due to snowmelt and water storage factors

## Project Structure
```
├── Weather Data Analysis.pdf    # Complete project report
├── data/                        # Raw and processed data files
├── workflows/                   # KNIME workflow files
└── visualizations/              # Generated charts and graphs
```

## Requirements
- KNIME Analytics Platform (open-source)
- Access to SCB and SMHI APIs
- CSV Reader and POST Request nodes

## Implementation Steps
1. Configure API connections to SCB and SMHI
2. Import KNIME workflow
3. Execute data collection nodes
4. Run preprocessing and aggregation steps
5. Perform clustering analysis
6. Generate visualizations

## Visualizations Included
- Energy production comparison (Wind, Solar, Hydro)
- Wind speed vs. wind power correlation
- Air temperature distribution across stations
- Hydropower and precipitation patterns
- Cluster analysis (box plots and dendrograms)

## Sweden's Bidding Areas
- **SE1 (Luleå)**: Northern Sweden
- **SE2 (Sundsvall)**: Central Sweden
- **SE3 (Stockholm)**: Southern Sweden
- **SE4 (Malmö)**: Southernmost Sweden

## Usage
This project demonstrates practical applications of data mining in the energy sector and can be used for:
- Energy planning and forecasting
- Resource allocation optimization
- Understanding renewable energy variability
- Grid management strategies

## Future Work
- Extend analysis to multiple years for trend identification
- Include additional weather parameters
- Implement predictive modeling for energy forecasting
- Analyze sub-regional variations within bidding zones

## Contributors
Neethu Joseph Chully, Jinsy Panamkattu, Reshma Mani

## Acknowledgments
- Statistics Sweden (SCB) for energy production data
- Swedish Meteorological and Hydrological Institute (SMHI) for weather data
- KNIME for providing the analytics platform


*This project was completed as part of a data mining course focusing on real-world applications in renewable energy analysis.*
