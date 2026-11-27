# Stochastic Asset Modeling & Market Risk Forecasting | SPY

**Python | Market Risk | Stochastic Modeling | Backtesting | Statistical Inference**

## Overview

I built a Python backtesting framework that compares five models for forecasting downside risk on a hypothetical **\$1 million SPY position**. Each trading day from 2005 to 2025, every model forecasts one-day and ten-day **Value at Risk (VaR)** and **Expected Shortfall (ES)** at 95% and 99% confidence using only past data. Each forecast is then scored against the loss that actually occurred.

**Research question:** Do jump diffusion and conditional volatility improve out-of-sample downside risk forecasts relative to geometric Brownian motion (GBM)?

## Key Findings

| Finding | Evidence |
|---|---|
| **A fat-tailed, conditional-volatility model gets the size of tail losses right** | On days VaR was breached, Student-t GARCH's Expected Shortfall was within 6% of actual losses at every horizon and confidence level. GBM's understated them by 31–51%. |
| **Conditional volatility significantly improves VaR forecasts** | GARCH and Student-t GARCH cut one-day quantile loss versus GBM by about 20% at 95% and about 40% at 99%, all significant after Holm correction. |
| **Fat tails add a further gain at the 99% level** | Student-t GARCH beats Gaussian GARCH by 5.5% at one-day 99% (Holm p = 0.023). |
| **Jump diffusion does not significantly improve on GBM** | Merton's best gain is 8% at one-day 99%, not significant after correction (Holm p = 0.21). |
| **The gap is widest in sudden crises** | During the 2008 financial crisis, GBM's 99% VaR was breached on 12.6% of days; Student-t GARCH's on 1.8%. |
| **No model is fully calibrated** | Every model breaches its one-day 99% VaR more often than 1%, which points to the next steps below. |

### Best model by horizon and confidence (lowest quantile loss)

| Horizon | 95% VaR | 99% VaR |
|---|---|---|
| 1 day | GARCH | Student-t GARCH |
| 10 days | GARCH | Student-t GARCH |

Gaussian GARCH ranks first at 95% and Student-t GARCH at 99%, which is where the fat-tail assumption should matter most.

### Interpretation

Constant-volatility models (GBM, Merton and historical simulation) get the *overall* number of 95% VaR breaches about right, but their breaches cluster in crises. Their VaR is too low when risk is highest and too high in calm periods. The GARCH models raise VaR as soon as volatility rises, so their breaches are spread out, and they score significantly better on quantile loss. Their advantage is largest in sudden shocks such as 2008 and 2020, and disappears in a gradual decline such as 2022.

Ten-day improvements from the GARCH models are similar in size (20–34%) but not statistically significant after correction. The most likely reason is the limited sample of 528 non-overlapping ten-day periods.

*All results come from a historical backtest of a single asset and are conditional on the modeling choices described below.*

## Methodology

- **Data:** daily SPY adjusted prices (a total-return proxy) from 2000 to 2025, converted to log returns. 2000–2004 serves only as the initial calibration window; the test period is 2005–2025.
- **Models:**

  | Model | Core idea |
  |---|---|
  | GBM | Normal returns with constant mean and volatility (baseline) |
  | Merton jump diffusion | GBM plus Poisson-distributed normal jumps, fitted by maximum likelihood |
  | GARCH(1,1) | Daily volatility that rises after large moves and decays over time |
  | Student-t GARCH | GARCH with fat-tailed Student-t shocks |
  | Historical simulation | Resampled blocks of actual past returns |

- **Rolling out-of-sample backtest:** models are re-estimated every 21 trading days on the latest 1,250 returns (about five years). GARCH variance updates daily between re-estimations. Each forecast uses 10,000 simulated outcomes. All models share identical forecast dates: 5,282 one-day and 528 non-overlapping ten-day forecasts.
- **Coverage tests:** the Kupiec test checks whether VaR is breached at the expected rate. The Christoffersen test checks whether breaches cluster.
- **Accuracy scoring:** quantile (pinball) loss, a proper scoring rule for VaR, penalizes each miss in proportion to its size.
- **Expected Shortfall diagnostic:** the average ES forecast on breach days is compared with the average realized loss on those days.
- **Formal model comparison:** 20 prespecified paired Diebold–Mariano-style tests on quantile-loss differences, with Newey–West (HAC) standard errors and Holm correction for multiple testing.
- **Robustness:** the full backtest is repeated with 250- and 750-day calibration windows on the same dates, plus separate diagnostics for the 2008 financial crisis, the 2020 COVID shock and the 2022 rate-tightening period.
- **Reproducibility:** a fixed random seed, a saved data snapshot, and automated structural and numerical checks.

## Visualizations

The notebook contains window-sensitivity charts for each horizon and confidence level, illustrative GBM price paths, and a one-day 99% VaR backtest chart for each model showing realized losses, VaR and breaches from 2005 to 2025.

- `window_{horizon}_{confidence}.png`: quantile loss by calibration window for all five models
- `gbm_paths.png`: 100 simulated one-year GBM price paths
- `{model}_backtest.png`: realized daily loss against 99% VaR, with breaches marked

## Limitations

- Single-asset study; not a regulatory capital model or trading recommendation.
- Asymptotic tests can be unreliable with rare events, especially for 99% ten-day forecasts.
- Crisis-period samples are small, particularly at the ten-day horizon.
- The Expected Shortfall comparison is descriptive, not a formal ES backtest.
- Merton jump parameters may be weakly identified.
- The 21-day refit interval and calibration window lengths are design choices.
- Adjusted prices are vendor-provided and may be revised; the downloaded snapshot is saved with the outputs.

## Next Steps

1. **Asymmetric GARCH (GJR-GARCH or EGARCH):** capture the leverage effect, where falls raise volatility more than rises. This targets the GARCH models' remaining breaches, which concentrate on the first days of each shock, and their excess 95% breaches.
2. **Filtered historical simulation:** combine GARCH volatility with SPY's empirical return distribution.
3. **Formal Expected Shortfall backtest** (for example, the Acerbi–Székely tests).
4. **Longer sample** (from SPY's 1993 launch) to give the ten-day comparisons more statistical power.

## Reproducing the Results

Open the notebook in Google Colab and run all cells. The first cell installs `yfinance`. The rolling backtest is the slowest step, because it runs three full backtests with 10,000 simulations per forecast. All outputs (CSVs and charts) are written to `market_risk_outputs/`.

## Tools

**Python:** NumPy, pandas, SciPy, Matplotlib, yfinance

**Data:** Yahoo Finance (SPY adjusted daily prices)

**Environment:** Google Colab / Jupyter Notebook

---

*This project is an independent educational exercise in market risk modeling. Results are conditional on historical data and modeling assumptions, and do not constitute investment advice.*
