---
ticker: TXN
name: "Texas Instruments Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: 39.31
quant_composite_score: 69.65
market_cap: 274039623000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.1
s5_sv_pct: 50.5
s5_dtc: 2.66
s5_pc_vol: 0.524
s5_em_5d_pct: 6.19
s5_div: 0.022
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/grid
- etf/qtum
- etf/smh
- etf/xsd
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c3c74b38f49813ec6633c40f57a43f042990b9407aeeaddbd45014043792adea
---

# Texas Instruments Incorporated (TXN)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 39.31 / 69.65 |
| Market Cap | $274.04B (Sweet Spot $2B-$80B: No) |
| Price | 299.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.648 / 0.295 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4506 / 0.8543 / 0.527 |
| Primary 0.45d Spread / OI / DTE | 19.01% / 2 / 42 |
| 25d Skew Norm / 5d Delta | 0.0868 / N/A |
| 25d Call Wing (Spread / OI) | 43.75% / 0.0 |
| 25d Put Wing (Spread / OI) | 36.20% / 30.0 |
| Risk Note |  | convexity_gate: spread 19.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 38, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADI]], [[MCHP]], [[MPWR]], [[NXPI]], [[QCOM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.1 | 50.5% | 2.66 | 0.5238 | 6.19% | 0.0221 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** TXN price up 6.4% with significantly lower volume (0 vs 6.94M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** TXN price up 5.5% with significantly lower volume (0 vs 6.86M average, 0.0x), weak move that may not be sustainable
- **[high] `trending_stock_bullish`:** TXN is trending bullish with a 5.5% price move and positive sentiment shift
<!-- STAGE5_END -->
