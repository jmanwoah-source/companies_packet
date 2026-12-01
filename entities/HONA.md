---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: EMERGING_EDGE
net_score: 66.38
quant_composite_score: 83.19
market_cap: 53134534708.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.28
s5_sv_pct: 32.82
s5_dtc: 2.8
s5_pc_vol: 0.515
s5_em_5d_pct: 6.19
s5_div: 0.084
s5_wc_mat: 0.0
s5_updated: "2026-11-29"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: a8ec2bc02056b269fe5d61390fdcc452616ee591cd624b2ddcdb9910edb03da6
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 66.38 / 83.19 |
| Market Cap | $53.13B (Sweet Spot $2B-$80B: Yes) |
| Price | 167.60 |
| Options Gate / Structure | NOTE_LOW_LIQ / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.891 / 0.211 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3871 / 0.5896 / 0.656 |
| Primary 0.45d Spread / OI / DTE | 26.95% / 122 / 46 |
| 25d Skew Norm / 5d Delta | 0.0592 / N/A |
| 25d Call Wing (Spread / OI) | 114.53% / 59.0 |
| 25d Put Wing (Spread / OI) | 45.71% / 182.0 |
| Risk Note |  | convexity_gate: spread 27.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.58%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.28 | 32.82% | 2.8 | 0.5147 | 6.19% | 0.0843 | 0.0 |

### PRO Anomalies
- **[medium] `options_skew_extreme`:** HONA 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,861 contracts, 20% of all call open interest. Large walls often act as reference levels into expiry.
- **[medium] `price_sentiment_divergence`:** HONA price up 6.2% with lower than average volume (1.91M vs 2.78M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
