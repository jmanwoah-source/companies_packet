---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 15.54
quant_composite_score: 57.77
market_cap: 22689462400.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -8.03
s5_sv_pct: 53.62
s5_dtc: 6.17
s5_pc_vol: 0.818
s5_em_5d_pct: 4.74
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 81488971d56c122fa54309ed557249397b5edb949c8e2afa26a1834772a5a19d
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 15.54 / 57.77 |
| Market Cap | $22.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 429.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.607 / 0.473 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3509 / 0.4658 / 0.753 |
| Primary 0.45d Spread / OI / DTE | 27.45% / 155 / 28 |
| 25d Skew Norm / 5d Delta | 0.2137 / N/A |
| 25d Call Wing (Spread / OI) | 67.77% / 208.0 |
| 25d Put Wing (Spread / OI) | 79.45% / 3.0 |
| Risk Note |  | convexity_gate: spread 27.5% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -8.03 | 53.62% | 6.17 | 0.8182 | 4.74% | None | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]]

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** HUBB sentiment reads bearish (-0.50) while the share price rose 1.8% on Dec 17
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.1% with significantly lower volume (0 vs 507.19K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $529.85 was 28% above HUBB's recorded price of $411.92 (13 analysts)
<!-- STAGE5_END -->
