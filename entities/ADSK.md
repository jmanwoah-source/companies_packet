---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 14.37
quant_composite_score: 57.19
market_cap: 52391040756.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -12.02
s5_sv_pct: 66.19
s5_dtc: 4.35
s5_pc_vol: 0.796
s5_em_5d_pct: 5.43
s5_div: 0.022
s5_wc_mat: 0.0
s5_updated: "2026-12-01"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 5ffdbdec65dbb47f8711c8a8a22aea4e9302349c6032fd7902c700908fe97fe2
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.37 / 57.19 |
| Market Cap | $52.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 251.88 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.697 / 0.574 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.3639 / 0.4599 / 0.791 |
| Primary 0.45d Spread / OI / DTE | 15.77% / 293 / 45 |
| 25d Skew Norm / 5d Delta | 0.0822 / N/A |
| 25d Call Wing (Spread / OI) | 19.23% / 594.0 |
| 25d Put Wing (Spread / OI) | 42.73% / 531.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -7, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.44%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -12.02 | 66.19% | 4.35 | 0.7965 | 5.43% | 0.0217 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[PTC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 sits 27% above current price $241.56 for ADSK (34 analysts)
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.13) while the share price fell 4.1% on Nov 30
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew flattened to the 2nd percentile of its 1-year range: downside protection is unusually cheap versus this stock's own history.
<!-- STAGE5_END -->
