---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 44.42
quant_composite_score: 72.21
market_cap: 52391040756.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -9.54
s5_sv_pct: 69.64
s5_dtc: 4.35
s5_pc_vol: 0.634
s5_em_5d_pct: 5.78
s5_div: -0.012
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5c9935aa5864b6d6562d9910cfb6dfeef0b6d831b6413d42b95af9b7fc94c1f8
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 44.42 / 72.21 |
| Market Cap | $52.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 251.88 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.845 / 0.439 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3746 / 0.3861 / 0.970 |
| Primary 0.45d Spread / OI / DTE | 80.19% / 0 / 49 |
| 25d Skew Norm / 5d Delta | -0.2144 / -0.2847 |
| 25d Call Wing (Spread / OI) | 125.63% / 0.0 |
| 25d Put Wing (Spread / OI) | 144.83% / 0.0 |
| Risk Note |  | convexity_gate: spread 80.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -10, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.44%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -9.54 | 69.64% | 4.35 | 0.6339 | 5.78% | -0.0122 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TRMB]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 was 29% above ADSK's $237.10 price on Dec 4 (34 analysts)
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew flattened to the 5th percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.12) while the share price fell 4.1% on Nov 30
<!-- STAGE5_END -->
