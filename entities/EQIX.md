---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -45.36
quant_composite_score: 27.32
market_cap: 104364354573.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.91
s5_sv_pct: 26.59
s5_dtc: 2.45
s5_pc_vol: 2.512
s5_em_5d_pct: 3.58
s5_div: -0.186
s5_wc_mat: 0.136
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: bd8be6fd4548d1377031230ea34318e7593d10a6ea995085ab1db312374a6784
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -45.36 / 27.32 |
| Market Cap | $104.36B (Sweet Spot $2B-$80B: No) |
| Price | 1054.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.200 / 0.616 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3103 / 0.2670 / 1.162 |
| Primary 0.45d Spread / OI / DTE | 21.15% / 13 / 58 |
| 25d Skew Norm / 5d Delta | 0.0912 / 0.0333 |
| 25d Call Wing (Spread / OI) | 47.06% / 63.0 |
| 25d Put Wing (Spread / OI) | 37.47% / 43.0 |
| Risk Note |  | convexity_gate: spread 21.2%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.11%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.91 | 26.59% | 2.45 | 2.5117 | 3.58% | -0.1863 | 0.136 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[GDS]]

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[high] `options_pc_ratio_extreme`:** EQIX put/call volume ratio reached the 99th percentile of its 1-year range (28.89): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentisense_score_3std_deviation`:** EQIX SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 41.16, baseline: 7.62)
<!-- STAGE5_END -->
