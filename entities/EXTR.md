---
ticker: EXTR
name: "Extreme Networks, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 31.83
quant_composite_score: 65.92
market_cap: 3765181700.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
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
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 9edde29529bb4c4b00f040c2ccbb1069b8e52e9c9424b5ede10f4675b5a6b857
---

# Extreme Networks, Inc. (EXTR)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.83 / 65.92 |
| Market Cap | $3.77B (Sweet Spot $2B-$80B: Yes) |
| Price | 28.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.759 / 0.479 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5590 / 0.6321 / 0.884 |
| Primary 0.45d Spread / OI / DTE | 139.39% / 6 / 39 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 184.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 139.4%; OI 6 < 100 |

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
