# Macroeconomic Drivers of REIT Returns

## Research Overview

This project investigates how changes in Treasury yields, inflation
expectations, and broader equity market returns are associated with
U.S. real estate investment trust (REIT) returns across different
monetary policy regimes.

The analysis uses daily financial and macroeconomic data from
January 2010 through December 2026.

## Research Questions

- How frequently has the inverse relationship between Treasury
  yields and REIT returns held historically?
- How strong is this relationship, and how can it be quantified?
- How sensitive are REIT returns to changes in Treasury yields?
- How do real yields and inflation expectations independently
  relate to REIT returns?
- Under what macroeconomic conditions does this relationship change?
- How does REIT sensitivity vary across monetary easing and
  tightening cycles?

## Further Research Questions

- Does IYR respond to changes in Treasury yields immediately,
  or is there a measurable lag?
- Could a systematic trading strategy have generated consistent
  risk-adjusted profits after transaction costs?
- Are changes in Treasury yields already reflected in REIT prices
  before a trading opportunity arises, as suggested by the
  Efficient Market Hypothesis?
  
## Data Sources

- Yahoo Finance — IYR and SPY historical market data
- Federal Reserve Economic Data (FRED) — Treasury yields,
  breakeven inflation, and monetary policy indicators

## Methodology

- Financial time series analysis
- Rolling correlations and rolling regressions
- Ordinary Least Squares (OLS) regression
- HAC-robust standard errors
- Interaction terms and hypothesis testing

## Key Findings

- The final regression model explained 58.8% of the in-sample
  variation in daily IYR returns across 4,200 observations.
- Real yield increases were associated with lower REIT returns
  after controlling for broader equity market movements and
  breakeven inflation.
- Estimated real yield sensitivity was 17.84% greater in magnitude
  during easing than tightening. However, this difference was
  not statistically significant (p = 0.494).
- Equity market sensitivity varied across monetary policy regimes.

## Technologies

Python | pandas | NumPy | Matplotlib | statsmodels | yfinance | Jupyter

## Future Research

- Out-of-sample model evaluation
- Forecasting performance assessment
- Extension to individual REIT subsectors

## Author

Eleonora Slabun
University of North Carolina at Chapel Hill  
B.S. Economics
