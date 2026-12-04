---
ticker: DELL
name: "Dell Technologies Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 30.8
quant_composite_score: 65.4
market_cap: 201527197512.0
execution_sweet_spot: false
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 44.23
s5_sv_pct: 48.57
s5_dtc: 1.19
s5_pc_vol: 0.616
s5_em_5d_pct: 9.76
s5_div: -0.003
s5_wc_mat: 0.0
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 932d122818228e104ae0fd1e9d6c6d5c86012dbb71d89cc2d533301dc8a4d9cf
---

# Dell Technologies Inc. (DELL)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 30.80 / 65.40 |
| Market Cap | $201.53B (Sweet Spot $2B-$80B: No) |
| Price | 316.96 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.856 / 0.585 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7084 / 1.3381 / 0.529 |
| Primary 0.45d Spread / OI / DTE | 13.58% / 6 / 49 |
| 25d Skew Norm / 5d Delta | 0.0864 / -0.0473 |
| 25d Call Wing (Spread / OI) | 28.02% / 16.0 |
| 25d Put Wing (Spread / OI) | 20.77% / 23.0 |
| Risk Note |  | convexity_gate: OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-24 (days: -10, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: None

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HPE]], [[NTAP]], [[SMCI]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 44.23 | 48.57% | 1.19 | 0.6157 | 9.76% | -0.0026 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_reaction`:** After the Nov 24 print (after close), 7 of 23 covering firms moved in the five sessions that followed: 7 lowered their target (Bernstein's Mark Newman to $580, Evercore ISI Group to $400, 5 others). 16 firms have not published since.
- **[medium] `analyst_target_divergence`:** Analyst mean target $476.16 was 26% above DELL's $376.18 price on Dec 4 (25 analysts)
- **[medium] `price_sentiment_divergence`:** DELL price up 5.3% with lower than average volume (7.28M vs 11.50M average, 0.6x), weak move that may not be sustainable
<!-- STAGE5_END -->
