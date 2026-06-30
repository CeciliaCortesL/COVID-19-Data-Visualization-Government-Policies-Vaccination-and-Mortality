# COVID-19 Data Visualization

Exploratory data analysis and visualization of COVID-19 trends using Python and data from Our World in Data (OWID),  which integrates multiple high-quality sources, including the World Health Organization for case and mortality data, the Oxford COVID-19 Government Response Tracker (OxCGRT) for policy indicators, and official national sources for vaccination statistics. This project investigates the relationship between government response stringency, vaccination rates, and COVID-19 mortality across selected OECD countries from 2020 to 2022.

## Overview

The evolution of the relationship between government stringency, vaccination rates, and COVID-19 mortality across OECD countries represents a highly relevant question from both a public policy and data analysis perspective. Throughout the pandemic, governments implemented a wide range of non-pharmaceutical interventions, such as lockdowns, school closures, and travel restrictions, often associated with substantial economic and social costs. With the rollout of vaccination campaigns in 2021, a new and potentially more sustainable mechanism to mitigate severe outcomes emerged.

This raises an important analytical question: how did the relative association of these factors with COVID-19 mortality change over time? In the early stages of the pandemic, stricter government measures were likely the primary tool to control mortality, while in later stages, increasing vaccination coverage may have altered or even reduced the dependence on such measures.

From a data perspective, this topic is particularly compelling because it involves the interaction of multiple time-varying variables across different countries, each with distinct policy responses and health system characteristics. By leveraging data visualization techniques, it becomes possible to identify temporal patterns, structural shifts, and cross-country heterogeneity in these relationships.

Ultimately, this analysis aims to provide a clearer understanding of how policy stringency and vaccination efforts jointly influenced mortality outcomes over time, offering insights that can support more effective and balanced responses in future public health crises.

## Research Question

**How did the relative association between government stringency, vaccination rates, and COVID-19 mortality evolve across selected OECD countries between 2020 and 2022?**

## Dataset

The analysis is based on the COVID-19 dataset curated by Our World in Data (OWID), which integrates multiple high-quality sources, including the World Health Organization for case and mortality data, the Oxford COVID-19 Government Response Tracker (OxCGRT) for policy indicators, and official national sources for vaccination statistics. This dataset is structured as a panel with observations by country and date, allowing for longitudinal analysis across different geographic units. It provides harmonized and comparable metrics, although it is important to acknowledge limitations such as differences in reporting standards, delays in data collection, and the fact that policy indices measure the presence and intensity of measures rather than their effectiveness.

Variables used: 
- `new_deaths_per_million`
- `stringency_index`
- `people_fully_vaccinated_per_hundred`
- `population_density`
- `country`
-  `year`

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

- Analytical Question
- Motivation
- Data 
- Data cleaning
- Analysis and graphs
- Results
- Limitations, uncerteinty, and possible biases
- Visualization wheel
- References

## Visualizations

The notebook includes visualizations that explore:

- COVID-19 mortality trends
- Government response stringency over time
- Vaccination progress
- Comparisons between stringency vs mortality and vaccination vs mortality

## Key Findings

- 2020 - early 2021: Mortality peaks track rising stringency (reactive restrictions)
- Mid - 2021: Vaccination rises sharply, mortality stabilizes.
- 2022: Low mortality persists despite reduced stringency.
- Stringency vs mortality:
  - Inconsistent link between the variables.
  - Similar stringency shows different mortality outcomes.
  - Likely reverse causality: restrictions follow worsening conditions.
- Vaccination vs mortality:
   - No data in 2020
   - Moderate negative relationship in 2021.
   - Stronger inverse relationship in 2022.

## Data Source

- Our World in Data (OWID): https://docs.owid.io/projects/covid/en/latest/dataset.html#stable-urls

## Author

Developed as a Data Visualization project using Python and public COVID-19 data.
