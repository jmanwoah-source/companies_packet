---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 42.56
quant_composite_score: 71.28
market_cap: 23004359000.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.82
s5_sv_pct: 59.2
s5_dtc: 6.17
s5_pc_vol: 0.024
s5_em_5d_pct: 4.19
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 59bb91faa35c28f9c8c8661bf26cebaaca479bc75a1b1236c9a0c0a3bdb99d99
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.56 / 71.28 |
| Market Cap | $23.00B (Sweet Spot $2B-$80B: Yes) |
| Price | 435.40 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.658 / 0.272 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3594 / 0.3552 / 1.012 |
| Primary 0.45d Spread / OI / DTE | 30.33% / 0 / 57 |
| 25d Skew Norm / 5d Delta | 0.0915 / -0.1222 |
| 25d Call Wing (Spread / OI) | 41.62% / 0.0 |
| 25d Put Wing (Spread / OI) | 52.81% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 40, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.62%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.82 | 59.2% | 6.17 | 0.0238 | 4.19% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[AMSC]], [[ETN]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.5% with lower than average volume (326.71K vs 458.41K average, 0.7x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bullish (0.40) while the share price fell 1.8% on Dec 22
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 1.8% on Dec 17
<!-- STAGE5_END -->
