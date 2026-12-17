---
ticker: GEV
name: "GE Vernova Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -5.98
quant_composite_score: 47.01
market_cap: 181285262815.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -16.56
s5_sv_pct: 54.47
s5_dtc: 2.61
s5_pc_vol: 0.773
s5_em_5d_pct: 7.56
s5_div: 0.035
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- signal/skew_extreme
wiki_state_hash: e1d5c03a7832a482dfddc1aaaf523b5d9056d56c17c49af64b388363c13a9b04
---

# GE Vernova Inc. (GEV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.98 / 47.01 |
| Market Cap | $181.29B (Sweet Spot $2B-$80B: No) |
| Price | 684.93 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.530 / 0.581 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5365 / 0.7615 / 0.705 |
| Primary 0.45d Spread / OI / DTE | 15.02% / 1 / 43 |
| 25d Skew Norm / 5d Delta | 0.1381 / 0.0774 |
| 25d Call Wing (Spread / OI) | 36.22% / 0.0 |
| 25d Put Wing (Spread / OI) | 22.79% / 1.0 |
| Risk Note |  | convexity_gate: OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.87%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -16.56 | 54.47% | 2.61 | 0.7734 | 7.56% | 0.035 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1114.95 was 45% above GEV's recorded price of $767.07 (33 analysts)
- **[medium] `price_sentiment_divergence`:** GEV price up 8.6% with significantly lower volume (0 vs 3.52M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** GEV 25-delta skew flattened to the 0th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
