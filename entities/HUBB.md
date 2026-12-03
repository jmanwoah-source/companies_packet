---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 10.25
quant_composite_score: 55.13
market_cap: 22930918350.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 55.45
s5_dtc: 4.14
s5_pc_vol: 0.244
s5_em_5d_pct: 4.95
s5_div: 0.013
s5_wc_mat: 0.0
s5_updated: "2026-12-03"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8587949a3dea86c003725dcb60842bd0282bbe71ae8e92d96f3131eb21a15501
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 10.25 / 55.13 |
| Market Cap | $22.93B (Sweet Spot $2B-$80B: Yes) |
| Price | 434.01 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.525 / 0.438 |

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
- Constituent ETFs: GRID (2.78%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 55.45% | 4.14 | 0.2439 | 4.95% | 0.0129 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NVT]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HUBB 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Organic Net Sales Growth up 13.7 points year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Revenue up 51.1% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
