---
ticker: POWI
name: "Power Integrations, Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 72.03
quant_composite_score: 86.02
market_cap: 2415778860.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.73
s5_sv_pct: 78.49
s5_dtc: 5.12
s5_pc_vol: 0.111
s5_em_5d_pct: 8.8
s5_div: 0.078
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: ea3d40e802ca272d2752d301bcaf52e55222e57af2c155b0462d730a3c057176
---

# Power Integrations, Inc. (POWI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 72.03 / 86.02 |
| Market Cap | $2.42B (Sweet Spot $2B-$80B: Yes) |
| Price | 43.23 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.841 / 0.069 |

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

- Earnings: None scheduled in window
- Constituent ETFs: XSD (2.74%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DIOD]], [[MPWR]], [[NVTS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.73 | 78.49% | 5.12 | 0.1111 | 8.8% | 0.0778 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[DIOD]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $58.50 sat 36% above POWI's price of $42.93 when this signal was computed (4 analysts)
- **[medium] `options_skew_extreme`:** POWI 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** POWI price up 4.4% with lower than average volume (467.21K vs 752.64K average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
