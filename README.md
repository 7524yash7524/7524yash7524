<p align="center">
  <img src="./assets/header.svg" alt="Yash Chitransh — M.Sc. Mathematics & Scientific Computing, NIT Warangal" width="100%">
</p>

<p align="center">
  <img src="./assets/typing.svg" alt="Forecasting time series with honest uncertainty | Open-source contributor to sktime | Conformal prediction · Chronos-2 calibration audit | Data Scientist / Quant | Turning math into insights" width="100%">
</p>

<p align="center">
  <a href="https://7524yash7524.github.io"><img src="https://img.shields.io/badge/Website-7524yash7524.github.io-2DD4BF?style=for-the-badge&logo=githubpages&logoColor=white" alt="Personal website"></a>
  <a href="https://doi.org/10.2139/ssrn.7300198"><img src="https://img.shields.io/badge/SSRN-Paper-1A5A96?style=for-the-badge" alt="SSRN paper"></a>
  <a href="https://github.com/sktime/sktime/pulls?q=is%3Apr+author%3A7524yash7524"><img src="https://img.shields.io/badge/sktime-contributor-0B4F6C?style=for-the-badge&logo=github&logoColor=white" alt="sktime contributor"></a>
  <a href="https://medium.com/@ysrivastava470"><img src="https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white" alt="Medium"></a>
  <a href="https://www.linkedin.com/in/yash-chitransh-4b108b2aa"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

<h3 align="center"><i>“The true logic for this world is the calculus of probabilities.”</i></h3>
<p align="center">— James Clerk Maxwell, in a letter to Lewis Campbell, 1850</p>


I'm an M.Sc. student in Mathematics & Scientific Computing at **NIT Warangal**. Most of my work asks one question: **when a model gives you a range, can you trust it?** I measure how honest forecast uncertainty really is, correct it with conformal prediction, and build the systems around it, from SQL databases to dashboards.

**Interests:** time-series forecasting · uncertainty quantification · conformal prediction · financial analytics and risk · statistical learning · reproducible research

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## 🚀 Selected work

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/7524yash7524/conformal-prediction_project"><img src="./assets/calibration.svg" alt="Chronos-2 on Sensex at a 16-day horizon: target 80%, raw 75.2%, after conformal correction 78.7%" width="100%"></a>
<h3>📊 Chronos-2 Calibration Audit</h3>
<b>Problem:</b> do a foundation model's 80% forecast intervals really cover 80% of outcomes?<br>
<b>Approach:</b> rolling zero-shot Chronos-2 forecasts on Sensex and Nifty 50; coverage by horizon and volatility regime; split and adaptive conformal correction.<br>
<b>Result:</b> 75.2% raw → 78.7% after adaptive conformal at day 16 (Sensex, 141 test windows). Calibration flips between volatility regimes as the horizon grows.<br>
<b>Limit:</b> market data is not exchangeable, so the 80% guarantee does not fully hold.<br>
<sub>Python · Chronos-2 · NumPy · statsmodels</sub><br>
<a href="https://github.com/7524yash7524/conformal-prediction_project">Code</a> · <a href="https://doi.org/10.2139/ssrn.7300198">Paper (SSRN)</a>
</td>
<td width="50%" valign="top">
<a href="https://github.com/7524yash7524/customer-churn-risk-analytics"><img src="https://raw.githubusercontent.com/7524yash7524/customer-churn-risk-analytics/main/docs/dashboard.jpg" alt="Customer Retention Risk Dashboard" width="100%"></a>
<h3>🎯 Customer Retention Risk & Targeting</h3>
<b>Problem:</b> who is worth a retention offer, not just who is likely to leave?<br>
<b>Approach:</b> gradient boosting with isotonic calibration, then customers ranked by expected return on a $50 offer.<br>
<b>Result:</b> ROC-AUC 0.845 on 1,409 held-out customers; $122,995 expected net gain vs $27,164 for a "50%+ risk" rule.<br>
<b>Limit:</b> the dollar figures are model expectations under illustrative cost and lift assumptions, not campaign results.<br>
<sub>Python · scikit-learn · Streamlit</sub><br>
<a href="https://github.com/7524yash7524/customer-churn-risk-analytics">Code</a> · <a href="https://customer-churn-risk-analytics-bogmrxieudfevykczcxoht.streamlit.app/">Live demo</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/7524yash7524/coverage-aware-guardrails"><img src="https://raw.githubusercontent.com/7524yash7524/coverage-aware-guardrails/main/docs/dashboard.jpg" alt="Coverage-Aware Guardrails dashboard" width="100%"></a>
<h3>🛡️ Coverage-Aware Guardrails</h3>
<b>Problem:</b> one global threshold on an AI checker's score over-flags some products and misses risk in others.<br>
<b>Approach:</b> conformal risk control calibrated separately per use case, each with its own target miss rate, plus a review band.<br>
<b>Result:</b> over 60 repeated runs the average miss rate stayed at or near its target (4.06% vs 5%, 15.61% vs 15%). Accenture Innovation Challenge 2026, Round 2.<br>
<b>Limit:</b> simulated data; a single run can be far off target, and it did not clearly beat a simpler per-bucket baseline.<br>
<sub>Python · NumPy · Streamlit</sub><br>
<a href="https://github.com/7524yash7524/coverage-aware-guardrails">Code</a> · <a href="https://coverage-aware-guardrails-dwuy4twdkxehhtjrvbkvgx.streamlit.app/">Live demo</a>
</td>
<td width="50%" valign="top">

