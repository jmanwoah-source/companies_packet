---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 5.42
quant_composite_score: 52.71
market_cap: 22930918350.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 62.51
s5_dtc: 4.14
s5_pc_vol: 0.714
s5_em_5d_pct: 5.64
s5_div: 0.072
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8303875234d751dffe55928596a26aaf55cbe822d977303f08775ec84268eaf1
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 5.42 / 52.71 |
| Market Cap | $22.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 434.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.598 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3416 / 0.5003 / 0.683 |
| Primary 0.45d Spread / OI / DTE | 29.25% / 9 / 46 |
| 25d Skew Norm / 5d Delta | 0.1941 / N/A |
| 25d Call Wing (Spread / OI) | 83.12% / 3.0 |
| 25d Put Wing (Spread / OI) | 48.65% / 1.0 |
| Risk Note |  | convexity_gate: spread 29.3%; OI 9 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (2.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 62.51% | 4.14 | 0.7143 | 5.64% | 0.0718 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HUBB 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Organic Net Sales Growth up 13.7 points year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Revenue up 51.1% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
