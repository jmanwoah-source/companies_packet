---
ticker: ESTC
name: "Elastic N.V."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 41.39
quant_composite_score: 70.69
market_cap: 8908337594.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.91
s5_sv_pct: 61.83
s5_dtc: 2.63
s5_pc_vol: 0.599
s5_em_5d_pct: 7.01
s5_div: -0.134
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 42a63cd9342eefe95cc442e9e05572f5cf530ef71bdedf75f2baba151443c398
---

# Elastic N.V. (ESTC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 41.39 / 70.69 |
| Market Cap | $8.91B (Sweet Spot $2B-$80B: Yes) |
| Price | 84.28 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.716 / 0.341 |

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

- Earnings: 2026-11-19 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: QTUM (2.06%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MDB]], [[SNOW]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.91 | 61.83% | 2.63 | 0.5985 | 7.01% | -0.1343 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNOW]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $101.96 sat 26% above ESTC's price of $80.47 when this signal was computed (26 analysts)
- **[medium] `trending_stock_bearish`:** ESTC is trending bearish with a -3.3% price move and negative sentiment shift
- **[medium] `price_sentiment_divergence`:** ESTC price down 3.3% with lower than average volume (1.69M vs 2.58M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
