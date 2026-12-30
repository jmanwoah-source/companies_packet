---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 42.94
quant_composite_score: 71.47
market_cap: 268365111300.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -40.57
s5_sv_pct: 42.78
s5_dtc: 3.66
s5_pc_vol: 0.932
s5_em_5d_pct: 6.46
s5_div: -0.022
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 5243ce90fa65c6414f26f8720e91c96e75819e122f883f2980b38cca999e6822
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.94 / 71.47 |
| Market Cap | $268.37B (Sweet Spot $2B-$80B: No) |
| Price | 293.69 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.760 / 0.370 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4485 / 0.5387 / 0.833 |
| Primary 0.45d Spread / OI / DTE | 18.37% / 1048 / 51 |
| 25d Skew Norm / 5d Delta | 0.1137 / -0.0208 |
| 25d Call Wing (Spread / OI) | 28.57% / 120.0 |
| 25d Put Wing (Spread / OI) | 16.61% / 748.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SMH (4.47%), XSD (2.59%), GRID (1.20%), QTUM (1.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-03T00:51Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 15% / N/A |
| 10-K Corpus / Degraded | 261 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | The primary structural risk is not immediate insolvency but the potential for margin compression if the cyclical semiconductor upturn reverses, given the company's exposure to industrial and automotive end-markets which are sensitive to macroeconomic slowdowns. |
| Tribunal Summary | Texas Instruments presents a fortress balance sheet with a high Altman Z-score and negligible dilution, making a fundamental collapse unlikely in the near term. However, the long thesis is vulnerable to the cyclical nature of the industrial semiconductor market, where any macroeconomic contraction could lead to sharp inventory destocking by customers. The lack of specific customer concentration data in the provided slice prevents identifying a single point of failure, but the broad exposure to industrial end-markets means the company is a beta play on global manufacturing health. The bear case |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -40.57 | 42.78% | 3.66 | 0.9319 | 6.46% | -0.0223 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** TXN shows unusual volume drop: 2.93M vs 7.17M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** TXN shows unusual volume drop: 3.03M vs 7.34M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** TXN put/call volume ratio fell to the 4th percentile of its 1-year range (0.27): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
