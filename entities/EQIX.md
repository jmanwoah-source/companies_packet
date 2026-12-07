---
ticker: EQIX
name: "Equinix, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -39.43
quant_composite_score: 30.28
market_cap: 100425610116.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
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
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: d8d0a681362cd57da9dc11d6606bff4e74506d1b0487932e0ec2dd010cd19120
---

# Equinix, Inc. (EQIX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -39.43 / 30.28 |
| Market Cap | $100.43B (Sweet Spot $2B-$80B: No) |
| Price | 1014.52 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.316 / 0.671 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3067 / 0.3153 / 0.973 |
| Primary 0.45d Spread / OI / DTE | 21.73% / 10 / 39 |
| 25d Skew Norm / 5d Delta | 0.1063 / -0.0184 |
| 25d Call Wing (Spread / OI) | 54.80% / 75.0 |
| 25d Put Wing (Spread / OI) | 42.22% / 1196.0 |
| Risk Note |  | convexity_gate: spread 21.7%; OI 10 < 100 |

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
