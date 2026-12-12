---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 10.54
quant_composite_score: 55.27
market_cap: 252063454500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 3.6
s5_sv_pct: 41.92
s5_dtc: 2.66
s5_pc_vol: 0.683
s5_em_5d_pct: 7.08
s5_div: -0.034
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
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
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 4f9289bd8a5fd20b6e6aad71feeebdd687c3c149648a485f78639265dff6ef5c
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.54 / 55.27 |
| Market Cap | $252.06B (Sweet Spot $2B-$80B: No) |
| Price | 275.85 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.514 / 0.424 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4855 / 0.7819 / 0.621 |
| Primary 0.45d Spread / OI / DTE | 18.68% / 748 / 35 |
| 25d Skew Norm / 5d Delta | 0.1228 / 0.0127 |
| 25d Call Wing (Spread / OI) | 49.35% / 784.0 |
| 25d Put Wing (Spread / OI) | 20.07% / 1626.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 45, tag: CLEAN_WINDOW)
- Constituent ETFs: SMH (6.47%), XSD (3.30%), QTUM (1.36%), GRID (1.23%)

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
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.6 | 41.92% | 2.66 | 0.6834 | 7.08% | -0.0341 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[MPWR]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $342.24 was 26% above TXN's recorded price of $269.79 (29 analysts)
- **[medium] `sentiment_price_divergence`:** TXN sentiment reads bullish (0.51) while the share price fell 5.2% on Dec 10
- **[high] `trending_stock_bearish`:** TXN is trending bearish with a -5.2% price move and negative sentiment shift
<!-- STAGE5_END -->
