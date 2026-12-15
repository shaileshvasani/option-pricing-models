# Option Pricing Models: Trinomial Trees and Monte Carlo Simulation

Python implementation of numerical methods for pricing financial options: trinomial lattice models, implied volatility estimation, stochastic differential equation solvers and Monte Carlo simulation.

Project seminar, Mathematical Institute, University of Koblenz (M.Sc. Mathematical Modelling, Simulation and Optimization), March 2023.
Authors: **Shailesh Vasani** and **Thasleena Kandiyil**. Supervisor: Prof. Dr. Long Teng.

The written report (33 pages) is available on request.

## What's inside

| Notebook | Topic | Methods |
| --- | --- | --- |
| [01_trinomial_model_option_pricing](notebooks/01_trinomial_model_option_pricing.ipynb) | European and American call/put pricing | Trinomial tree, backward recursion, comparison with Black-Scholes |
| [02_trinomial_model_market_application](notebooks/02_trinomial_model_market_application.ipynb) | Pricing real S&P 100 (OEX) call options, 15 Aug 2019 | Data cleaning with pandas, trinomial pricing vs market bid/ask, profit calculation |
| [03_implied_volatility](notebooks/03_implied_volatility.ipynb) | Implied volatility and volatility skew | Newton-Raphson, put-call parity, least-squares fit of a time-dependent volatility model |
| [04_monte_carlo_simulation_option_pricing](notebooks/04_monte_carlo_simulation_option_pricing.ipynb) | Simulating asset prices and pricing exotic options | Euler-Maruyama, Milstein, stochastic Runge-Kutta, strong convergence, Asian options, options on max/min of two assets, Heston model |

## Key results

**Strong convergence of SDE solvers.** Estimated rates: Euler-Maruyama 0.49, Milstein 0.97, stochastic Runge-Kutta 1.00, matching the theoretical ½ and 1.

![Error vs step size](images/strong_convergence_error.png)

**Volatility skew.** Implied volatility from Newton-Raphson is lowest near the asset price (16.4% at strike 131) and rises for strikes further away (19.6% at strike 124).

![Implied volatility vs strike](images/implied_volatility_vs_strike.png)

**Options on the max and min of two correlated assets.** The higher the correlation, the cheaper the max option and the more expensive the min option.

![Max/min call vs correlation](images/max_min_call_vs_correlation.png)

**Simulated asset price paths** (Geometric Brownian Motion, Euler-Maruyama):

![Euler-Maruyama paths](images/euler_maruyama_paths.png)

Other results:

- Trinomial European option prices (500 steps) match Black-Scholes closely: absolute errors between 0.0002 and 0.0062 for stock prices 100–150.
- Monte Carlo European call prices (all three solvers, 30,000–100,000 paths) are within 0.006 of the Black-Scholes price of 0.2830.
-  For the S&P 100 call (strike 1260, volume 59), buying on 15 Aug 2019 and holding to expiry on 13 Sep 2019 gave a profit of about USD 2,470 on an outlay of USD 1,717. This counts one unit per contract (no 100x multiplier) and excludes fees.

## How to run

```bash
pip install -r requirements.txt
jupyter notebook
```

Notebook 02 needs a data file that is not included; see [data/README.md](data/README.md). Monte Carlo cells use a fixed random seed, so results can be reproduced.

## Skills used

Python · NumPy · pandas · SciPy (optimisation, integration, statistics) · statsmodels · Matplotlib · numerical methods · Monte Carlo simulation · stochastic calculus

## Updates

Code reviewed and updated in December 2026 (bug fixes, reproducible random seeds). Some results differ from the original seminar report.
