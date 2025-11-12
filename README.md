# Quantitative Risk Management in Python

This repository contains a portfolio of projects demonstrating the application of quantitative risk management techniques in Python. The analyses are based on concepts from the "Quantitative Risk Management in Python" course on DataCamp, implemented and expanded upon to showcase practical skills in risk modeling, portfolio optimization, and derivative pricing.

## Portfolio Overview

This repository is divided into three main projects, each contained within its own Jupyter Notebook in the `/notebooks` directory.

### 1. Value-at-Risk (VaR) and CVaR Analysis
**File:** `1_VaR_and_CVaR_Analysis.ipynb`

This notebook provides a comprehensive exploration of various techniques for calculating Value-at-Risk (VaR) and Conditional Value-at-Risk (CVaR).
*   **Techniques Covered:**
    *   Parametric VaR/CVaR using the Normal and Student's t-distributions.
    *   Historical (Non-Parametric) VaR.
    *   Distribution fitting using Gaussian Kernel Density Estimation (KDE).
    *   Rolling VaR measures to capture time-varying volatility.
    *   Multivariate Monte Carlo simulation for portfolio VaR using Cholesky decomposition.
*   **Skills Demonstrated:** Statistical analysis, risk measurement, distribution fitting, Monte Carlo methods, time series analysis.

### 2. Portfolio Optimization
**File:** `2_Portfolio_Optimization_with_PyPortfolioOpt.ipynb`

This project focuses on constructing an optimal portfolio based on a risk measure that goes beyond simple variance.
*   **Techniques Covered:**
    *   Minimum CVaR portfolio optimization.
    *   Analysis of optimal portfolio weights across different economic regimes (pre-crisis, crisis, post-crisis).
*   **Skills Demonstrated:** Portfolio theory, optimization, risk management, regime analysis.

### 3. Black-Scholes Option Pricing and Greeks
**File:** `3_Black_Scholes_Option_Pricing.ipynb`

A practical implementation of the Black-Scholes-Merton model for pricing European options and calculating a key risk sensitivity (Greek).
*   **Techniques Covered:**
    *   Black-Scholes formula implementation.
    *   Calculating historical volatility from stock price data.
    *   Calculating and interpreting Delta, a first-order Greek.
*   **Skills Demonstrated:** Financial engineering, derivative pricing, risk sensitivity analysis.

### 4. Monte Carlo Simulation for Portfolio Risk
**File:** `4_Monte_Carlo_Simulation_for_Portfolio_Risk.ipynb`

This notebook provides a detailed, first-principles explanation and implementation of a multivariate Monte Carlo simulation for portfolio risk. It serves as a foundational example for more complex risk engines like those used for PFE.
*   **Theoretical Foundation:** Includes a detailed markdown section explaining the mathematics of simulating correlated assets, including the role of the covariance matrix and the Cholesky decomposition.
*   **Implementation:** A step-by-step Python implementation to generate correlated return paths and calculate portfolio-level VaR and CVaR from the resulting distribution.
*   **Skills Demonstrated:** Quantitative finance theory, Monte Carlo methods, linear algebra (Cholesky), and practical application of these concepts in Python for risk measurement.

## Technologies Used

*   **Python:** 3.x
*   **Core Libraries:** Pandas, NumPy, Matplotlib, Seaborn
*   **Statistical Libraries:** SciPy, StatsModels, Scikit-Learn
*   **Financial Libraries:** PyPortfolioOpt

## Datasets

All datasets used are contained within the `/data` directory.
