---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 33.18
quant_composite_score: 66.59
market_cap: 2904292300.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.51
s5_sv_pct: 36.51
s5_dtc: 4.58
s5_pc_vol: 0.619
s5_em_5d_pct: 8.32
s5_div: 0.062
s5_wc_mat: 0.097
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: de67a5ddb808ee490491f4673b35134c3467b385941cf899cb439923d636bc48
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 33.18 / 66.59 |
| Market Cap | $2.90B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.95 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.486 / 0.193 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.7843 / 0.4582 / 1.712 |
| Primary 0.45d Spread / OI / DTE | 34.93% / 905 / 58 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 33.77% / 741.0 |
| Risk Note |  | convexity_gate: spread 34.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.32%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.51 | 36.51% | 4.58 | 0.619 | 8.32% | 0.0624 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.06 was 77% above ENPH's recorded price of $21.49 (25 analysts)
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.8% with significantly lower volume (0 vs 3.98M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ENPH price up 4.5% with significantly lower volume (0 vs 3.91M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
