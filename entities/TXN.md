---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 7.39
quant_composite_score: 53.7
market_cap: 252063454500.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -23.91
s5_sv_pct: 48.27
s5_dtc: 2.66
s5_pc_vol: 1.763
s5_em_5d_pct: 6.74
s5_div: 0.019
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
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
wiki_state_hash: 545470fdc375b785430d4f1aa52c99f90f6e71f58487bd12e9bc66d2665ba173
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 7.39 / 53.70 |
| Market Cap | $252.06B (Sweet Spot $2B-$80B: No) |
| Price | 275.85 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.509 / 0.447 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4891 / 0.8220 / 0.595 |
| Primary 0.45d Spread / OI / DTE | 11.47% / 164 / 43 |
| 25d Skew Norm / 5d Delta | 0.1317 / 0.0089 |
| 25d Call Wing (Spread / OI) | 43.70% / 0.0 |
| 25d Put Wing (Spread / OI) | 29.81% / 17.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -23.91 | 48.27% | 2.66 | 1.7631 | 6.74% | 0.0189 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ADI]], [[QCOM]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** TXN price up 5.5% with significantly lower volume (0 vs 6.86M average, 0.0x), weak move that may not be sustainable
- **[high] `trending_stock_bullish`:** TXN is trending bullish with a 5.5% price move and positive sentiment shift
- **[medium] `analyst_target_divergence`:** Analyst mean target $339.44 was 31% above TXN's recorded price of $259.04 (18 analysts)
<!-- STAGE5_END -->
