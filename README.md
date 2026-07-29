# Stochastic Model for Simulating Rainfall

## Project Overview
This repository contains Python code and datasets for performing descriptive analysis and stochastic modeling of daily rainfall. The project applies statistical techniques, including Extreme Value Analysis (EVA), to understand rainfall patterns and simulate future precipitation scenarios.

## Data
The dataset utilizes CHIRPS (Climate Hazards Group InfraRed Precipitation with Station data) daily rainfall records spanning from 1981 to 2025. The data covers multiple major Indian cities, including:
* Ahmedabad, Bhubaneswar, Chennai, Guwahati, Hyderabad, Indore, Jodhpur, Kochi, Kolkata, Mumbai, Patna, and Pune.

## Methodology
* **Descriptive Analysis:** Basic statistical summaries and visualizations of historical rainfall trends.
* **Stochastic Modeling & EVA:** Application of Extreme Value Analysis to model peak rainfall events and simulate synthetic daily rainfall distributions.

## Repository Structure
* `*.csv` files: City-specific daily rainfall datasets (1981-2025).
* `Rainfall_Descriptive_Statistics.ipynb`: Notebook containing exploratory data analysis and descriptive stats.
* `Mumbai_Rainfall_EVA_V3_Final.ipynb`: Detailed extreme value analysis specifically focused on Mumbai's rainfall data.

## Prerequisites
To run the Jupyter Notebooks, you will need Python installed along with the following libraries:
* `pandas`
* `numpy`
* `matplotlib`
* `scipy`
* `jupyter`

## How to Run
1. Clone this repository to your local machine.
2. Ensure you have the required libraries installed.
3. Open the `.ipynb` files in Jupyter Notebook or JupyterLab to execute the cells and view the analysis.
