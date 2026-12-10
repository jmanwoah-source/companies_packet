---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 26.75
quant_composite_score: 63.38
market_cap: 23397979750.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.45
s5_sv_pct: 46.27
s5_dtc: 6.17
s5_pc_vol: 0.312
s5_em_5d_pct: 4.81
s5_div: -0.205
s5_wc_mat: 0.0
s5_updated: "2026-12-10"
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
wiki_state_hash: ef920b1ed38b526c6990ff84e899d5f2a4227babbcd7a1b86c69ccd687b0d592
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 26.75 / 63.38 |
| Market Cap | $23.40B (Sweet Spot $2B-$80B: Yes) |
| Price | 442.85 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.561 / 0.328 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3832 / 0.3996 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 22.51% / 0 / 36 |
| 25d Skew Norm / 5d Delta | -0.0251 / N/A |
| 25d Call Wing (Spread / OI) | 84.89% / 205.0 |
| 25d Put Wing (Spread / OI) | 82.05% / 17.0 |
| Risk Note |  | convexity_gate: spread 22.5%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 54, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.67%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.45 | 46.27% | 6.17 | 0.3125 | 4.81% | -0.2046 | 0.0 |

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HUBB surged to 218% of volume, well above its 20-day avg of 21%
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.1% with significantly lower volume (0 vs 536.62K average, 0.0x), weak move that may not be sustainable
- **[high] `short_volume_ratio_spike`:** Short selling pressure on HUBB surged to 339% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
