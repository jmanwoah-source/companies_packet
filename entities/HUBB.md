---
ticker: HUBB
name: "Hubbell Incorporated"
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 0.82
quant_composite_score: 50.41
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
s5_d30: 5.53
s5_sv_pct: 51.34
s5_dtc: 6.17
s5_pc_vol: 0.915
s5_em_5d_pct: 5.16
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 24d972c6822b61175863e797a5838ba7d3894930b77bf81a4840fedeec4bbf8c
---

# Hubbell Incorporated (HUBB)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 0.82 / 50.41 |
| Market Cap | $22.69B (Sweet Spot $2B-$80B: Yes) |
| Price | 429.44 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.559 / 0.552 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3216 / 0.4614 / 0.697 |
| Primary 0.45d Spread / OI / DTE | 46.30% / 155 / 29 |
| 25d Skew Norm / 5d Delta | 0.2167 / 0.0600 |
| 25d Call Wing (Spread / OI) | 35.56% / 208.0 |
| 25d Put Wing (Spread / OI) | 90.08% / 2.0 |
| Risk Note |  | convexity_gate: spread 46.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (2.65%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[ETN]], [[FPS]], [[NVT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.53 | 51.34% | 6.17 | 0.9149 | 5.16% | None | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HUBB price up 2.1% with significantly lower volume (0 vs 507.19K average, 0.0x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $529.85 was 28% above HUBB's recorded price of $411.92 (13 analysts)
- **[medium] `price_sentiment_divergence`:** HUBB price down 2.8% with lower than average volume (355.88K vs 509.14K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
