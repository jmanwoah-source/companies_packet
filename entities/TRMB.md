---
ticker: TRMB
name: "Trimble Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -61.8
quant_composite_score: 19.1
market_cap: 12470819254.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -31.65
s5_sv_pct: 59.59
s5_dtc: 2.69
s5_pc_vol: 0.003
s5_em_5d_pct: 4.33
s5_div: -0.175
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- etf/grid
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 6fe524c594ac3d34787fbdb7bf4dbffde71ac2e2adfa895741252556d900026b
---

# Trimble Inc. (TRMB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -61.80 / 19.10 |
| Market Cap | $12.47B (Sweet Spot $2B-$80B: Yes) |
| Price | 54.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.209 / 0.823 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3591 / 0.3371 / 1.065 |
| Primary 0.45d Spread / OI / DTE | 132.67% / 614 / 38 |
| 25d Skew Norm / 5d Delta | 0.2211 / N/A |
| 25d Call Wing (Spread / OI) | 102.70% / 1768.0 |
| 25d Put Wing (Spread / OI) | 167.35% / 345.0 |
| Risk Note |  | convexity_gate: spread 132.7% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.26%), GRID (0.05%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ADSK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -31.65 | 59.59% | 2.69 | 0.0031 | 4.33% | -0.175 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $74.18 was 35% above TRMB's recorded price of $54.82 (11 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on TRMB surged to 256% of volume, well above its 20-day avg of 12%
- **[medium] `options_pc_ratio_extreme`:** TRMB put/call volume ratio fell to the 1st percentile of its 1-year range (0.00): call activity is unusually dominant relative to this stock's own history.
<!-- STAGE5_END -->
