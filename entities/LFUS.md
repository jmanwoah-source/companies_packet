---
ticker: LFUS
name: "Littelfuse, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 27.09
quant_composite_score: 63.55
market_cap: 9997801460.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 53.07
s5_dtc: 7.75
s5_pc_vol: 1.0
s5_em_5d_pct: 5.57
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: b4663b0b35ee64f44cd98474ffc28a4131e33c4e88803cb28c0d779bcdfb6760
---

# Littelfuse, Inc. (LFUS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 27.09 / 63.55 |
| Market Cap | $10.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 393.56 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.617 / 0.381 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4667 / 0.4142 / 1.127 |
| Primary 0.45d Spread / OI / DTE | 12.92% / 0 / 51 |
| 25d Skew Norm / 5d Delta | 0.1221 / -0.0078 |
| 25d Call Wing (Spread / OI) | 33.33% / 0.0 |
| 25d Put Wing (Spread / OI) | 31.33% / 18.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: GRID (0.04%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DIOD]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 53.07% | 7.75 | 1.0 | 5.57% | None | 0.0 |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on LFUS surged to 26% of volume, well above its 20-day avg of 14%
- **[medium] `volume_drop_anomaly`:** LFUS shows unusual volume drop: 63.39K vs 166.01K average (0.4x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** LFUS price down 2.2% with lower than average volume (123.49K vs 174.33K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
