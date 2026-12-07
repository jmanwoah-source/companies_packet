---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 35.23
quant_composite_score: 67.62
market_cap: 91605228000.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.83
s5_sv_pct: 32.18
s5_dtc: 3.32
s5_pc_vol: 1.077
s5_em_5d_pct: 4.33
s5_div: -0.05
s5_wc_mat: 0.123
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: d40ad0b20b69c197fbbde0c8df22ca14441ae7e3a0c7c9071ba3c611b5ce5555
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 35.23 / 67.62 |
| Market Cap | $91.61B (Sweet Spot $2B-$80B: No) |
| Price | 166.98 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.832 / 0.519 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3548 / 0.4110 / 0.863 |
| Primary 0.45d Spread / OI / DTE | 42.42% / 2786 / 39 |
| 25d Skew Norm / 5d Delta | 0.0395 / 0.0871 |
| 25d Call Wing (Spread / OI) | 33.96% / 1566.0 |
| 25d Put Wing (Spread / OI) | 26.87% / 313.0 |
| Risk Note |  | convexity_gate: spread 42.4% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 57, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.81%), GRID (0.46%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.83 | 32.18% | 3.32 | 1.0771 | 4.33% | -0.0504 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HON]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** EMR 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** EMR sentiment reads bullish (0.25) while the share price fell 1.9% on Dec 6
- **[medium] `options_skew_extreme`:** EMR 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
