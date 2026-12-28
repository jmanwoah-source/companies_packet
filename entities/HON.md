---
ticker: HON
name: "Honeywell International Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 8.73
quant_composite_score: 54.36
market_cap: 74414225301.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -18.46
s5_sv_pct: 24.88
s5_dtc: 3.79
s5_pc_vol: 0.312
s5_em_5d_pct: 3.51
s5_div: -0.031
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 3026debaa07a0bd8ace73943cf012d6ae1b3505e9a72dbb5da6cf205e44a3928
---

# Honeywell International Inc. (HON)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 8.73 / 54.36 |
| Market Cap | $74.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 234.48 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.531 / 0.457 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.2880 / 0.2850 / 1.011 |
| Primary 0.45d Spread / OI / DTE | 42.42% / 205 / 53 |
| 25d Skew Norm / 5d Delta | 0.0594 / 0.0306 |
| 25d Call Wing (Spread / OI) | 156.36% / 196.0 |
| 25d Put Wing (Spread / OI) | 84.15% / 46.0 |
| Risk Note |  | convexity_gate: spread 42.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 38, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.36%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[EMR]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -18.46 | 24.88% | 3.79 | 0.3123 | 3.51% | -0.0308 | 0.0 |

### PRO Anomalies
- **[high] `volume_drop_anomaly`:** HON shows unusual volume drop: 783.51K vs 2.46M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `volume_drop_anomaly`:** HON shows unusual volume drop: 1.23M vs 2.65M average (0.5x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** HON price up 2.4% with significantly lower volume (0 vs 2.58M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
