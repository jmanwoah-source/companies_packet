---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 27.55
quant_composite_score: 63.77
market_cap: 23397979750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.46
s5_sv_pct: 64.45
s5_dtc: 4.14
s5_pc_vol: 1.636
s5_em_5d_pct: 5.09
s5_div: -0.112
s5_wc_mat: 0.0
s5_updated: "2026-12-08"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 8eaca24edd88ce90acae4a3d2c5e2ba001f546729ea6b3e13a623f13fefd8a12
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 27.55 / 63.77 |
| Market Cap | $23.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 442.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.640 / 0.400 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3641 / 0.4059 / 0.897 |
| Primary 0.45d Spread / OI / DTE | 28.09% / 18 / 38 |
| 25d Skew Norm / 5d Delta | 0.0596 / N/A |
| 25d Call Wing (Spread / OI) | 67.53% / 12.0 |
| 25d Put Wing (Spread / OI) | 88.00% / 1.0 |
| Risk Note |  | convexity_gate: spread 28.1%; OI 18 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.46 | 64.45% | 4.14 | 1.6364 | 5.09% | -0.1119 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HUBB surged to 249% of volume, well above its 20-day avg of 21%
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.43) while the share price fell 1.2% on Dec 7
- **[medium] `options_skew_extreme`:** HUBB 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
