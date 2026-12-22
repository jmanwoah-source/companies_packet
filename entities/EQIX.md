---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -51.51
quant_composite_score: 24.25
market_cap: 104364354573.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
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
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: f3794e1e27ba3ce61d3ca2af7e4b707fb31f652909a3dfd25c1f16ea73c6e3fd
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -51.51 / 24.25 |
| Market Cap | $104.36B (Sweet Spot $2B-$80B: No) |
| Price | 1054.31 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.285 / 0.769 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3189 / 0.2857 / 1.116 |
| Primary 0.45d Spread / OI / DTE | 16.36% / 9 / 59 |
| 25d Skew Norm / 5d Delta | 0.1072 / 0.0237 |
| 25d Call Wing (Spread / OI) | 37.08% / 52.0 |
| 25d Put Wing (Spread / OI) | 31.26% / 23.0 |
| Risk Note |  | convexity_gate: OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 50, tag: CLEAN_WINDOW)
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
