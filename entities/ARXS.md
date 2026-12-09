---
ticker: ARXS
name: "Arxis, Inc. Class A Common Stock"
pillar: DEFENSE
tier: NEUTRAL
net_score: -26.03
quant_composite_score: 36.99
market_cap: 23956931071.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 42.62
s5_dtc: 8.02
s5_pc_vol: 0.905
s5_em_5d_pct: 8.18
s5_div: -0.316
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/defense
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: ea66a344277d871abd2e10b5ec24850a0e5819a822b0422f0c9e8950d6e45963
---

# Arxis, Inc. Class A Common Stock (ARXS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -26.03 / 36.99 |
| Market Cap | $23.96B (Sweet Spot $2B-$80B: Yes) |
| Price | 55.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.384 / 0.610 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6055 / 0.6156 / 0.984 |
| Primary 0.45d Spread / OI / DTE | 82.71% / 21 / 37 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | 171.43% / 1.0 |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: spread 82.7%; OI 21 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HWM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 42.62% | 8.02 | 0.9048 | 8.18% | -0.3156 | None |

### PRO Anomalies
- **[high] `volume_spike_anomaly`:** ARXS shows unusual volume spike: 6.55M vs 1.40M average (4.7x normal), indicating increased interest or potential news catalyst
- **[high] `sentisense_score_3std_deviation`:** ARXS SentiSense Score is significantly above, 4.1 standard deviations above baseline (current: 33.09, baseline: 0.90)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ARXS surged to 43% of volume, well above its 20-day avg of 22%
<!-- STAGE5_END -->
