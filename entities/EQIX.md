---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -59.19
quant_composite_score: 20.41
market_cap: 97490607021.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -22.87
s5_sv_pct: 67.03
s5_dtc: 2.13
s5_pc_vol: 0.78
s5_em_5d_pct: 4.61
s5_div: 0.026
s5_wc_mat: 0.136
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 16cf17fa21f63592fb7886a924de2afea2f2e422456c818ab59fba0a754b7bda
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -59.19 / 20.41 |
| Market Cap | $97.49B (Sweet Spot $2B-$80B: No) |
| Price | 984.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.297 / 0.875 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2926 / 0.4034 / 0.725 |
| Primary 0.45d Spread / OI / DTE | 26.01% / 7 / 45 |
| 25d Skew Norm / 5d Delta | 0.1247 / N/A |
| 25d Call Wing (Spread / OI) | 66.67% / 23.0 |
| 25d Put Wing (Spread / OI) | 44.20% / 1352.0 |
| Risk Note |  | convexity_gate: spread 26.0%; OI 7 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -22.87 | 67.03% | 2.13 | 0.7803 | 4.61% | 0.0262 | 0.136 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1234.88 sits 25% above current price $983.30 for EQIX (32 analysts)
- **[high] `volume_spike_anomaly`:** EQIX shows unusual volume spike: 2.48M vs 762.38K average (3.3x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_3std_deviation`:** EQIX Sentiment is significantly below, 3.2 standard deviations below baseline (current: -0.33, baseline: 0.44)
<!-- STAGE5_END -->
