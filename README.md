# Turnover and Drawdown Constraints in an All Weather Portfolio

How much can a leveraged risk-parity portfolio cut its drawdown once it has spent its trading budget? This project combines a five-ETF core with a commodity futures carry overlay and solves for positions at each month-end. A daily backtest tracks the actual contracts held, trading costs, financing and unused turnover. 
## Two-year backtest

From the close on November 29, 2024 through the close on November 25, 2026, a 60% trailing turnover budget and a 10% historical stress-drawdown limit reduced annualized one-way turnover from **162.92% to 30.17%**. Window maximum drawdown fell by **1.47 percentage points**, and net annualized return fell by **2.39 percentage points**.

| Strategy | Net CAGR | Window max drawdown | Sharpe | Annualized one-way turnover |
|---|---:|---:|---:|---:|
| 60% SPY / 40% IEF | 7.26% | 10.57% | 0.338 | 8.64% |
| ETF risk parity | 7.45% | 8.49% | 0.371 | 84.41% |
| Risk parity with unconstrained carry | 9.28% | 8.55% | 0.529 | 162.92% |
| Turnover limit only | 10.79% | 8.19% | 0.702 | 42.78% |
| Drawdown limit only | 9.29% | 8.55% | 0.530 | 161.46% |
| Both limits | 6.89% | 7.08% | 0.440 | 30.17% |
| Both limits with 5% monthly pacing | 9.76% | 6.39% | 0.713 | 47.93% |

Much of the change came from holding less risk. With both limits, average ETF notional fell from 144.30% to 90.19% of NAV, and gross futures exposure fell from 20.13% to 1.12%. Removing the futures overlay while keeping DBC in the core produced a 6.99% net CAGR and a 0.435 Sharpe ratio. The paced variant's Sharpe improvement over unconstrained carry was 0.184, with a paired block-bootstrap 95% interval of **[−0.103, +0.463]**.

## Why the opening portfolio matters

Monthly pacing limits each new monthly order to 5% of NAV in planned one-way turnover. The 2022 stock–bond sell-off tested what happens when the budget leaves little room to sell. The account with both limits needed drawdown slack in **8 of 12** monthly optimizations and spent **115 trading days** more than 10% below its running peak. ETF notional is measured as a percentage of NAV and can exceed 100% through borrowing.

| Policy in the 2022 stress test | ETF notional entering 2022 | Realized max drawdown |
|---|---:|---:|
| Both limits, no monthly pacing | 111.75% | 15.88% |
| Both limits, 5% monthly pacing applied from 2020 | 25.51% | 5.89% |
| Introduce 5% monthly pacing from the first row's account | 111.75% | 18.59% |

The first and third rows share the same opening holdings, cash, peak NAV and turnover history. From that starting point, monthly pacing slowed deleveraging and increased drawdown by **2.71 percentage points**. The account paced from 2020 had already reduced total ETF exposure to roughly a quarter of NAV before the sell-off.

## Portfolio construction and validation

- **Investment universe.** SPY, TLT, IEF, GLD and DBC form the equal-risk-contribution core. The core targets 10% annual volatility with up to 1.5× ETF notional. Across WTI, natural gas, gold, silver and copper futures, the overlay buys the highest carry score and sells the lowest within energy and metals. The unconstrained reference splits a 20% gross futures allocation between the two sectors by estimated portfolio variance.
- **Monthly optimization.** A convex quadratic program minimizes the tracking variance of candidate positions relative to the unconstrained target. It estimates covariance from 126 sessions with 20% shrinkage toward the diagonal. The turnover rule counts actual trading over 252 sessions, including both legs of a futures roll. The drawdown rule tests every overlapping 21-session path in up to 252 past sessions against the account's existing peak and each simulated path's peaks. If the two rules conflict, the solver preserves the trading budget and minimizes the required drawdown slack.
- **Execution and costs.** Month-end signals can first fill at the next session's close. The ledger charges 5 basis points per dollar traded and carries a 100-basis-point borrowing spread and a 15% futures margin requirement. The Sharpe ratio uses daily returns in excess of the lagged 13-week Treasury bill rate. Drawdowns in the tables are positive loss magnitudes.
- **Checks and limits.** The notebook runs nine threshold pairs, single-constraint and no-overlay comparisons, matched-start tests and 3,000 paired 21-session bootstrap draws. It checks reference NAV, realized turnover and invariance to truncating input history. The main one- and two-year windows overlap, the three-year comparison uses more distant contracts, and the known 2022 event uses a reconstructed roll calendar without volume. Fills assume fractional contracts at quoted closes. Historical stress limits can still be breached in realized trading.

## Reproduce the results

The notebook embeds the Python modules and frozen market data through November 25, 2026. A fresh Python 3.12 environment can run the study offline after the dependencies are installed.

```bash
python -m pip install numpy==2.3.5 pandas==2.2.3 scipy==1.17.0 clarabel==0.11.1 matplotlib==3.10.8 jupyterlab ipykernel
jupyter lab all_weather_risk_limits.ipynb
```

Choose **Restart Kernel and Run All Cells**. To keep the outputs on disk, set `OUTPUT_DIR = "all_weather_results"` in the setup cell. The directory will contain `summary.csv`, `monthly_decisions.csv`, `daily_ledger.csv`, `common_start.csv`, `paired_intervals.csv`, `checks.csv` and `risk_and_turnover.png`.

## Data and methods

ETF returns use adjusted closes. Recent futures observations identify the delivery contract. The 2022 archive provides historic contract prices and roll records. [ETF snapshot](https://github.com/manisahni/marketdata/commit/05fee83dc091e75cd27d03bd813432298246c4a9) · [13-week Treasury bill quotes](https://finance.yahoo.com/quote/%5EIRX/history/) · [Expired energy contracts](https://huggingface.co/datasets/lynx1231/historical-energy-futures-data-sample) · [Historical futures archive](https://github.com/bug-or-feature/pst-csv-data/tree/ef27b05c5d3305834afc4579cef6d8945b6801eb)

For background on path-dependent drawdown measures and constrained portfolio trading, see [Chekhlov, Uryasev and Zabarankin](https://www.math.columbia.edu/~chekhlov/ChekhlovUryasevZabarankin--03-2004.pdf) and [Skaf and Boyd](https://web.stanford.edu/~boyd/papers/dyn_port_opt.html).
