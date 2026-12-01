---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -59.19
quant_composite_score: 20.41
market_cap: 97490607021.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.07
s5_sv_pct: 47.79
s5_dtc: 2.13
s5_pc_vol: 0.667
s5_em_5d_pct: 4.68
s5_div: null
s5_wc_mat: 0.136
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: 1e353830d322dda039d6b617f29d0ffe0f7db3610eac359fb3b57c6a9b69c2f9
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
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.297 / 0.875 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3068 / 0.4352 / 0.705 |
| Primary 0.45d Spread / OI / DTE | 14.61% / 4 / 46 |
| 25d Skew Norm / 5d Delta | 0.0890 / N/A |
| 25d Call Wing (Spread / OI) | 32.80% / 2.0 |
| 25d Put Wing (Spread / OI) | 39.79% / 1.0 |
| Risk Note |  | convexity_gate: OI 4 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.18%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.07 | 47.79% | 2.13 | 0.6667 | 4.68% | None | 0.136 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1234.88 sits 25% above current price $984.87 for EQIX (32 analysts)
- **[medium] `sentiment_3std_deviation`:** EQIX Sentiment is significantly below, 3.2 standard deviations below baseline (current: -0.33, baseline: 0.44)
- **[medium] `sentiment_anomaly`:** EQIX showing significant sentiment anomaly: -0.33 (2.5σ below its recent baseline)
<!-- STAGE5_END -->
