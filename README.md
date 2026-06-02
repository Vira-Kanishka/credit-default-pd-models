# Structural & Hazard Models of Corporate Default

One-year probability of default (PD) for US-listed firms, estimated two ways, a structural
Merton model and a discrete-time hazard model, validated out-of-time against realised
bankruptcies, then aggregated into a portfolio credit-loss distribution.

## Overview

The notebook estimates each firm's one-year PD by two independent routes and compares them on a
held-out test period:

- **Structural (Merton):** Equity is treated as a call option on the firm's assets. Asset value and
  asset volatility are backed out from the equity market by solving the Black–Scholes–Merton equity
  equation and the Itô volatility relation simultaneously, giving a distance-to-default (DD) and a
  PD. The theoretical PD `Φ(−DD)` is biased, so DD is also mapped to an empirical default frequency
  (KMV-style).
- **Hazard (discrete-time):** Default is modelled directly as a pooled logit on lagged accounting and
  market covariates (Shumway, 2001; Campbell, Hilscher & Szilagyi, 2008), rather than derived from
  asset value.

Both are scored on the same out-of-time test set, judged on discrimination (AUC, Gini, KS) and
calibration (Brier score, reliability curve). The fitted PDs then feed a single-factor Vasicek
portfolio model to produce expected loss, credit VaR, expected shortfall, and economic capital,
benchmarked against the closed-form ASRF charge that underlies the Basel IRB capital rules.

## Data

- **Compustat** (annual financial statements) and **CRSP** (equity prices and returns), via **WRDS**.
- **Risk-free rate**: the Fama–French one-month Treasury bill, date-matched to each observation.
- **Default dates**: the **Florida–UCLA–LoPucki Bankruptcy Research Database (BRD)**, matched to
  Compustat by CIK.

The panel is one row per firm-year, with covariates dated at fiscal year-end and a label equal to 1
if the firm filed for bankruptcy in the following twelve months. Firms that delisted through
bankruptcy are kept for the years they were alive (no survivorship filter), and financials and
utilities are excluded because their leverage is not comparable to industrial firms. The realised
sample is 68,788 firm-years across 9,618 firms (2000–2022), with a 0.42% annual default rate
(288 events). The BRD covers only large public-company bankruptcies and ends in 2022, so this rate
is a lower bound.

**The BRD file is not included in this repository.** 
Download the Cases table yourself from the BRD site (https://lopucki.law.ufl.edu), save it locally,
and point the notebook at it (see Setup).

## Selected results

Out-of-time test period (2017–2022):

| Model | AUC | Gini | KS | Brier |
|---|---|---|---|---|
| Merton (empirical PD) | 0.850 | 0.700 | 0.615 | 0.0035 |
| Hazard | 0.958 | 0.916 | 0.827 | 0.0036 |

The hazard model discriminates best, and the theoretical Merton PD is poorly calibrated relative to
its empirical counterpart, consistent with the literature. Leverage, equity volatility, liquidity,
and past excess return enter the hazard model with their expected signs; profitability and size
reverse, which the notebook documents as a suppression effect (low VIFs, weak correlations) rather
than collinearity — the market-based covariates absorb the distress signal these accounting ratios
carry, echoing Campbell, Hilscher & Szilagyi (2008).

Portfolio (most recent cross-section, 3,774 obligors, 2022; LGD 45%):

| Measure | Value (% of exposure) |
|---|---|
| Expected loss | 0.11 |
| Credit VaR 99.0% | 1.38 |
| Credit VaR 99.9% | 3.55 |
| Expected shortfall 99.0% | 2.44 |
| Economic capital (VaR 99.9% − EL) | 3.44 |

The simulated 99.9% loss (3.55%) sits above the granular ASRF benchmark (2.92%), a concentration
add-on of +0.64% reflecting the finite, unequally-sized, heterogeneous-PD book the asymptotic
formula cannot capture.

## Setup

Requires a WRDS subscription (Compustat, CRSP, Fama–French) and the BRD Cases table.

```
pip install -r requirements.txt
```

In the configuration cell at the top of Section 1.1, set:

- `WRDS_USERNAME` — your WRDS login. The password is read from `~/.pgpass`; the first connection
  offers to create it.
- `BRD_CSV` — the path to your downloaded BRD Cases CSV.
- `BRD_DATE`, `BRD_CIK` — the filing-date and CIK column names in your BRD file (defaults
  `"DateFiled"`, `"CikBefore"`).

Then run the notebook top to bottom.

## Repository structure

```
.
├── credit_pd_structural_hazard.ipynb   # the analysis
├── requirements.txt
├── README.md
└── data/                               # place the BRD CSV here (git-ignored)
```

## References

- Black, F., & Scholes, M. (1973). The pricing of options and corporate liabilities. *Journal of Political Economy, 81*(3), 637–654.
- Campbell, J. Y., Hilscher, J., & Szilagyi, J. (2008). In search of distress risk. *The Journal of Finance, 63*(6), 2899–2939.
- Jarrow, R. A., & Turnbull, S. M. (1995). Pricing derivatives on financial securities subject to credit risk. *The Journal of Finance, 50*(1), 53–85.
- Merton, R. C. (1974). On the pricing of corporate debt: The risk structure of interest rates. *The Journal of Finance, 29*(2), 449–470.
- Shumway, T. (2001). Forecasting bankruptcy more accurately: A simple hazard model. *The Journal of Business, 74*(1), 101–124.
- Vasicek, O. A. (2002). The distribution of loan portfolio value. *Risk, 15*(12), 160–162.
- Basel Committee on Banking Supervision (2005). *An explanatory note on the Basel II IRB risk weight functions.* Bank for International Settlements.
