---
ticker: ASTS
name: "AST SpaceMobile, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -11.81
quant_composite_score: 44.09
market_cap: 11444101679.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 19.33
s5_sv_pct: 61.78
s5_dtc: 3.56
s5_pc_vol: 0.664
s5_em_5d_pct: 14.98
s5_div: -0.0
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 707048988865c813c102596a93d3ddfa20125f41d9c751041a48e96ce19813db
---

# AST SpaceMobile, Inc. (ASTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -11.81 / 44.09 |
| Market Cap | $11.44B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.94 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.477 / 0.578 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 1.1316 / 1.2216 / 0.926 |
| Primary 0.45d Spread / OI / DTE | 33.63% / 4801 / 39 |
| 25d Skew Norm / 5d Delta | 0.0302 / 0.0019 |
| 25d Call Wing (Spread / OI) | 23.35% / 1146.0 |
| 25d Put Wing (Spread / OI) | 48.45% / 1135.0 |
| Risk Note |  | convexity_gate: spread 33.6% |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: JEDI (3.17%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[IRDM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 19.33 | 61.78% | 3.56 | 0.6637 | 14.98% | -0.0004 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** ASTS sentiment reads bullish (0.27) while the share price fell 3.9% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $55.68 was 99% above ASTS's recorded price of $27.94 (12 analysts)
- **[medium] `options_pc_ratio_extreme`:** ASTS put/call volume ratio reached the 99th percentile of its 1-year range (1.28): put activity is unusually heavy relative to this stock's own history.
<!-- STAGE5_END -->
