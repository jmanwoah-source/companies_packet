---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -46.5
quant_composite_score: 26.75
market_cap: 104364354573.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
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
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: e440cc9f926a2a89d6ee384c01fcdc02dad4ebbf82623fa8254e5dbb1ed4cb73
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -46.50 / 26.75 |
| Market Cap | $104.36B (Sweet Spot $2B-$80B: No) |
| Price | 1054.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.397 / 0.825 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3104 / 0.3451 / 0.899 |
| Primary 0.45d Spread / OI / DTE | 11.99% / 234 / 60 |
| 25d Skew Norm / 5d Delta | 0.0892 / -0.0522 |
| 25d Call Wing (Spread / OI) | 40.46% / 52.0 |
| 25d Put Wing (Spread / OI) | 27.71% / 23.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 51, tag: CLEAN_WINDOW)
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
