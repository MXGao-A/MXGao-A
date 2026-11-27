### Hi, I'm Mingxian Gao 👋

M.S. Financial Engineering student at **Columbia University**, working on quantitative research: equity alpha
research, volatility modelling and derivatives pricing. Open to **Summer 2027 quant research internships**.

I care about results that survive out-of-sample tests and trading costs, so every project below runs on real
market data with a locked test period, and its README reports the numbers, including the unflattering ones.

**Website** [mxgao-a.github.io/personal-website](https://mxgao-a.github.io/personal-website/) ·
**LinkedIn** [mingxian-gao](https://www.linkedin.com/in/mingxian-gao) ·
**Email** mg5040@columbia.edu

---

#### Research projects

| Project | What it is | Headline result |
|---|---|---|
| [**FAgent**](https://github.com/MXGao-A/FAgent) | LLM research agent that mines formulaic alpha factors on CSI 300 (RD-Agent-style loop, written from scratch) | LLM factors beat a same-budget random search out of sample; backtest matches Qlib to ρ = 0.9998 |
| [**us-equity-signal-research**](https://github.com/MXGao-A/us-equity-signal-research) | Point-in-time US equity database (CRSP, Compustat, I/B/E/S; 2.5M stock-months) and 18 pre-specified stock-selection signals tested by size universe | small-cap long-only portfolio +8.2%/yr net over its universe (IR 1.1); holds in a locked 2022–2025 sample |
| [**spx-vol-surface**](https://github.com/MXGao-A/spx-vol-surface) | Arbitrage-free SPX implied-volatility surface: SVI / SSVI, Heston (Carr–Madan FFT), SABR on real option chains | 0.29 vol-pt RMSE on 1,616 quotes, no static arbitrage |
| [**mc-pricing-engine**](https://github.com/MXGao-A/mc-pricing-engine) | Header-only C++17 Monte Carlo engine: Heston QE, Longstaff–Schwartz, pathwise / LR Greeks, OpenMP, pybind11 | all pricers within 0.1% of closed form; 1,335× variance reduction |
| [**ashare-risk-model**](https://github.com/MXGao-A/ashare-risk-model) | Barra-style factor risk model and long-only optimiser for point-in-time CSI 300 | test bias statistic 1.006 vs 1.095 for sample covariance |
| [**vol-forecasting**](https://github.com/MXGao-A/vol-forecasting) | GARCH vs HAR volatility forecasting on the CSI 300 and 231 member stocks | log-HAR beats GARCH for 92% of stocks at 1 day (DM t = −7.1) |
| [**QuantStock**](https://github.com/MXGao-A/QuantStock) | GBDT and deep-learning (LSTM / GRU / Transformer) stock ranking on CSI 300, leakage-free costed backtest | test rank IC 0.046–0.062 |
| [**TradeRules**](https://github.com/MXGao-A/TradeRules) | Online portfolio-selection rules (OLMAR, PAMR, Anticor, ONS…) tested honestly on CSI 100 | mean-reversion rules lose money: daily A-share moves continue |

#### Toolkit

`Python` `C++17` `SQL` · `NumPy` `pandas` `LightGBM` `PyTorch` `cvxpy` `arch` · `OpenMP` `pybind11` · `pytest` `GitHub Actions`
