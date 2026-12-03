---
ticker: NBIS
name: "Nebius Group N.V."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -1.15
quant_composite_score: 49.43
market_cap: 21470400000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 40.93
s5_sv_pct: 40.57
s5_dtc: 1.72
s5_pc_vol: 0.592
s5_em_5d_pct: 14.64
s5_div: 0.121
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: b2d1a6659af039d659d34639ad76e7e9ac97650fbd2917acde7f11c05ddf3595
---

# Nebius Group N.V. (NBIS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -1.15 / 49.43 |
| Market Cap | $21.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 89.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.594 / 0.604 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0516 / 1.6817 / 0.625 |
| Primary 0.45d Spread / OI / DTE | 23.29% / 0 / 50 |
| 25d Skew Norm / 5d Delta | 0.0699 / -0.0547 |
| 25d Call Wing (Spread / OI) | 47.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 29.14% / 0.0 |
| Risk Note |  | convexity_gate: spread 23.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.61%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CRWV]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 40.93 | 40.57% | 1.72 | 0.5916 | 14.64% | 0.1213 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[CRWV]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $231.60 sat 126% above NBIS's price of $102.32 when this signal was computed (20 analysts)
- **[medium] `options_pc_ratio_extreme`:** NBIS put/call volume ratio fell to the 5th percentile of its 1-year range (0.51): call activity is unusually dominant relative to this stock's own history.
- **[medium] `price_sentiment_divergence`:** NBIS price up 8.7% with lower than average volume (29.17M vs 38.37M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
