---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -64.36
quant_composite_score: 17.82
market_cap: 97583656023.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.23
s5_sv_pct: 47.21
s5_dtc: 2.45
s5_pc_vol: 28.891
s5_em_5d_pct: 4.4
s5_div: -0.129
s5_wc_mat: 0.136
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3d7a1d3f071cd4a280c28332e872307b42efbcb4cedacb6b582555c5e722418b
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -64.36 / 17.82 |
| Market Cap | $97.58B (Sweet Spot $2B-$80B: No) |
| Price | 985.81 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.263 / 0.913 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2828 / 0.3488 / 0.811 |
| Primary 0.45d Spread / OI / DTE | 31.20% / 100 / 29 |
| 25d Skew Norm / 5d Delta | 0.0835 / 0.0001 |
| 25d Call Wing (Spread / OI) | 60.08% / 55.0 |
| 25d Put Wing (Spread / OI) | 53.20% / 87.0 |
| Risk Note |  | convexity_gate: spread 31.2% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 55, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.23 | 47.21% | 2.45 | 28.8913 | 4.4% | -0.1285 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[high] `options_pc_ratio_extreme`:** EQIX put/call volume ratio reached the 99th percentile of its 1-year range (28.89): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentisense_score_3std_deviation`:** EQIX SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 41.16, baseline: 7.62)
<!-- STAGE5_END -->
