---
ticker: NOC
name: "Northrop Grumman Corporation"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: 28.6
quant_composite_score: 64.3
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
s5_d30: 22.54
s5_sv_pct: 40.68
s5_dtc: 2.42
s5_pc_vol: 0.496
s5_em_5d_pct: 3.51
s5_div: 0.271
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 40f1fae051579e9ef7f38031f7ac4ddda079f40f53dfa579d10d6abea8589520
---

# Northrop Grumman Corporation (NOC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 28.60 / 64.30 |
| Market Cap | $79.76B (Sweet Spot $2B-$80B: Yes) |
| Price | 561.47 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.600 / 0.350 |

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

- Earnings: 2027-01-26 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: SHLD (8.94%), QTUM (1.55%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[GD]], [[LHX]], [[LMT]], [[RTX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.54 | 40.68% | 2.42 | 0.4958 | 3.51% | 0.2705 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LMT]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bullish (0.56) while the share price fell 0.7% on Dec 1
- **[medium] `sentiment_price_divergence`:** NOC sentiment reads bullish (0.60) while the share price fell 0.7% on Dec 1
- **[medium] `sentiment_anomaly`:** NOC showing significant sentiment anomaly: 0.86 (2.9σ above its recent baseline)
<!-- STAGE5_END -->
