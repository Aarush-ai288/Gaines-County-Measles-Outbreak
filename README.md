# Gaines County Measles Outbreak — SIRV Mathematical Modeling

**Published in *Journal of Emerging Investigators* (Oct 2026):** [Increasing MMR vaccination rates substantially reduces measles infections in Gaines County, Texas](https://emerginginvestigators.org/articles/25-288)  
**DOI:** `10.59720/25-288`

This repository contains the mathematical modeling and data analysis code used to simulate the 2025 measles outbreak in Gaines County, Texas (413 of Texas's 762 confirmed cases) and evaluate the impact of MMR vaccination coverage.

## Key Findings & Methodology
- **SIRV Epidemiological Model:** Formulated a system of ordinary differential equations (ODEs) tracking Susceptible ($S$), Infected ($I$), Recovered ($R$), and Vaccinated ($V$) populations calibrated to Texas Department of State Health Services data.
- **Vaccination Coverage Simulations:** Modeled outbreak trajectories across vaccination thresholds—predicting ~528 infections at the baseline 82% MMR rate, dropping to 261 infections at 85% coverage, and just 6 total cases (33-day duration) at 95% coverage.
- **Public Health Outreach:** Presented findings to UTMB’s Director of Infection Control & Healthcare Epidemiology.

## Tech Stack
- **Language:** Python (Jupyter Notebook)
- **Scientific Computing:** SciPy, NumPy, Pandas
- **Visualization:** Matplotlib

## Getting Started
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd Gaines-County-Measles-Outbreak
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Launch Jupyter Notebook and open the analysis notebook:
   ```bash
   jupyter notebook
   ```
