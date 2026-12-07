---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 36.89
quant_composite_score: 68.44
market_cap: 23397979750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 5.41
s5_sv_pct: 69.1
s5_dtc: 4.14
s5_pc_vol: 0.057
s5_em_5d_pct: 4.74
s5_div: -0.147
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 86889411ede41215ef3b5e0282da6d6523d51fd71468cef68527707673673a91
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 36.89 / 68.44 |
| Market Cap | $23.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 442.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.817 / 0.487 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3591 / 0.4059 / 0.885 |
| Primary 0.45d Spread / OI / DTE | 25.24% / 32 / 39 |
| 25d Skew Norm / 5d Delta | 0.0757 / -0.1974 |
| 25d Call Wing (Spread / OI) | 62.50% / 130.0 |
| 25d Put Wing (Spread / OI) | 45.03% / 3.0 |
| Risk Note |  | convexity_gate: spread 25.2%; OI 32 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.41 | 69.1% | 4.14 | 0.0569 | 4.74% | -0.1467 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HUBB 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Organic Net Sales Growth up 13.7 points year over year, Q3 2025 to Q3 2026 (favorable)
- **[high] `company_kpi_trend`:** HUBB: Electrical Solutions Revenue up 51.1% year over year, Q3 2025 to Q3 2026 (favorable)
<!-- STAGE5_END -->
