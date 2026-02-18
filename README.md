# RMv1jpnb
RMv1jpnb Risk management version 1 JPNB Preventable deaths

## Overview
This repository contains a Jupyter Notebook for calculating and analyzing data related to preventable deaths. The notebook provides comprehensive risk management tools including statistical analysis, risk assessment, and data visualization capabilities.

## Features
- **Data Loading**: Load preventable deaths data from CSV files or use sample data
- **Statistical Analysis**: Calculate preventable death rates and key metrics
- **Category Analysis**: Analyze rates by disease category, region, and intervention level
- **Time Series Analysis**: Track trends over time with rolling averages
- **Risk Assessment**: Categorize cases into risk levels (Low, Medium, High, Critical)
- **Intervention Impact**: Calculate potential lives saved through interventions
- **Visualizations**: Multiple charts and graphs for data presentation
- **Summary Reports**: Generate comprehensive analysis reports
- **Data Export**: Export results to CSV files

## Installation

### Prerequisites
- Python 3.8 or higher
- pip package manager

### Steps

1. Clone the repository:
```bash
git clone https://github.com/hanshendrickx/RMv1jpnb.git
cd RMv1jpnb
```

2. Install required dependencies:
```bash
pip install -r requirements.txt
```

## Usage

1. Start Jupyter Notebook:
```bash
jupyter notebook
```

2. Open `preventable_deaths_calculator.ipynb`

3. Run all cells to perform the analysis with sample data, or load your own data by following the instructions in the notebook.

## Data Format

To use your own data, prepare a CSV file with the following columns:
- `date`: Date of the record
- `total_deaths`: Total number of deaths
- `preventable_deaths`: Number of preventable deaths
- `category`: Category or type of death (e.g., disease category)
- `region`: Geographic region
- `intervention_level`: Level of intervention (High/Medium/Low)

## Key Metrics

The notebook calculates:
- Overall preventable death rate
- Preventable death rates by category and region
- Risk level assessments
- Potential lives saved through interventions
- Time series trends and patterns

## Visualizations

The notebook generates:
- Bar charts of preventable death rates by category
- Time series plots with rolling averages
- Risk level distribution pie charts
- Regional comparison charts
- Intervention impact analysis charts

## License

This project is open source and available for risk management and public health analysis.
