# 03 ATM Cash Forecasting (and Investment Trade Forecasting)

Use cases: ATM cash forecasting, investment trade forecasting (shares the forecasting stack).

## 1. Problem framing

- **Forecast:** daily withdrawal per ATM, 1-14 days ahead, with prediction intervals. Drivers: day of week, salary and pension days, Eid and public holidays, Ramadan, month end, location type.
- **Optimise:** replenishment plan per ATM (amount, denomination mix, date) that balances idle-cash cost, cash-out risk and cash-in-transit (CIT) visit cost. This is an optimisation problem on top of the forecast, often the bigger saving.
- **Agent role:** explain the plan, flag anomalies (sudden drop = possible fault or skimming), draft CIT orders for approval.

## 2. SOTA summary

Published ATM-specific research is thin and mostly compares ARIMA/Prophet, LightGBM/RF and LSTM; classical ML is usually as good as deep learning on this data. The general forecasting field has moved to **time-series foundation models** that work zero-shot and accept covariates: Chronos-2, TimesFM 2.5/3.0, Moirai 2.0, TiRex. These are strong baselines for thousands of short, related series like an ATM fleet.

## 3. Recommended approach

1. Baseline: global LightGBM across all ATMs with calendar, holiday, Islamic-calendar and pension-day features.
2. Challenger: Chronos-2 (supports covariates) zero-shot, then fine-tuned. Compare on held-out months that include Eid.
3. Optimiser: stochastic replenishment model (newsvendor style or MILP with Gurobi/OR-Tools) using forecast quantiles.
4. Same stack for investment trade forecasting, with stricter back-testing.

## 4. Papers

| Year | Paper | Key point | Tag |
|---|---|---|---|
| 2026 | Capability-focused evaluation of TS foundation models, [arXiv 2610.26251](https://arxiv.org/abs/2610.26251) | Compares TimesFM 3.0, Chronos-2, Timer-3.5, TimesFM 2.5 | [V] |
| 2026 | Foundation models and fine-tuning for TS forecasting, [arXiv 2607.23146](https://arxiv.org/abs/2607.23146) | Chronos-2 ranked first on GIFT-Eval at April 2026 freeze | [V] |
| 2025 | Ansari et al., "Chronos-2: From Univariate to Universal Forecasting", [arXiv 2510.15821](https://arxiv.org/abs/2510.15821) | Multivariate + covariates; beats TimesFM-2.5 and TiRex on GIFT-Eval | [V] |
| 2025 | Moirai 2.0, [arXiv 2511.11698](https://arxiv.org/abs/2511.11698) | Smaller, faster TS foundation model | [V] |
| 2025 | Preprint: ML vs DL for ATM resupply timing, [Preprints.org 202505.0542](https://www.preprints.org/manuscript/202505.0542) | Classical ML strong; DL less consistent | [V] |
| 2024 | Cedolin, Orhan, Genevois, ATM cash demand with ARIMA/SARIMA/DNN/Prophet + decision support, [APJESS](https://dergipark.org.tr/en/pub/apjess/article/1360151) | End-to-end ATM cash DSS | [V] |
| 2024 | GIFT-Eval benchmark, [arXiv 2410.10393](https://arxiv.org/abs/2410.10393); leaderboard: github.com/SalesforceAIResearch/gift-eval | Standard TS FM benchmark | [V] |
| 2024 | Ansari et al., Chronos, [arXiv 2403.07815](https://arxiv.org/abs/2403.07815) | First Chronos | [F] |
| 2024 | Das et al., TimesFM, ICML 2024, [arXiv 2310.10688](https://arxiv.org/abs/2310.10688) | Google TS FM | [F] |
| 2020 | Vangala and Ravi, ATM cash demand in an Indian bank with chaos and deep learning, [arXiv 2008.10365](https://arxiv.org/abs/2008.10365) | RF best SMAPE; LSTM/1D-CNN similar. Close to South Asian context | [V] |
| 2019 | Lim et al., Temporal Fusion Transformer, [arXiv 1912.09363](https://arxiv.org/abs/1912.09363) | Interpretable multi-horizon with known future inputs | [F] |

## 5. Case studies

| Who | Result (self-reported) | Source |
|---|---|---|
| HSBC iCash (Hong Kong, 1,200 ATMs) | Third-party refills down 15%, about USD 1m saved; lead time 36 h to 15 min | [HSBC](https://hsbc.com/who-we-are/hsbc-news/icash-managing-our-atms-with-ai), [Computer Weekly](https://www.computerweekly.com/news/252488683/Artificial-intelligence-keeps-HSBC-ATMs-stocked) [V] |
| Arute Solutions Cash+ (Gurobi), 2022 | 22% less cash with same CIT fleet (simulation); 19% lower total cost in 1-month live PoC | [Gurobi case study](https://www.gurobi.com/resources/case-studies/arute-solutions-cash-keeps-atms-optimally-stocked) [V] |
| am-bits (unnamed bank) | Allocated funds down up to 30% | [am-bits](https://am-bits.com/en/cases/cash-flow-optimization-in-atm-network-system) [V] |
| Industry overview | ATMIA article on AI in ATM cash management | [ATMIA](https://www.atmia.com/news/exploring-ais-impact-on-atm-cash-management-efficiency/21139/) [V] |

## 6. POC metrics

MASE / WAPE per ATM, quantile loss (P10/P50/P90), cash-out events avoided, idle-cash reduction (PKR), CIT visits per month. Back-test must include at least one Eid period.

## 7. Risks and open questions

- Need 2+ years of daily per-ATM data and CIT cost and contract terms.
- Cash-out events censor demand (true demand unseen when ATM empty).
- Confirm whether replenishment is bank-run or outsourced CIT, which changes the optimiser constraints.

---
Part of [banking-ai-sota](https://github.com/msshahzaib777/banking-ai-sota): state-of-the-art notes for AI use cases in banking.
