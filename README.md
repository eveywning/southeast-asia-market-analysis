# Southeast Asia Economic Market Analysis

A Python-based economic data analysis project exploring economic growth, foreign direct investment (FDI), and digital market development across six Southeast Asian economies using World Bank data.

## 1. Project Overview

This project examines the economic and digital development of six Southeast Asian economies:

- Indonesia
- Malaysia
- Philippines
- Singapore
- Thailand
- Viet Nam

The analysis covers the period from **2015 to 2024**, with 60 country-year observations.

The objective is to identify differences in economic performance, investment activity, and digital market development, and to explore potential relationships between these indicators.

## 2. Research Objectives

The project addresses the following questions:

1. How have GDP growth rates evolved across the six economies?
2. How does foreign direct investment (FDI) differ across countries?
3. How has internet penetration changed over time?
4. How do economic development and digital market size compare across countries?
5. Are there observable relationships between economic growth, FDI, and digital development?

## 3. Data Sources

The primary data source is the **World Bank World Development Indicators (WDI)**.

[World Bank Data – World Development Indicators](https://databank.worldbank.org/source/world-development-indicators)

The dataset includes the following indicators:

| Indicator | Description |
|---|---|
| GDP Growth | Annual GDP growth rate (%) |
| FDI (% of GDP) | Foreign direct investment relative to GDP |
| Internet Users (%) | Percentage of the population using the internet |
| Population | Total population |
| GDP per Capita | GDP per capita (current US$) |

The processed dataset contains 60 observations across six countries and ten years.

## 4. Methodology

The project uses Python for data preparation, statistical analysis, and visualization.

**Data Processing**
- Data collection and integration
- Missing-value inspection
- Data cleaning and transformation
- Construction of derived indicators

**Statistical Analysis**
- Descriptive statistics
- Cross-country comparisons
- Correlation and regression analysis
- Time-series analysis
- GDP and FDI comparisons

**Derived Indicators**

Two additional measures are constructed:

- Average GDP growth over 2022–2024
- Estimated number of internet users, calculated from population and internet penetration rates

## 5. Selected Findings

The following observations are based on the project's 2024 summary dataset:

- **Viet Nam** recorded the highest average GDP growth among the six economies over 2022–2024, at approximately 6.85%.
- **Singapore** had the highest GDP per capita, approximately US$94,896, and the highest FDI-to-GDP ratio, at 23.58%.
- **Malaysia** recorded the highest internet penetration rate, approximately 98.02%.
- **Indonesia** had the largest estimated internet user population, at approximately 206.32 million.

These findings illustrate the differences in economic structure and digital market scale across the selected economies. They are descriptive comparisons and should not be interpreted as evidence of causal relationships.

## 6. Visualizations

### Economic Growth Trends

![GDP Growth Trends](outputs/figures/gdp_growth_2015_2024.png)

### FDI Comparison

![FDI Comparison](outputs/figures/fdi_comparison_2024.png)

### Market Positioning

![Market Positioning](outputs/figures/market_positioning.png)

## 7. Project Structure

```text
southeast-asia-market-analysis/
│
├── data/
│   └── processed/
│       ├── market_data_extended_2015_2024.xlsx
│       ├── southeast_asia_market_data.csv
│       └── southeast_asia_market_data.xlsx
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
├── requirements.txt
├── README.md
└── .gitignore
```

## 8. How to Run

Clone the repository:

```bash
git clone https://github.com/eveywning/southeast-asia-market-analysis.git

cd southeast-asia-market-analysis
```

Create and activate a virtual environment:

```bash
python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch JupyterLab:

```bash
jupyter lab
```

Open the notebooks in the `notebooks/` directory. Run them with the project root as the working directory.

## 9. Project Report

The full written report is available here:

- [Download the PDF Report](report/Southeast_Asia_Economic_Market_Analysis_Report.pdf)
- [Download the Word Report](report/Southeast_Asia_Economic_Market_Analysis_Report.docx)

## 10. Limitations

- The analysis focuses on six selected Southeast Asian economies rather than all ASEAN members.
- The study period is limited to 2015–2024.
- Results depend on the availability and definitions of World Bank indicators.
- The analysis is primarily descriptive and exploratory; observed correlations do not establish causation.
- Estimated internet users are derived from population and internet penetration rates rather than directly measured user counts.

---

**Tools:** Python · Pandas · NumPy · Matplotlib · Requests · Jupyter Notebook · Git · GitHub

**Data Source:** World Bank World Development Indicators (WDI)
