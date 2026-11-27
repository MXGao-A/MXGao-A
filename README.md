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

| Project | What it is for | What it delivers |
|---|---|---|
| [**FAgent**](https://github.com/MXGao-A/FAgent) | Using an LLM as a factor researcher without fooling yourself: it proposes formulas, code tests them on data it is never shown the test period of, every proposal is logged | LLM-proposed factors keep their predictive sign out of sample 85% of the time vs 68% for a same-budget random search |
| [**us-equity-signal-research**](https://github.com/MXGao-A/us-equity-signal-research) | Finding where US stock-selection signals are actually tradable after costs | a small-cap long-only portfolio beats its universe by 8.2%/yr net (IR 1.1); the bigger micro-cap edge disappears at realistic costs |
| [**spx-vol-surface**](https://github.com/MXGao-A/spx-vol-surface) | A smooth, arbitrage-free SPX volatility surface to price and hedge options off, plus Heston / SABR calibration and hedge-ratio analysis | fits 1,616 real quotes to 0.29 vol points with no static arbitrage |
| [**mc-pricing-engine**](https://github.com/MXGao-A/mc-pricing-engine) | Pricing path-dependent exotics (Asians, barriers, autocallables, American options) fast, with error bars and Greeks | control variates give the same accuracy with 1/1,335 of the paths; 8.4× faster than NumPy |
| [**ashare-risk-model**](https://github.com/MXGao-A/ashare-risk-model) | Forecasting the risk of a China A-share portfolio and building lower-risk portfolios | risk forecasts unbiased out of sample (bias 1.006); minimum-variance portfolio at 13.6% vol vs 19.2% for the CSI 300 |
| [**vol-forecasting**](https://github.com/MXGao-A/vol-forecasting) | Choosing a volatility forecaster for risk limits and volatility targeting | vol-targeted CSI 300 exposure: volatility 19.5% → 14.3%, max drawdown −33% → −28% |
| [**QuantStock**](https://github.com/MXGao-A/QuantStock) | Comparing gradient boosting and deep nets for daily stock ranking, on a backtest without look-ahead and with costs | 11.7–15.4%/yr net vs 4.4% for the CSI 300 (2018–2020), with the caveat that 2.7 years is not significant |
| [**TradeRules**](https://github.com/MXGao-A/TradeRules) | Checking whether published online portfolio-selection rules survive real A-share trading | they don't: mean-reversion rules lose money after costs because daily A-share moves continue |

#### Toolkit

`Python` `C++17` `SQL` · `NumPy` `pandas` `LightGBM` `PyTorch` `cvxpy` `arch` · `OpenMP` `pybind11` · `pytest` `GitHub Actions`
