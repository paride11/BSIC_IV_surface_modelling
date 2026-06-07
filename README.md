# Implied Volatility Surface Modelling 🧮

A quantitative research project developed for **Bocconi Students Investment Club**, focused on the construction, calibration, and risk-management use of implied volatility surfaces.

The project builds a coherent framework for modelling volatility surfaces by combining stochastic volatility, local volatility, and smile-consistent interpolation methods. It starts from option-pricing foundations and no-arbitrage conditions, then applies several models to SPX option data from June 2023.  [oai_citation:0‡BSIC_IV_surface_modelling.pdf](sediment://file_00000000641871fcbb81cb766babb718)

## Project Overview

The report covers the main tools used to construct and interpret implied volatility surfaces:

- **Heston Model** — stochastic-volatility model used to generate parametric volatility surfaces and study the role of mean reversion, volatility of volatility, correlation, and initial variance.
- **SVI** — parametric total-variance framework used to fit volatility smiles while controlling no-arbitrage conditions.
- **Local Volatility** — Dupire-based framework that recovers a deterministic local volatility surface from vanilla option prices.
- **Vanna–Volga** — market-driven correction to Black–Scholes prices, mainly used for smile-consistent FX pricing.
- **SABR** — stochastic-volatility model commonly used in rates markets for cap/floor and swaption smiles.

## Repository Contents

- `BSIC_IV_surface_modelling.pdf` — full research report

## Key Takeaway

No single volatility model dominates across all use cases. Heston and SABR are useful for dynamic modelling and risk-factor simulation, SVI is well suited for smooth and arbitrage-aware surface construction, local volatility fits the vanilla grid exactly, and Vanna–Volga provides a fast market-based smile correction.

## Disclaimer

This project is for educational purposes only and does not constitute investment advice.
