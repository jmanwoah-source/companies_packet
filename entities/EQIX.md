---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -51.47
quant_composite_score: 24.26
market_cap: 97583656023.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.78
s5_sv_pct: 47.19
s5_dtc: 2.45
s5_pc_vol: 1.663
s5_em_5d_pct: 4.54
s5_div: -0.221
s5_wc_mat: 0.136
s5_updated: "2026-12-16"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f027d03d382df3cdbeb02ba06406553a8b7d5616172b747a508c32fbf57da7f7
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.47 / 24.26 |
| Market Cap | $97.58B (Sweet Spot $2B-$80B: No) |
| Price | 985.81 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.285 / 0.769 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3132 / 0.3461 / 0.905 |
| Primary 0.45d Spread / OI / DTE | 19.54% / 40 / 30 |
| 25d Skew Norm / 5d Delta | 0.1414 / 0.0580 |
| 25d Call Wing (Spread / OI) | 57.60% / 109.0 |
| 25d Put Wing (Spread / OI) | 23.15% / 54.0 |
| Risk Note |  | convexity_gate: spread 19.5%; OI 40 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (13.95%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.78 | 47.19% | 2.45 | 1.6626 | 4.54% | -0.2208 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[medium] `sentisense_score_3std_deviation`:** EQIX SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 41.16, baseline: 7.62)
- **[medium] `price_sentiment_divergence`:** EQIX price up 4.3% with significantly lower volume (0 vs 682.09K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
