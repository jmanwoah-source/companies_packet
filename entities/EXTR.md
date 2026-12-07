---
ticker: EXTR
name: "Extreme Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 19.1
quant_composite_score: 59.55
market_cap: 3765181700.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 52.48
s5_dtc: 1.82
s5_pc_vol: 0.029
s5_em_5d_pct: 8.45
s5_div: 0.305
s5_wc_mat: 0.0
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d51a99747de6c4437c26b066ceeb513c33aa1f83d8606839691844f927041522
---

# Extreme Networks, Inc. (EXTR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 19.10 / 59.55 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.70 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.604 / 0.439 |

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

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 52.48% | 1.82 | 0.029 | 8.45% | 0.3049 | 0.0 |

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** EXTR put/call volume ratio fell to the 4th percentile of its 1-year range (0.01): call activity is unusually dominant relative to this stock's own history.
- **[medium] `options_skew_extreme`:** EXTR 25-delta skew steepened to the 98th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** EXTR price up 4.5% with lower than average volume (1.12M vs 1.43M average, 0.8x), weak move that may not be sustainable
<!-- STAGE5_END -->
