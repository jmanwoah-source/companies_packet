---
ticker: ASTS
name: "AST SpaceMobile, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: -16.93
quant_composite_score: 41.53
market_cap: 11444101679.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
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
wiki_state_hash: f8df42965543a7913ee6e9ff4a72845922cfb71f0565f39b655c25d8d90bf90a
---

# AST SpaceMobile, Inc. (ASTS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -16.93 / 41.53 |
| Market Cap | $11.44B (Sweet Spot $2B-$80B: Yes) |
| Price | 27.94 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.573 / 0.718 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0290 / 1.2589 / 0.817 |
| Primary 0.45d Spread / OI / DTE | 51.35% / 65 / 46 |
| 25d Skew Norm / 5d Delta | 0.0075 / -0.0208 |
| 25d Call Wing (Spread / OI) | 96.17% / 0.0 |
| 25d Put Wing (Spread / OI) | 19.32% / 53.0 |
| Risk Note |  | convexity_gate: spread 51.3%; OI 65 < 100 |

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
