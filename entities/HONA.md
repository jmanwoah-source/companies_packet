---
ticker: HONA
name: "Honeywell Aerospace Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 55.59
quant_composite_score: 77.8
market_cap: 51362326778.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 32.11
s5_sv_pct: 58.67
s5_dtc: 3.14
s5_pc_vol: 1.243
s5_em_5d_pct: 5.78
s5_div: 0.523
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/defense
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 845e4651e5978dccd83baccd4d7eb530347b5d4102f0708549271ca4da5ddbfd
---

# Honeywell Aerospace Inc (HONA)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 55.59 / 77.80 |
| Market Cap | $51.36B (Sweet Spot $2B-$80B: Yes) |
| Price | 162.01 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.788 / 0.255 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3945 / 0.4536 / 0.870 |
| Primary 0.45d Spread / OI / DTE | 15.17% / 320 / 29 |
| 25d Skew Norm / 5d Delta | -0.0243 / -0.0039 |
| 25d Call Wing (Spread / OI) | 58.82% / 121.0 |
| 25d Put Wing (Spread / OI) | 53.24% / 95.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.56%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 32.11 | 58.67% | 3.14 | 1.2431 | 5.78% | 0.5231 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** HONA price up 2.1% with significantly lower volume (0 vs 3.86M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_oi_wall_concentration`:** HONA has a large call open-interest wall at the $210 strike for 2026-12-18: 19,936 contracts, 19% of all call open interest. Large walls often act as reference levels into expiry.
- **[high] `volume_spike_anomaly`:** HONA shows unusual volume spike: 14.71M vs 3.68M average (4.0x normal), indicating increased interest or potential news catalyst
<!-- STAGE5_END -->
