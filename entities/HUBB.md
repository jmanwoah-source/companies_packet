---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -5.12
quant_composite_score: 47.44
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
wiki_state_hash: 30bfca5bddf71e0d678030a868b02ce969409e2c1af920b34d610256f7dd47de
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.12 / 47.44 |
| Market Cap | $22.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 434.01 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.508 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3389 / 0.5003 / 0.677 |
| Primary 0.45d Spread / OI / DTE | 27.10% / 8 / 48 |
| 25d Skew Norm / 5d Delta | 0.2322 / N/A |
| 25d Call Wing (Spread / OI) | 49.01% / 1.0 |
| 25d Put Wing (Spread / OI) | 53.16% / 1.0 |
| Risk Note |  | convexity_gate: spread 27.1%; OI 8 < 100 |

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
