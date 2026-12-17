---
ticker: DELL
name: "Dell Technologies Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 51.62
quant_composite_score: 75.81
market_cap: 188287425530.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -20.67
s5_sv_pct: 46.76
s5_dtc: 1.0
s5_pc_vol: 0.721
s5_em_5d_pct: 10.65
s5_div: -0.094
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 56fcf99d1b744511267614d871225cb3489f19ac6430383545f2a7a3cd05b4ba
---

# Dell Technologies Inc. (DELL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 51.62 / 75.81 |
| Market Cap | $188.29B (Sweet Spot $2B-$80B: No) |
| Price | 300.80 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.746 / 0.261 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6692 / 1.1925 / 0.561 |
| Primary 0.45d Spread / OI / DTE | 9.99% / 25 / 43 |
| 25d Skew Norm / 5d Delta | 0.0992 / -0.0240 |
| 25d Call Wing (Spread / OI) | 11.60% / 329.0 |
| 25d Put Wing (Spread / OI) | 3.48% / 10.0 |
| Risk Note |  | convexity_gate: OI 25 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HPE]], [[NTAP]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -20.67 | 46.76% | 1.0 | 0.7208 | 10.65% | -0.0939 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[HPE]], [[NTAP]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $477.24 was 47% above DELL's recorded price of $322.70 (25 analysts)
- **[medium] `price_sentiment_divergence`:** DELL price up 8.2% with significantly lower volume (0 vs 8.20M average, 0.0x), weak move that may not be sustainable
- **[medium] `options_skew_extreme`:** DELL 25-delta skew steepened to the 97th percentile of its 1-year range: demand for downside protection is unusually strong.
<!-- STAGE5_END -->
