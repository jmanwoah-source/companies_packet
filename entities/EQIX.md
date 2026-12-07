---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -44.46
quant_composite_score: 27.77
market_cap: 100425610116.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -24.07
s5_sv_pct: 48.27
s5_dtc: 2.13
s5_pc_vol: 1.252
s5_em_5d_pct: 4.13
s5_div: 0.075
s5_wc_mat: 0.136
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
wiki_state_hash: 62c813d0852570a5c8e7c5a9d9a568bc8ca687a6a3c84ef41457bee29b251aa8
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -44.46 / 27.77 |
| Market Cap | $100.43B (Sweet Spot $2B-$80B: No) |
| Price | 1014.52 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.287 / 0.694 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (14.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[GDS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -24.07 | 48.27% | 2.13 | 1.2522 | 4.13% | 0.0755 | 0.136 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1234.88 sits 25% above current price $983.30 for EQIX (32 analysts)
- **[high] `volume_spike_anomaly`:** EQIX shows unusual volume spike: 2.48M vs 762.38K average (3.3x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_3std_deviation`:** EQIX Sentiment is significantly below, 3.2 standard deviations below baseline (current: -0.33, baseline: 0.44)
<!-- STAGE5_END -->
