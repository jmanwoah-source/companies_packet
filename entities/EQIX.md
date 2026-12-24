---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -48.98
quant_composite_score: 25.51
market_cap: 104364354573.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.88
s5_sv_pct: 37.13
s5_dtc: 2.45
s5_pc_vol: 1.423
s5_em_5d_pct: 3.44
s5_div: -0.119
s5_wc_mat: 0.136
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 29ac4eb2a40475e4abdf800a0cb9587f7ceeccd3615c3304d03b41e4533bed72
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -48.98 / 25.51 |
| Market Cap | $104.36B (Sweet Spot $2B-$80B: No) |
| Price | 1054.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.183 / 0.638 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3025 / 0.2572 / 1.176 |
| Primary 0.45d Spread / OI / DTE | 9.57% / 239 / 57 |
| 25d Skew Norm / 5d Delta | 0.1289 / 0.0710 |
| 25d Call Wing (Spread / OI) | 35.96% / 11.0 |
| 25d Put Wing (Spread / OI) | 18.59% / 27.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (14.11%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.88 | 37.13% | 2.45 | 1.4226 | 3.44% | -0.1187 | 0.136 |

### PRO Anomalies
- **[medium] `short_interest_spike`:** Short interest in EQIX rose 23% to 1.97M shares (2.0% of float, ~2.5 days to cover)
- **[high] `options_pc_ratio_extreme`:** EQIX put/call volume ratio reached the 99th percentile of its 1-year range (28.89): put activity is unusually heavy relative to this stock's own history.
- **[medium] `sentisense_score_3std_deviation`:** EQIX SentiSense Score is significantly above, 3.3 standard deviations above baseline (current: 41.16, baseline: 7.62)
<!-- STAGE5_END -->
