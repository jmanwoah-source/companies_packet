---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -58.08
quant_composite_score: 20.96
market_cap: 104364354573.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -14.45
s5_sv_pct: 31.54
s5_dtc: 2.45
s5_pc_vol: 1.748
s5_em_5d_pct: 3.99
s5_div: -0.023
s5_wc_mat: 0.136
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: c2664013462e3ae902228a40aa15c56a2fc63cda0a6e5ea313b34b8633eef81f
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -58.08 / 20.96 |
| Market Cap | $104.36B (Sweet Spot $2B-$80B: No) |
| Price | 1054.31 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.302 / 0.866 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2834 / 0.3519 / 0.805 |
| Primary 0.45d Spread / OI / DTE | 22.89% / 120 / 28 |
| 25d Skew Norm / 5d Delta | 0.0579 / 0.0010 |
| 25d Call Wing (Spread / OI) | 66.11% / 56.0 |
| 25d Put Wing (Spread / OI) | 44.21% / 141.0 |
| Risk Note |  | convexity_gate: spread 22.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.11%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -14.45 | 31.54% | 2.45 | 1.7483 | 3.99% | -0.0234 | 0.136 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[high] `options_pc_ratio_extreme`:** EQIX put/call volume ratio reached the 99th percentile of its 1-year range (28.89): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentisense_score_3std_deviation`:** EQIX SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 41.16, baseline: 7.62)
<!-- STAGE5_END -->
