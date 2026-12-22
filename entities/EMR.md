---
ticker: EMR
name: "Emerson Electric Co."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 3.72
quant_composite_score: 51.86
market_cap: 89169444000.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.44
s5_sv_pct: 58.2
s5_dtc: 3.77
s5_pc_vol: 0.715
s5_em_5d_pct: 4.47
s5_div: -0.007
s5_wc_mat: 0.123
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/grid
- etf/robo
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 6e012f825ab727e75651bcbc193cd451075c3122835692b31dfe68fe484b6777
---

# Emerson Electric Co. (EMR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 3.72 / 51.86 |
| Market Cap | $89.17B (Sweet Spot $2B-$80B: No) |
| Price | 162.54 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.585 / 0.553 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.2952 / 0.4079 / 0.724 |
| Primary 0.45d Spread / OI / DTE | 18.18% / 0 / 59 |
| 25d Skew Norm / 5d Delta | 0.1003 / 0.0070 |
| 25d Call Wing (Spread / OI) | 17.65% / 3986.0 |
| 25d Put Wing (Spread / OI) | 76.47% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-02 (days: 42, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.73%), GRID (0.45%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ETN]], [[HON]], [[ROK]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.44 | 58.2% | 3.77 | 0.7153 | 4.47% | -0.0075 | 0.123 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ETN]], [[HON]]

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** EMR price up 4.4% with significantly lower volume (0 vs 3.22M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 2.6% with significantly lower volume (0 vs 3.03M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** EMR price down 5.3% with significantly lower volume (0 vs 3.01M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
