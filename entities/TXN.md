---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 49.12
quant_composite_score: 74.56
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
s5_d30: -30.25
s5_sv_pct: 49.47
s5_dtc: 3.66
s5_pc_vol: 0.626
s5_em_5d_pct: 6.26
s5_div: -0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-29"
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
wiki_state_hash: 3065784b4d73f651e9870b5291f272456fb5c977df051e0469139de3fba378dd
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 49.12 / 74.56 |
| Market Cap | $268.37B (Sweet Spot $2B-$80B: No) |
| Price | 293.69 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.810 / 0.353 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4204 / 0.5374 / 0.782 |
| Primary 0.45d Spread / OI / DTE | 13.98% / 1047 / 52 |
| 25d Skew Norm / 5d Delta | 0.1387 / 0.0042 |
| 25d Call Wing (Spread / OI) | 41.60% / 381.0 |
| 25d Put Wing (Spread / OI) | 27.27% / 649.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 28, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -30.25 | 49.47% | 3.66 | 0.6256 | 6.26% | -0.0187 | 0.0 |

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** TXN shows unusual volume drop: 3.03M vs 7.34M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `options_pc_ratio_extreme`:** TXN put/call volume ratio fell to the 4th percentile of its 1-year range (0.27): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** TXN put/call volume ratio fell to the 4th percentile of its 1-year range (0.27): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
