---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: EMERGING_EDGE
net_score: 49.25
quant_composite_score: 74.62
market_cap: 79764674080.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.44
s5_sv_pct: 52.59
s5_dtc: 2.42
s5_pc_vol: 0.199
s5_em_5d_pct: 3.92
s5_div: 0.277
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 1806489d872bdb202e8c7c618f12108e7fa6322f0c27285dfcb729b9437f3f82
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 49.25 / 74.62 |
| Market Cap | $79.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 561.47 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.767 / 0.308 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-26 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (8.94%), QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.44 | 52.59% | 2.42 | 0.1988 | 3.92% | 0.2768 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** NOC put/call volume ratio fell to the 3rd percentile of its 1-year range (0.20): call activity is unusually dominant relative to this stock's own history.
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bullish (0.56) while the share price fell 0.7% on Dec 1
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bullish (0.60) while the share price fell 0.7% on Dec 1
<!-- STAGE5_END -->
