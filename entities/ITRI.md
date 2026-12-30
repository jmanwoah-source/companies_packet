---
ticker: ITRI
name: "Itron, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -27.09
quant_composite_score: 36.45
market_cap: 4396566496.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.68
s5_sv_pct: 76.46
s5_dtc: 11.5
s5_pc_vol: 4.333
s5_em_5d_pct: 4.26
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: bed4d3f24684e826e0bdf4832e0665525c9d3951f326539ed6fd1e93586a7441
---

# Itron, Inc. (ITRI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.09 / 36.45 |
| Market Cap | $4.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 100.24 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.273 / 0.509 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.3574 / 0.3069 / 1.165 |
| Primary 0.45d Spread / OI / DTE | 87.02% / 2 / 51 |
| 25d Skew Norm / 5d Delta | 0.0954 / 0.1193 |
| 25d Call Wing (Spread / OI) | 123.40% / 33.0 |
| 25d Put Wing (Spread / OI) | 130.43% / 30.0 |
| Risk Note |  | convexity_gate: spread 87.0%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-16 (days: 48, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.49%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.68 | 76.46% | 11.5 | 4.3333 | 4.26% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $129.67 was 29% above ITRI's recorded price of $100.30 (9 analysts)
- **[medium] `options_skew_extreme`:** ITRI 25-delta skew steepened to the 96th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on ITRI surged to 54% of volume, well above its 20-day avg of 23%
<!-- STAGE5_END -->
