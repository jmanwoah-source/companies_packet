---
ticker: ENPH
name: "Enphase Energy, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 54.99
quant_composite_score: 77.5
market_cap: 2683327920.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.58
s5_sv_pct: 42.96
s5_dtc: 4.58
s5_pc_vol: 0.674
s5_em_5d_pct: 9.97
s5_div: -0.078
s5_wc_mat: 0.097
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5f488f9bc4d95453e81b2aa3e6ce7b91331f5afd1e6166b6c03bdc92a6a0a8dc
---

# Enphase Energy, Inc. (ENPH)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 54.99 / 77.50 |
| Market Cap | $2.68B (Sweet Spot $2B-$80B: Yes) |
| Price | 20.28 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.749 / 0.224 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6660 / 0.6644 / 1.002 |
| Primary 0.45d Spread / OI / DTE | 36.88% / 2606 / 31 |
| 25d Skew Norm / 5d Delta | -0.0252 / -0.0610 |
| 25d Call Wing (Spread / OI) | 20.34% / 1748.0 |
| 25d Put Wing (Spread / OI) | 79.25% / 1572.0 |
| Risk Note |  | convexity_gate: spread 36.9% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.30%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[BE]], [[SEDG]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.58 | 42.96% | 4.58 | 0.6745 | 9.97% | -0.0781 | 0.097 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[BE]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.46 was 92% above ENPH's recorded price of $19.99 (25 analysts)
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.75) while the share price fell 1.4% on Dec 14
- **[medium] `sentiment_price_divergence`:** ENPH sentiment reads bullish (0.56) while the share price fell 4.7% on Dec 10
<!-- STAGE5_END -->
