---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: EMERGING_EDGE
net_score: 76.86
quant_composite_score: 88.43
market_cap: 2895030320.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 52.2
s5_dtc: 3.59
s5_pc_vol: 1.052
s5_em_5d_pct: 9.9
s5_div: 0.228
s5_wc_mat: 0.097
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 9619503b0d4b1dd984c172f34113b1a480c3254c722791790122f0c3eb76b35d
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 76.86 / 88.43 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.038 / 0.173 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6866 / 0.6882 / 0.998 |
| Primary 0.45d Spread / OI / DTE | 108.03% / 0 / 46 |
| 25d Skew Norm / 5d Delta | -0.2592 / -0.1884 |
| 25d Call Wing (Spread / OI) | 197.65% / 0.0 |
| 25d Put Wing (Spread / OI) | 82.50% / 4.0 |
| Risk Note |  | convexity_gate: spread 108.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 52.2% | 3.59 | 1.0524 | 9.9% | 0.2275 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on ENPH surged to 26% of volume, well above its 20-day avg of 15%
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 75% above ENPH's recorded price of $21.88 (25 analysts)
- **[high] `options_pc_ratio_extreme`:** ENPH put/call volume ratio reached the 100th percentile of its 1-year range (3.32): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
