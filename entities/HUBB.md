---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 26.95
quant_composite_score: 63.47
market_cap: 22689462400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 38.62
s5_dtc: 6.17
s5_pc_vol: 0.123
s5_em_5d_pct: 5.29
s5_div: 0.159
s5_wc_mat: 0.0
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 2ba68d7d361e66b5b018a504256edc5819ceb813e88534246676fb4dc8007185
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 26.95 / 63.47 |
| Market Cap | $22.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 429.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.671 / 0.436 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3573 / 0.4448 / 0.803 |
| Primary 0.45d Spread / OI / DTE | 52.35% / 155 / 35 |
| 25d Skew Norm / 5d Delta | 0.1567 / N/A |
| 25d Call Wing (Spread / OI) | 110.79% / 205.0 |
| 25d Put Wing (Spread / OI) | 107.69% / 1.0 |
| Risk Note |  | convexity_gate: spread 52.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 52, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 38.62% | 6.17 | 0.123 | 5.29% | 0.1585 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[FPS]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $532.15 was 27% above HUBB's recorded price of $418.48 (13 analysts)
- **[medium] `price_sentiment_divergence`:** HUBB price down 5.4% with significantly lower volume (0 vs 541.31K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 2.1% on Dec 8
<!-- STAGE5_END -->