```text
BankCore — double-entry ledger in SQL Server

transfer   account A ──▶ account B
ledger     1 debit (A) + 1 credit (B)
trigger    Σ debits = Σ credits  ✔
locks      A and B, in a fixed order
audit      insert · update · delete
```

<h3>🏦 BankCore: Banking Database in SQL Server</h3>
<b>Problem:</b> a bank database must never create or lose money, even when two transfers hit the same account at once.<br>
<b>Approach:</b> T-SQL schema with a transfer procedure that locks rows in a fixed order, a trigger that rejects unbalanced postings, and audit triggers.<br>
<b>Result:</b> 100,000+ synthetic transactions, integrity tests, and analytics with CTEs and window functions.<br>
<b>Limit:</b> synthetic data; a learning project, not production banking software.<br>
<sub>T-SQL · SQL Server</sub><br>
<a href="https://github.com/7524yash7524/BankCore-SQLServer">Code</a>
</td>
</tr>
</table>

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## 📄 Research and talks

- **Paper:** *Regime-Conditional Miscalibration of Chronos-2 in Indian Equity Forecasting: A Calibration Audit with Conformal Correction*. Yash Chitransh, SSRN, 2026. [doi.org/10.2139/ssrn.7300198](https://doi.org/10.2139/ssrn.7300198) · [code](https://github.com/7524yash7524/conformal-prediction_project)
- **Talk:** "The Confidence Trap", Department of Mathematics colloquium, NIT Warangal, October 2026.

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## 🌱 Open source

Contributing to [**sktime**](https://github.com/sktime/sktime), the unified Python framework for machine learning with time series.

<p align="center">
  <img src="./assets/gitgraph.svg" alt="Git graph of my sktime pull requests: #11464 and #11469 merged, #11692 in review" width="100%">
</p>

**Merged**

| Pull request | What it changed |
|---|---|
| [#11464](https://github.com/sktime/sktime/pull/11464) · `CutoffSplitter` docs | Fixed the test-window formula in the docstring and added a fold diagram. Shipped in sktime 1.3.0 |
| [#11469](https://github.com/sktime/sktime/pull/11469) · `AutoETS` bug fix | `predict_interval` crashed for multiplicative models because the random seed was passed nested in `simulate_kwargs`. Fix plus a regression test. Merged December 2026 |

**Open, in review**

| Pull request | What it changes |
|---|---|
| [#11692](https://github.com/sktime/sktime/pull/11692) · `StatsModelsTheta` | A new forecaster interfacing statsmodels' `ThetaModel`, with prediction intervals |

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## 🧰 More projects

| Project | What it shows | Stack |
|---|---|---|
| ⚡ [Energy Market Pulse](https://github.com/7524yash7524/energy-market-pulse) | Oil, gas and India power-mix data from Python into SQL, then ARIMA forecasts. Brent 1-month MAPE 6.33% vs 6.65% naive; its 80% range covered 91.7% of outcomes, so it was too cautious | Python, SQLite, statsmodels |
| 📈 [Sensex model comparison](https://github.com/7524yash7524/Comparative-Evaluation-of-Classical-Statistical-Time-Series-Models-for-Equity-Index-Forecasting) | Nine classical models compared on BSE Sensex. Best: SARIMAX with USD/INR, 1.75% MAPE with a 20-day refit ([app](https://equity-index-forecasting.streamlit.app/)) | Python, statsmodels, Streamlit |
| ♟️ [Chess Dashboard + ML](https://github.com/7524yash7524/chess-dashboard-improved) | Win-probability model (ROC-AUC 0.838) and ARIMA rating forecaster with conformal intervals, on 3,797 of my own games | Python, scikit-learn, statsmodels |
| 📄 [Resume–JD Matcher](https://github.com/7524yash7524/resume-jd-matcher) | Scores resume-to-job fit with sentence embeddings and a skill list; tested with CI | Python, sentence-transformers, Streamlit |
| 💊 [Antidiabetic Drug Forecasting](https://github.com/7524yash7524/antidiabetic-drug-forecasting-australia) | SARIMA forecast of monthly prescriptions in Australia: 7.90% MAPE vs 12.69% seasonal naive | Python, statsmodels |

<p align="center">
  <a href="https://github.com/7524yash7524/chess-dashboard-improved"><img src="./assets/chess.svg" alt="Chess x Machine Learning: 3,797 personal games, ROC-AUC 0.838, chess.com 888yashu888" width="100%"></a>
</p>

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## 🎓 Education and achievements

- **M.Sc. Mathematics & Scientific Computing**, National Institute of Technology Warangal (2025 – 2027)
- **B.Sc. Mathematics & Statistics**, University of Lucknow
- **IIT JAM, All India Rank 216** (Mathematical Statistics)
- **HackerRank Orchestrate** (October 2026), a 24-hour AI agent hackathon: rank 472 of 4,094

**Toolkit:** Python · SQL (SQL Server, SQLite) · pandas · NumPy · scikit-learn · statsmodels · sktime · Chronos-2 · Streamlit · Plotly · Matplotlib · Git · R (basics)

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

## ✍️ Writing

I write on [Medium](https://medium.com/@ysrivastava470) to learn by teaching. Latest:

- [How Do You Actually Measure "Trust"? PIT Histograms and Empirical Coverage, Explained](https://medium.com/towards-artificial-intelligence/how-do-you-actually-measure-trust-pit-histograms-and-empirical-coverage-explained-e5ba8786ecb7) · Towards AI
- [Why "Accurate" Isn't the Same as "Trustworthy": Calibration vs. Accuracy in Forecasting](https://medium.com/towards-artificial-intelligence/why-accurate-isnt-the-same-as-trustworthy-calibration-vs-accuracy-in-forecasting-0dad54a0d098) · Towards AI
- [The Rupee Knows Before the Market Does](https://medium.com/@ysrivastava470/title-the-rupee-knows-before-the-market-does-63f3ee46f4f9) · Sensex series, part 3

**Now:** contributing forecasting fixes to sktime, and learning deep learning and NLP from first principles (bag of words → embeddings → RNN/LSTM → Transformer).

<p align="center"><img src="./assets/divider.svg" alt="" width="100%"></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/7524yash7524/7524yash7524/output/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/7524yash7524/7524yash7524/output/github-snake.svg">
    <img alt="Snake eating my GitHub contribution graph" src="https://raw.githubusercontent.com/7524yash7524/7524yash7524/output/github-snake.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://7524yash7524.github.io">Website</a> ·
  <a href="https://www.linkedin.com/in/yash-chitransh-4b108b2aa">LinkedIn</a> ·
  <a href="https://medium.com/@ysrivastava470">Medium</a> ·
  <a href="https://doi.org/10.2139/ssrn.7300198">SSRN</a> ·
  <a href="https://www.chess.com/member/888yashu888">Chess.com</a>
</p>

<p align="center">
  <img src="./assets/footer.svg" alt="Far better an approximate answer to the right question, which is often vague, than an exact answer to the wrong question, which can always be made precise. John W. Tukey, 1962." width="100%">
</p>
