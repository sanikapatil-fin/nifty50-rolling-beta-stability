# Rolling Beta Stability Analysis — Nifty 50 Stocks

<div align="left">
  <img src="https://img.shields.io/badge/Excel-FFB000?style=flat-square&logo=microsoftexcel&logoColor=0A0D12" alt="Excel" />
  <img src="https://img.shields.io/badge/Statistics-Hypothesis_Testing-FFB000?style=flat-square&logoColor=0A0D12" alt="Hypothesis Testing" />
  <img src="https://img.shields.io/badge/Desk-Market_Risk-0A0D12?style=flat-square&labelColor=0A0D12&color=FFB000" alt="Market Risk" />
</div>

## Overview

An empirical market-risk investigation testing whether a single **static CAPM beta** holds across changing market regimes. Using **11.5 years** of historical market data across **44 Nifty 50 constituents**, the study generates **2,565 rolling beta estimates per stock** (`112,860` rolling beta observations in total) and evaluates cross-regime structural stability using parametric and non-parametric hypothesis tests.

---

## Dataset & Scope

- **Equity Universe:** 44 Nifty 50 constituents with continuous historical coverage
- **Observation Window:** 11.5 years
- **Rolling Estimates:** 2,565 rolling beta estimates per stock (`44 × 2,565 = 112,860` observations)
- **Analytical Stack:** Microsoft Excel · Parametric & Non-Parametric Statistical Testing

---

## Methodology

1. **Rolling Beta Estimation:** Computed 2,565 rolling beta estimates in Excel for each of the 44 Nifty 50 stocks to track time-varying systematic risk across bull, bear, and recovery regimes.
2. **Dispersion & Stability Metrics:** Quantified constituent-level and sector-level beta variability using:
   - **Standard Deviation** of rolling beta
   - **Range** ($\beta_{\max} - \beta_{\min}$)
   - **Coefficient of Variation (CV)**
3. **Regime Hypothesis Testing:** Evaluated whether beta shifts across market regimes are statistically significant using:
   - **Paired `t`-tests** across matched constituent regime averages
   - **One-sample `t`-tests** against static full-window beta benchmarks
   - **Kruskal-Wallis tests** for distribution-free multi-regime stability testing

---

## Key Empirical Findings

- **Static Beta Breakdown Across Regimes:** Rolling beta series display statistically significant structural shifts across market regimes, indicating that static beta assumptions can misestimate systematic risk and CAPM cost of equity during regime transitions.
- **Sector-Level Stability Ranking:**
  - **Most Stable Sectors:** **Healthcare** and **Telecom** exhibited the lowest beta dispersion across the 11.5-year window.
  - **Least Stable Sectors:** **Energy** and **Mining** exhibited the widest regime swings and highest coefficient of variation.
  - The stability divergence across sectors and regimes was confirmed consistently across paired `t`-tests, one-sample `t`-tests, and Kruskal-Wallis tests.

---

## Author

**Sanika Patil**
PGDM Finance (Batch 2025–2027), N. L. Dalmia Institute of Management Studies & Research
[@sanikapatil-fin](https://github.com/sanikapatil-fin) · [LinkedIn](https://www.linkedin.com/in/sanikapatilfin/) · [sanika.anil.patil@nldalmia.edu.in](mailto:sanika.anil.patil@nldalmia.edu.in)
