# Gaines County Measles Outbreak — SIRV Mathematical Modeling

**Manuscript Accepted for Copy Editing — *Journal of Emerging Investigators* (2026)**
[Link to Paper]([url](https://emerginginvestigators.org/articles/25-288))

This repository contains the mathematical modeling and data analysis code used to study the transmission dynamics of the 2025 measles outbreak in Gaines County, Texas, and evaluate the impact of MMR vaccination coverage.

## Overview
- **SIRV Epidemiological Model:** Formulated a system of ordinary differential equations (ODEs) tracking Susceptible ($S$), Infected ($I$), Recovered ($R$), and Vaccinated ($V$) populations.
- **Parameter Estimation:** Used nonlinear least-squares curve fitting against public health case data to estimate transmission rates and reproduction numbers ($R_0$).
- **Policy & Clinical Impact:** Presented findings to UTMB’s Director of Infection Control & Healthcare Epidemiology.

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
