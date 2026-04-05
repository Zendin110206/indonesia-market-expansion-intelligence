# Indonesia Market Expansion Intelligence

A decision-oriented analytics project to identify the most attractive Indonesian provinces for digital market expansion using official provincial indicators from BPS.

<div align="center">

![Status](https://img.shields.io/badge/status-in%20progress-yellow?style=for-the-badge)
![Python](https://img.shields.io/badge/python-3.12.5-blue?style=for-the-badge&logo=python&logoColor=white)
![MySQL](https://img.shields.io/badge/database-mysql-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

## Status

This project is currently in the setup and data collection stage.

## Project Overview

This project is built around a simple business question:

**Which Indonesian provinces look more attractive for market expansion based on provincial data?**

The analysis will use public indicators related to population, internet access, economic condition, and socioeconomic risk.

## Business Problem

A digital consumer company wants to expand into several Indonesian provinces, but expansion resources are limited.  
The company needs a data-driven framework to prioritize provinces based on market size, digital readiness, purchasing signals, and socioeconomic risk.

## Project Objective

Build an analytics pipeline and dashboard that ranks Indonesian provinces for expansion using official public data.

## Key Questions

1. Which provinces should be prioritized for expansion?
2. Which provinces have large market size but lower digital readiness?
3. Which provinces show strong purchasing potential?
4. Which provinces carry higher socioeconomic risk?
5. What is the best balance between growth and risk?

## Project Deliverables

- Cleaned master dataset
- Exploratory analysis notebook
- Province scoring framework
- Power BI dashboard
- Executive recommendation memo

## Datasets

This project uses official provincial-level indicators from BPS, including:

- Population
- Internet access
- GRDP per capita
- Poverty rate
- Unemployment rate
- Gini ratio
- Per capita expenditure

## Tools

- Python 3.12.5
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- OpenPyXL
- PyArrow
- DuckDB
- MySQL
- Git
- VS Code

## Installation

```bash
py -3.12 -m venv .venv
.venv\Scripts\activate
python -m pip install --upgrade pip
pip install pandas numpy matplotlib seaborn scikit-learn jupyter openpyxl pyarrow duckdb
```

## Repository Structure

```text
indonesia-market-expansion-intelligence/
│
├── data/
│   ├── raw/
│   ├── interim/
│   └── processed/
│
├── notebooks/
├── sql/
├── powerbi/
├── reports/
├── src/
├── assets/
│   └── images/
│
├── requirements.txt
├── .gitignore
├── README.md
└── LICENSE
```

## Development Roadmap

- [x] **Project Setup**  
  Initial repository structure, environment configuration, and dependency installation completed.

- [x] **Raw Data Collection**  
  Core provincial datasets from BPS have been identified and prepared in the raw data layer.

- [ ] **Raw Data Audit**  
  Review dataset structure, headers, missing values, and province naming consistency.

- [ ] **Data Cleaning & Standardization**  
  Clean and standardize all source files into analysis-ready intermediate datasets.

- [ ] **Master Dataset Assembly**  
  Merge all provincial indicators into a single processed dataset.

- [ ] **Exploratory Data Analysis**  
  Explore patterns, distributions, rankings, and relationships across provinces.

- [ ] **Scoring Model Development**  
  Build a transparent expansion scoring framework for province prioritization.

- [ ] **Dashboard Development**  
  Design and build Power BI pages for executive overview and diagnostic analysis.

- [ ] **Executive Recommendation**  
  Summarize findings and propose priority provinces for expansion.

## Notes

This README reflects the project in its early stage.
It will be updated as the analysis, scoring framework, and dashboard are developed.

---

*Developed by [Muhammad Zaenal Abidin Abdurrahman](https://www.linkedin.com/in/zendin1102/) — 2026*
