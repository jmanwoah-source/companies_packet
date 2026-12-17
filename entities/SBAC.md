---
ticker: SBAC
name: "SBA Communications Corporation"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -2.91
quant_composite_score: 48.55
market_cap: 18828368400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 51.94
s5_dtc: 3.46
s5_pc_vol: 0.294
s5_em_5d_pct: 4.61
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 4d0c41b9c362d565f7e2303cac2822d3b33a43d2f054c2ab5c288cd727c47e2e
---

# SBA Communications Corporation (SBAC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -2.91 / 48.55 |
| Market Cap | $18.83B (Sweet Spot $2B-$80B: Yes) |
| Price | 180.30 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.457 / 0.482 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3020 / 0.3028 / 0.997 |
| Primary 0.45d Spread / OI / DTE | 22.22% / 13 / 29 |
| 25d Skew Norm / 5d Delta | 0.0639 / 0.0857 |
| 25d Call Wing (Spread / OI) | 164.36% / 38.0 |
| 25d Put Wing (Spread / OI) | 122.69% / 4.0 |
| Risk Note |  | convexity_gate: spread 22.2%; OI 13 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (5.26%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[AMT]], [[CCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 51.94% | 3.46 | 0.2941 | 4.61% | None | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on SBAC surged to 24% of volume, well above its 20-day avg of 16%
- **[medium] `options_pc_ratio_extreme`:** SBAC put/call volume ratio reached the 96th percentile of its 1-year range (13.00): put activity is unusually heavy relative to this stock's own history.
- **[high] `mentions_3std_deviation`:** SBAC Mentions is significantly above, 4.1 standard deviations above baseline (current: 17.00, baseline: 4.00)
<!-- STAGE5_END -->
