---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -50.49
quant_composite_score: 24.75
market_cap: 12470819254.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.08
s5_sv_pct: 46.36
s5_dtc: 3.3
s5_pc_vol: 0.111
s5_em_5d_pct: 5.09
s5_div: -0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 584cd0532c9d9ae28954c3ddec22e8b95ddb2ed3180d327435c914c3542292e9
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -50.49 / 24.75 |
| Market Cap | $12.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.158 / 0.630 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3881 / 0.3366 / 1.153 |
| Primary 0.45d Spread / OI / DTE | 189.47% / 615 / 36 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 76.19% / 345.0 |
| Risk Note |  | convexity_gate: spread 189.5% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.26%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.08 | 46.36% | 3.3 | 0.1111 | 5.09% | -0.175 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 36% above TRMB's recorded price of $54.46 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 103% of volume, well above its 20-day avg of 13%
- **[medium] `options_skew_extreme`:** TRMB 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
