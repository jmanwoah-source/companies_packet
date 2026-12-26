---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 28.59
quant_composite_score: 64.29
market_cap: 268365111300.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.53
s5_sv_pct: 24.22
s5_dtc: 3.66
s5_pc_vol: 0.271
s5_em_5d_pct: 5.29
s5_div: 0.083
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 16783e910893ca5b12877ea63c43745b51c944df56eb492bd749f2621f8dbfe7
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.59 / 64.29 |
| Market Cap | $268.37B (Sweet Spot $2B-$80B: No) |
| Price | 293.69 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.689 / 0.440 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4156 / 0.5735 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 11.58% / 221 / 57 |
| 25d Skew Norm / 5d Delta | 0.1345 / 0.0477 |
| 25d Call Wing (Spread / OI) | 18.70% / 379.0 |
| 25d Put Wing (Spread / OI) | 12.64% / 637.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 31, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.53 | 24.22% | 3.66 | 0.2707 | 5.29% | 0.083 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[MPWR]], [[NXPI]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** TXN put/call volume ratio fell to the 4th percentile of its 1-year range (0.27): call activity is unusually dominant relative to this stock's own history.
- **[high] `volume_drop_anomaly`:** TXN shows unusual volume drop: 2.07M vs 7.56M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** TXN shows unusual volume drop: 3.43M vs 7.76M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
