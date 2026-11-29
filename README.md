# Southeast Asia Economic Market Analysis

## 1. Project Overview

This project explores economic growth and digital market development across six Southeast Asian economies: Indonesia, Malaysia, the Philippines, Singapore, Thailand, and Viet Nam.

Using data from the World Bank's World Development Indicators (WDI), the project examines economic performance, foreign direct investment (FDI), internet penetration, population dynamics, and GDP per capita.

The primary objective is to identify differences in economic development and digital market potential across these countries.

## 2. Research Questions

This project addresses the following questions:

1. How have GDP growth rates evolved across Southeast Asian economies from 2015 to 2024?
2. How do the six countries compare in terms of economic performance and market size?
3. What are the differences in FDI inflows across these economies?
4. How has internet penetration changed, and what does this imply for digital market development?
5. How do population size and GDP per capita differ across countries?
6. Are there observable relationships between digital development and economic growth?

## 3. Data Sources

**Primary source:** World Bank – World Development Indicators (WDI).

Key indicators include:

| Indicator | Description |
|---|---|
| GDP Growth | Annual GDP growth (%) |
| FDI Net Inflows | FDI net inflows (% of GDP) |
| Internet Users | Individuals using the Internet (% of population) |
| Population | Total population |
| GDP per Capita | Economic output per person |

The main historical analysis covers 2015–2024, subject to indicator availability.

## 4. Methodology

The project uses Python for data processing, statistical analysis, and visualization.

**Data Processing**
- Data loading and cleaning using Pandas
- Handling missing values
- Data transformation and restructuring
- Merging indicators across countries and years

**Exploratory Data Analysis**
- Descriptive statistics
- Cross-country comparisons
- Ranking and trend analysis

**Statistical Analysis**
- Correlation analysis
- Linear regression
- Exploratory examination of relationships between economic and digital indicators

**Data Visualization**
- Horizontal bar charts
- Time-series line charts
- Scatter plots
- Comparative market-positioning charts

## 5. Key Deliverables

The project produces:

- Cleaned economic datasets in CSV and Excel formats
- Comparative statistical tables
- Publication-quality data visualizations
- An English-language economic market analysis report

## 6. Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
- Excel

## 7. Project Structure

```text
southeast-asia-market-analysis/
│
├── data/
│   └── processed/
│
├── notebooks/
│   ├── 02_data_cleaning.ipynb
│   ├── 03_data_visualization.ipynb
│   ├── 04_correlation_regression.ipynb
│   ├── 05_time_series.ipynb
│   ├── 06_world_bank_gdp.ipynb
│   ├── 07_market_comparison.ipynb
│   ├── 08_internet_analysis.ipynb
│   ├── 09_fdi_analysis.ipynb
│   ├── 10_population_gdp_per_capita.ipynb
│   └── 11_market_summary.ipynb
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── report/
│   ├── Southeast_Asia_Economic_Market_Analysis_Report.pdf
│   └── Southeast_Asia_Economic_Market_Analysis_Report.docx
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 8. Reproducibility

The analysis is organized into separate Jupyter Notebooks covering individual stages of the project.

To reproduce the analysis:

1. Clone the repository.
2. Install the required Python packages.
3. Open the notebooks in Jupyter Notebook or VS Code.
4. Execute the notebooks in numerical order.

## 9. Limitations

This project is primarily exploratory and descriptive.

Correlation and regression results should not be interpreted as evidence of causal relationships. Differences in indicator availability and data quality may also affect cross-country comparisons.

## 10. Conclusion

This project demonstrates the use of Python-based data analysis techniques to investigate economic performance and digital market development across Southeast Asia.

It combines data processing, statistical analysis, visualization, and economic interpretation to produce structured and reproducible research outputs.