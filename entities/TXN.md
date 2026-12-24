---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.33
quant_composite_score: 69.67
market_cap: 274039623000.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.86
s5_sv_pct: 39.87
s5_dtc: 2.66
s5_pc_vol: 1.127
s5_em_5d_pct: 5.23
s5_div: 0.12
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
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
wiki_state_hash: 9a8645467741f83ec44201cc8606bbe1ec1134540046faeaff76a3c3d2dce21a
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.33 / 69.67 |
| Market Cap | $274.04B (Sweet Spot $2B-$80B: No) |
| Price | 299.90 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.731 / 0.377 |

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

- Earnings: 2027-01-26 (days: 33, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: SMH (6.16%), XSD (3.10%), QTUM (1.38%), GRID (1.28%)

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
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.86 | 39.87% | 2.66 | 1.127 | 5.23% | 0.1198 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[MCHP]], [[MPWR]]

### PRO Anomalies
- **[medium] `volume_drop_anomaly`:** TXN shows unusual volume drop: 3.43M vs 7.76M average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `trending_stock_bearish`:** TXN is trending bearish with a -2.4% price move and negative sentiment shift
- **[medium] `price_sentiment_divergence`:** TXN price down 2.4% with lower than average volume (5.17M vs 7.91M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
