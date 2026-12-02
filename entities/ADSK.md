---
ticker: ADSK
name: "Autodesk, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 9.59
quant_composite_score: 54.79
market_cap: 52391040756.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -11.92
s5_sv_pct: 66.73
s5_dtc: 4.35
s5_pc_vol: 1.013
s5_em_5d_pct: 5.36
s5_div: -0.028
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/ai_infra
- etf/robo
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f573c6c9143ad5fd632a07575b5a9586c8359823499b3d220a674bfc3c9048a0
---

# Autodesk, Inc. (ADSK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 9.59 / 54.79 |
| Market Cap | $52.39B (Sweet Spot $2B-$80B: Yes) |
| Price | 251.88 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.581 / 0.499 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -8, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: ROBO (1.44%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[PTC]], [[TRMB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -11.92 | 66.73% | 4.35 | 1.013 | 5.36% | -0.0282 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[TRMB]]

### PRO Anomalies
- **[medium] `options_skew_extreme`:** ADSK 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `sentiment_price_divergence`:** ADSK sentiment reads bullish (0.12) while the share price fell 4.1% on Nov 30
- **[medium] `analyst_target_divergence`:** Analyst mean target $307.69 sits 27% above current price $241.56 for ADSK (34 analysts)
<!-- STAGE5_END -->
