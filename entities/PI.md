---
ticker: PI
name: "Impinj, Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -70.48
quant_composite_score: 14.76
market_cap: 5921027806.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.32
s5_sv_pct: 73.28
s5_dtc: 6.9
s5_pc_vol: 0.086
s5_em_5d_pct: 8.73
s5_div: 0.013
s5_wc_mat: 0.027
s5_updated: "2026-12-16"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 37465b8a4005d08fb6cf4e889e89c40d2ec5ccad0a43cde927b5348883a87e4c
---

# Impinj, Inc. (PI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -70.48 / 14.76 |
| Market Cap | $5.92B (Sweet Spot $2B-$80B: Yes) |
| Price | 191.87 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.252 / 0.997 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6384 / 0.7573 / 0.843 |
| Primary 0.45d Spread / OI / DTE | 29.79% / 44 / 30 |
| 25d Skew Norm / 5d Delta | 0.0587 / -0.0317 |
| 25d Call Wing (Spread / OI) | 58.59% / 38.0 |
| 25d Put Wing (Spread / OI) | 57.63% / 45.0 |
| Risk Note |  | convexity_gate: spread 29.8%; OI 44 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 50, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.69%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.32 | 73.28% | 6.9 | 0.0856 | 8.73% | 0.0126 | 0.027 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** PI put/call volume ratio fell to the 4th percentile of its 1-year range (0.09): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** PI 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on PI surged to 128% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
